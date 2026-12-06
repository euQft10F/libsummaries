# JetStream patterns (nats-py)

Checked 2026-12-05: nats-server 2.15.3 (single node, `nats-server -js`), nats-py 2.17.0, Python 3.11+. Concepts: [04](04-jetstream-concepts.md). Streams/publishing: [05](05-jetstream-streams-and-publishing.md). Consumers: [06](06-jetstream-consumers.md). Also: [INDEX](INDEX.md), [KV and Object Store](08-kv-objectstore-services.md), [testing and operations](10-testing-and-operations.md).

Put `natsutil.py` beside the other programs. Short demos ack without error handling; long-running loops MUST catch `nats.errors.Error` around handling and acks, as in [06](06-jetstream-consumers.md). Each program asserts its behaviour and exits 0. Each resets **its own** streams at start and omits most stream limits: remove the reset from real services, and bound every production stream ([05](05-jetstream-streams-and-publishing.md#3-limits-and-discard)).

| Need | Pattern |
|---|---|
| Long jobs done once by one of many workers | 1 |
| Failures must not loop or vanish | 2 |
| Several services react to the same event | 3 |
| Redelivery must not repeat the effect | 4 |
| Rebuild derived state from history | 5 |
| Database write and publish must not diverge | 6 |

## Shared helpers

```python
# file: natsutil.py
import asyncio
import contextlib
import os

import nats
from nats.js.errors import (APIError, FetchDisconnectedError, NoStreamResponseError,
                            NotFoundError, ServiceUnavailableError)

URL = os.getenv("NATS_URL", "nats://localhost:4222")


async def connect(**kw):
    async def on_error(e):
        print("nats error:", repr(e), flush=True)

    attempt = nats.connect(URL, max_reconnect_attempts=-1, error_cb=on_error, **kw)
    return await asyncio.wait_for(attempt, 15)      # connect() alone can block forever


async def reset(js, *streams):                      # demos only: destroys data
    for name in streams:
        with contextlib.suppress(NotFoundError):
            await js.delete_stream(name)


async def publish_once(js, subject, data: bytes, msg_id: str, attempts=5, headers=None):
    for attempt in range(1, attempts + 1):
        try:
            return await js.publish(subject, data, timeout=2,
                                    headers={**(headers or {}), "Nats-Msg-Id": msg_id})
        except (nats.errors.TimeoutError, NoStreamResponseError, ServiceUnavailableError):
            if attempt == attempts:
                raise
            await asyncio.sleep(0.2 * attempt)


async def next_msg(nc, psub, timeout=1.0):
    """One message or None. Raises only if the connection is closed for good."""
    if nc.is_closed:
        raise nats.errors.ConnectionClosedError
    if not nc.is_connected:
        await asyncio.sleep(0.25)
        return None
    try:
        return (await psub.fetch(1, timeout=timeout))[0]
    except FetchDisconnectedError:                  # subclass of TimeoutError: first
        await asyncio.sleep(0.5)
    except nats.errors.TimeoutError:
        pass
    except asyncio.CancelledError:                  # nats.py #1113, see 06
        if asyncio.current_task().cancelling():
            raise
        await asyncio.sleep(0.5)
    except (APIError, nats.errors.Error) as e:
        print("fetch failed:", e, flush=True)
        await asyncio.sleep(1)
    return None


async def close(nc, *psubs):
    for psub in psubs:
        await psub.unsubscribe()                    # else drain waits drain_timeout, see 06
    if nc.is_connected:
        await nc.drain()
    else:
        await nc.close()                            # drain() raises while reconnecting
```

## 1. Work queue for long-running calculations

```
producer --calc.jobs.price----> CALC_JOBS --consumer calc-price (2 slots)--+--> worker --> subprocess
         --calc.jobs.simulate-> (workqueue)--consumer calc-simulate (1) ---+      |  in_progress heartbeats
                                                                                  v
              Object Store (large output) <--- put first ---   CALC_RESULTS (Nats-Msg-Id result-<job>)
                                                               then ack_sync the job
```

**A worker that dies or hangs on the last attempt** never finishes `handle()`: no `failed` result, and the job stays stuck in the work-queue stream. The same happens if publishing the result fails then, or a shutdown `nak`s that attempt. Every worker therefore also runs an advisory forwarder:

```
MAX_DELIVERIES advisory --> CALC_ADVISORIES --consumer calc-advisories--> forwarder (in every worker)
forwarder: get_msg(CALC_JOBS, seq) -> unless an ok result exists, publish failed (result-<job>)
           -> delete_msg the job -> ack the advisory
```

- MUST create the advisory stream before the first job, or advisories are lost.
- A missing job message means it was already handled: just ack.
- The advisory can wait for the exhausted consumer's next pull request, and a worker with every slot busy is not pulling. Alert on old unfinished jobs too.
- MUST NOT let ordinary clients publish to `$JS.EVENT.>`: a forged advisory would fail and delete a live job.
- The demo proves this path by killing the worker on all `MAX_DELIVER` attempts. A hang was not simulated.

Rules:

- MUST accept only `job_id` values matching `[A-Za-z0-9_-]{1,64}`: it becomes a subject token (`calc.results.<status>.<job_id>`), where `.` adds tokens and `*`, `>` or spaces corrupt the subject. Check it at submit and again in the worker, since any publisher can write to the jobs subject. Reject; do not rewrite, or two jobs can collapse into one id.
- MUST run the calculation in a subprocess: a crash or hang cannot take down the worker, the event loop stays free for heartbeats, and it can be killed.
- MUST have a free slot **before** fetching, so no message waits (and times out) in a buffer. While full, wait for a slot **or** the stop signal, or shutdown stalls.
- MUST order the steps: store output -> publish result -> ack job. A crash between steps reruns the job; the dedup id stops a second result, **within the results stream's `duplicate_window`**.
- MUST name large outputs by content, so a rerun cannot overwrite what an earlier result references.
- MUST give each job type its own consumer and slots, so slow jobs cannot starve fast ones.
- On SIGTERM: stop fetching, wait `GRACE`, kill and `nak` the rest. Set the orchestrator's kill timeout above `GRACE` plus `drain_timeout`. After `kill -9` of the worker the subprocess may be orphaned: contain it (container, cgroup).

```python
# file: calc_queue.py
"""python calc_queue.py           demo (starts workers itself)
   python calc_queue.py worker    run a worker until SIGTERM
   python calc_queue.py calc OUT  the calculation (config on stdin)"""
import asyncio
import contextlib
import hashlib
import json
import os
import re
import signal
import sys
import tempfile
import time
from asyncio.subprocess import PIPE

import nats
from nats.js import api
from nats.js.errors import NotFoundError

import natsutil

ACK_WAIT = 2                  # demo; 30+ in production
MAX_DELIVER = 4
JOB_TIMEOUT = 600
GRACE = float(os.getenv("WORKER_GRACE", "30"))
SLOTS = {"price": 2, "simulate": 1}
INLINE_LIMIT = 64 * 1024      # larger outputs go to Object Store
BUCKET = "calc-outputs"
JOB_ID = re.compile(r"[A-Za-z0-9_-]{1,64}")   # job_id becomes a subject token


def valid_job_id(value) -> str:
    if not isinstance(value, str) or not JOB_ID.fullmatch(value):
        raise ValueError(f"unsafe job_id: {value!r:.80}")
    return value


def calculate(out_path):                    # stand-in for the real calculation
    cfg = json.load(sys.stdin)
    if cfg.get("kill_worker"):              # demo only: like an OOM kill of the worker
        os.rmdir(os.path.dirname(out_path))
        os.kill(os.getppid(), signal.SIGKILL)
        sys.exit(1)
    if "seconds" not in cfg:
        sys.exit(2)                         # exit code 2 = invalid config, never retry
    time.sleep(cfg["seconds"])
    with open(out_path, "w") as f:
        json.dump({"values": "x" * cfg.get("size", 10)}, f)


async def run_calc(config: dict, out_path: str) -> int:
    proc = await asyncio.create_subprocess_exec(
        sys.executable, __file__, "calc", out_path, stdin=PIPE, start_new_session=True)
    try:
        async with asyncio.timeout(JOB_TIMEOUT):
            await proc.communicate(json.dumps(config).encode())
        return proc.returncode
    finally:
        if proc.returncode is None:         # timeout or shutdown
            proc.kill()
            await proc.wait()


async def publish_result(js, job_id, status, **fields):
    body = {"job_id": job_id, "status": status, **fields}
    await natsutil.publish_once(js, f"calc.results.{status}.{job_id}",
                                json.dumps(body).encode(), f"result-{job_id}")


async def heartbeat(msg):
    while True:
        await asyncio.sleep(ACK_WAIT / 4)
        with contextlib.suppress(Exception):
            await msg.in_progress()


async def handle(js, store, msg):
    attempt = msg.metadata.num_delivered
    job_id, config = f"seq-{msg.metadata.sequence.stream}", None
    beat = asyncio.create_task(heartbeat(msg))
    try:
        job = json.loads(msg.data)
        config = job["config"]
        job_id = valid_job_id(job["job_id"])      # invalid: fails under the seq-N id
        with tempfile.TemporaryDirectory() as tmp:
            out = os.path.join(tmp, "out.json")
            code = await run_calc(config, out)
            if code == 2:
                raise ValueError("invalid config")
            if code != 0:
                raise RuntimeError(f"calculation exit code {code}")
            with open(out, "rb") as f:
                data = f.read()
            if len(data) <= INLINE_LIMIT:
                result = {"output": json.loads(data)}
            else:
                digest = hashlib.sha256(data).hexdigest()
                name = f"{job_id}-{digest[:16]}"
                await store.put(name, data)
                result = {"output_ref": {"bucket": BUCKET, "name": name,
                                         "sha256": digest, "size": len(data)}}
        await publish_result(js, job_id, "ok", attempt=attempt, **result)
    except asyncio.CancelledError:
        await msg.nak()                     # another worker takes it now
        raise
    except Exception as e:
        permanent = isinstance(e, (ValueError, KeyError, TypeError))
        if permanent or attempt >= MAX_DELIVER:
            await publish_result(js, job_id, "failed", attempt=attempt,
                                 error=repr(e), config=config)   # keep what is needed to resubmit
            await msg.term()
        else:
            await msg.nak(delay=min(2 ** attempt, 60))
    else:
        await msg.ack_sync(timeout=2)       # outside try: a lost ack is not a job failure
    finally:
        beat.cancel()


async def consume(nc, js, store, psub, slots: int, stop: asyncio.Event):
    tasks: set[asyncio.Task] = set()
    stopping = asyncio.create_task(stop.wait())

    def done(task):
        tasks.discard(task)
        if not task.cancelled() and task.exception():
            print("job not settled, will be redelivered:", task.exception(), flush=True)

    while not stop.is_set():
        if len(tasks) >= slots:             # full: wait for a slot OR for shutdown
            await asyncio.wait({stopping, *tasks}, return_when=asyncio.FIRST_COMPLETED)
            continue
        msg = await natsutil.next_msg(nc, psub)   # fetch only when a slot is free
        if msg:
            task = asyncio.create_task(handle(js, store, msg))
            tasks.add(task)
            task.add_done_callback(done)
    stopping.cancel()
    if tasks:
        _, late = await asyncio.wait(tasks, timeout=GRACE)
        for task in late:
            task.cancel()
        await asyncio.gather(*late, return_exceptions=True)


async def forward_advisory(js, adv_msg):
    """Settle a job that used up max_deliver without a worker finishing it."""
    seq = json.loads(adv_msg.data)["stream_seq"]
    try:
        dead = await js.get_msg("CALC_JOBS", seq)
    except NotFoundError:
        await adv_msg.ack_sync(timeout=2)         # already handled
        return
    job_id, config = f"seq-{seq}", None
    try:
        job = json.loads(dead.data)
        config = job["config"]
        job_id = valid_job_id(job["job_id"])
    except (ValueError, KeyError, TypeError):
        pass                                      # unusable job: fails under the seq-N id
    try:
        await js.get_last_msg("CALC_RESULTS", f"calc.results.ok.{job_id}")
    except NotFoundError:                         # no success recorded
        await publish_result(js, job_id, "failed", attempt=MAX_DELIVER,
                             error="max deliveries exhausted", config=config)
    await js.delete_msg("CALC_JOBS", seq)         # only after the result is stored
    await adv_msg.ack_sync(timeout=2)


async def forward_advisories(nc, js, psub, stop: asyncio.Event):
    while not stop.is_set():
        msg = await natsutil.next_msg(nc, psub)   # same fetch guard as the job loops
        if msg:
            try:
                await forward_advisory(js, msg)
            except nats.errors.Error as e:        # not acked: redelivered after ack_wait
                print("advisory not handled:", e, flush=True)


async def worker():
    nc = await natsutil.connect(drain_timeout=10)
    js = nc.jetstream()
    store = await js.object_store(BUCKET)
    subs = {k: await js.pull_subscribe_bind(consumer=f"calc-{k}", stream="CALC_JOBS")
            for k in SLOTS}
    advisories = await js.pull_subscribe_bind(consumer="calc-advisories",
                                              stream="CALC_ADVISORIES")
    stop = asyncio.Event()
    for sig in (signal.SIGINT, signal.SIGTERM):
        asyncio.get_running_loop().add_signal_handler(sig, stop.set)
    print("ready", flush=True)
    async with asyncio.TaskGroup() as tg:
        for kind, psub in subs.items():
            tg.create_task(consume(nc, js, store, psub, SLOTS[kind], stop))
        tg.create_task(forward_advisories(nc, js, advisories, stop))
    await natsutil.close(nc, *subs.values(), advisories)
    print("worker stopped", flush=True)


async def provision(js):
    await natsutil.reset(js, "CALC_JOBS", "CALC_RESULTS", "CALC_ADVISORIES")    # demo only
    with contextlib.suppress(NotFoundError):
        await js.delete_object_store(BUCKET)
    await js.add_stream(api.StreamConfig(
        name="CALC_JOBS", subjects=["calc.jobs.*"], retention=api.RetentionPolicy.WORK_QUEUE,
        discard=api.DiscardPolicy.NEW, max_msgs=100_000, duplicate_window=3600))
    await js.add_stream(api.StreamConfig(
        name="CALC_RESULTS", subjects=["calc.results.>"], max_age=7 * 24 * 3600,
        duplicate_window=3600))
    await js.create_object_store(BUCKET)
    await js.add_stream(api.StreamConfig(
        name="CALC_ADVISORIES", max_age=7 * 24 * 3600,
        subjects=["$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.CALC_JOBS.*"]))
    await js.add_consumer("CALC_ADVISORIES", api.ConsumerConfig(
        durable_name="calc-advisories", ack_wait=30))   # unlimited retries
    for kind, slots in SLOTS.items():
        await js.add_consumer("CALC_JOBS", api.ConsumerConfig(
            durable_name=f"calc-{kind}", filter_subject=f"calc.jobs.{kind}",
            ack_wait=ACK_WAIT, max_deliver=MAX_DELIVER, max_ack_pending=slots * 20))


async def submit(js, kind, job_id, config):
    valid_job_id(job_id)
    body = json.dumps({"job_id": job_id, "config": config}).encode()
    return await natsutil.publish_once(js, f"calc.jobs.{kind}", body, f"job-{job_id}")


async def start_worker(grace):
    proc = await asyncio.create_subprocess_exec(
        sys.executable, __file__, "worker", stdout=PIPE,
        env={**os.environ, "WORKER_GRACE": str(grace)})
    async with asyncio.timeout(10):
        assert (await proc.stdout.readline()).strip() == b"ready"
    return proc


async def stop_worker(proc):
    proc.send_signal(signal.SIGTERM)
    async with asyncio.timeout(15):
        out, _ = await proc.communicate()
    assert proc.returncode == 0 and b"worker stopped" in out, (proc.returncode, out)


async def result_of(js, job_id):
    async with asyncio.timeout(30):
        while True:
            for status in ("ok", "failed"):
                with contextlib.suppress(NotFoundError):
                    m = await js.get_last_msg("CALC_RESULTS", f"calc.results.{status}.{job_id}")
                    return json.loads(m.data)
            await asyncio.sleep(0.1)


async def kill_on_every_attempt(js):
    await submit(js, "simulate", "dead", {"kill_worker": True})
    for _ in range(MAX_DELIVER):
        proc = await start_worker(grace=30)
        async with asyncio.timeout(30):
            await proc.communicate()
        assert proc.returncode == -signal.SIGKILL, proc.returncode
    # nobody handled it: no result, and the job is still in the work queue
    assert (await js.stream_info("CALC_JOBS")).state.messages == 1
    for status in ("ok", "failed"):
        with contextlib.suppress(NotFoundError):
            await js.get_last_msg("CALC_RESULTS", f"calc.results.{status}.dead")
            raise AssertionError("unexpected result")

    healthy = await start_worker(grace=30)       # its pulls release the advisory
    try:
        r = await result_of(js, "dead")
        assert (r["status"], r["error"]) == ("failed", "max deliveries exhausted"), r
        assert r["config"] == {"kill_worker": True}
        async with asyncio.timeout(10):
            while (await js.stream_info("CALC_JOBS")).state.messages:
                await asyncio.sleep(0.1)
    finally:
        await stop_worker(healthy)


async def demo():
    nc = await natsutil.connect()
    js = nc.jetstream()
    await provision(js)
    first = await start_worker(grace=0.5)
    try:
        await submit(js, "price", "p1", {"seconds": 0.2})
        assert (await submit(js, "price", "p1", {"seconds": 0.2})).duplicate
        await submit(js, "price", "p2", {"seconds": ACK_WAIT * 1.6})       # needs heartbeats
        await submit(js, "simulate", "s1", {"seconds": 0.2, "size": 300_000})
        await submit(js, "price", "bad", {})
        for job_id in ("p1", "p2"):
            r = await result_of(js, job_id)
            assert (r["status"], r["attempt"]) == ("ok", 1), r
        ref = (await result_of(js, "s1"))["output_ref"]
        data = (await (await js.object_store(ref["bucket"])).get(ref["name"])).data
        assert hashlib.sha256(data).hexdigest() == ref["sha256"]
        assert (await result_of(js, "bad"))["status"] == "failed"
        try:
            await submit(js, "price", "a.*", {"seconds": 0})
            raise AssertionError("unsafe job_id accepted")
        except ValueError:
            pass

        await submit(js, "simulate", "p3", {"seconds": 3})                 # SIGTERM while full
        async with asyncio.timeout(10):
            while not (await js.consumer_info("CALC_JOBS", "calc-simulate")).num_ack_pending:
                await asyncio.sleep(0.05)
    finally:
        if first.returncode is None:
            await stop_worker(first)

    second = await start_worker(grace=30)
    try:
        r = await result_of(js, "p3")
        assert (r["status"], r["attempt"]) == ("ok", 2), r
    finally:
        await stop_worker(second)
    await kill_on_every_attempt(js)
    assert (await js.stream_info("CALC_RESULTS")).state.messages == 6
    assert (await js.stream_info("CALC_JOBS")).state.messages == 0
    await nc.drain()
    print("OK")


if __name__ == "__main__":
    mode = sys.argv[1] if len(sys.argv) > 1 else "demo"
    if mode == "calc":
        calculate(sys.argv[2])
    else:
        asyncio.run(worker() if mode == "worker" else demo())
```

## 2. Retries and dead-letter stream

JetStream has **no built-in dead-letter queue**. A dead letter arrives by two paths and you need both:

```
A. handler fails, worker alive:   nak(delay) ... last attempt -> publish to DLQ -> term
B. worker dies or hangs on the last attempt: nobody runs your code
   server -> $JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>
          -> captured by a stream -> forwarder: get_msg(seq) -> publish to DLQ -> delete original
```

- MUST publish to the DLQ **before** `term()`: on a work queue `term()` deletes the message.
- MUST capture advisories with a stream created beforehand: they are core messages and otherwise lost.
- The advisory carries only `stream`, `consumer`, `stream_seq`, `deliveries`, not the payload.
- The advisory can wait until the consumer gets **another pull request** (tested). A healthy worker must keep pulling.
- MUST use one dedup id for both paths, and alert on DLQ growth.
- Heartbeats and job timeout are left out here for brevity: add them as in [06](06-jetstream-consumers.md).
- `forward_advisory` deletes the original: right for a work queue, wrong for a shared limits stream.

```python
# file: retry_dlq.py
import asyncio
import json
import os
import sys

import nats
from nats.js import api
from nats.js.errors import NotFoundError

import natsutil

MAX_DELIVER = 3


class Poison(Exception):
    pass


async def to_dlq(js, stream, seq, subject, data, reason):
    await natsutil.publish_once(js, f"rt.dlq.{subject}", data, f"dlq-{stream}-{seq}",
                                headers={"X-Original-Subject": subject, "X-Reason": reason[:200]})


async def work(js, msg, handler):
    try:
        await handler(msg)
    except Exception as e:
        attempt = msg.metadata.num_delivered
        if isinstance(e, Poison) or attempt >= MAX_DELIVER:
            await to_dlq(js, msg.metadata.stream, msg.metadata.sequence.stream,
                         msg.subject, msg.data, repr(e))
            await msg.term()
        else:
            await msg.nak(delay=0.5 * attempt)
    else:
        await msg.ack_sync(timeout=2)


async def forward_advisory(js, adv_msg):
    adv = json.loads(adv_msg.data)
    stream, seq = adv["stream"], adv["stream_seq"]
    try:
        dead = await js.get_msg(stream, seq)
        await to_dlq(js, stream, seq, dead.subject, dead.data or b"", "max deliveries")
        await js.delete_msg(stream, seq)
    except NotFoundError:
        pass                                    # already handled
    await adv_msg.ack_sync(timeout=2)


async def loop(nc, psub, callback, stop):
    while not stop.is_set():
        msg = await natsutil.next_msg(nc, psub)
        if msg:
            try:
                await callback(msg)
            except nats.errors.Error as e:      # not settled: it will be redelivered
                print("could not settle:", e, flush=True)


async def redrive(js):
    """After fixing the cause: move dead letters back, one by one."""
    info = await js.stream_info("RT_DLQ")
    for seq in range(info.state.first_seq, info.state.last_seq + 1):
        try:
            m = await js.get_msg("RT_DLQ", seq)
        except NotFoundError:
            continue
        await natsutil.publish_once(js, m.headers["X-Original-Subject"], m.data or b"",
                                    f"redrive-{seq}")   # new id: the original may be remembered
        await js.delete_msg("RT_DLQ", seq)


async def crashing_worker():
    nc = await natsutil.connect()
    psub = await nc.jetstream().pull_subscribe_bind(consumer="rt-workers", stream="RT_JOBS")
    await psub.fetch(1, timeout=5)
    os._exit(1)                                 # no ack, no cleanup: like OOM or segfault


async def until(check):
    async with asyncio.timeout(20):
        while not await check():
            await asyncio.sleep(0.1)


async def main():
    nc = await natsutil.connect()
    js = nc.jetstream()
    await natsutil.reset(js, "RT_JOBS", "RT_DLQ", "RT_ADV")
    await js.add_stream(api.StreamConfig(name="RT_JOBS", subjects=["rt.jobs.>"],
                                         retention=api.RetentionPolicy.WORK_QUEUE,
                                         discard=api.DiscardPolicy.NEW))
    await js.add_stream(api.StreamConfig(name="RT_DLQ", subjects=["rt.dlq.>"], max_age=14 * 86400))
    await js.add_stream(api.StreamConfig(
        name="RT_ADV", max_age=7 * 86400,
        subjects=["$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.RT_JOBS.*"]))
    await js.add_consumer("RT_JOBS", api.ConsumerConfig(
        durable_name="rt-workers", ack_wait=1, max_deliver=MAX_DELIVER))
    await js.add_consumer("RT_ADV", api.ConsumerConfig(durable_name="rt-dlq"))

    # path B first: the worker process dies on every attempt
    await js.publish("rt.jobs.crash", b"kills the worker")
    for _ in range(MAX_DELIVER):
        child = await asyncio.create_subprocess_exec(sys.executable, __file__, "crash")
        assert await asyncio.wait_for(child.wait(), 15) == 1

    fixed, done = False, []

    async def handler(msg):
        name = msg.subject.rsplit(".", 1)[1]
        if name == "poison" and not fixed:
            raise Poison("unparseable")
        if name == "broken" and not fixed:
            raise RuntimeError("dependency down")
        if name == "flaky" and msg.metadata.num_delivered < 3:
            raise RuntimeError("temporary")
        done.append(name)

    for name in ("flaky", "broken", "poison"):
        await js.publish(f"rt.jobs.{name}", b"{}")

    jobs = await js.pull_subscribe_bind(consumer="rt-workers", stream="RT_JOBS")
    advs = await js.pull_subscribe_bind(consumer="rt-dlq", stream="RT_ADV")
    stop = asyncio.Event()
    async with asyncio.TaskGroup() as tg:
        tg.create_task(loop(nc, jobs, lambda m: work(js, m, handler), stop))
        tg.create_task(loop(nc, advs, lambda m: forward_advisory(js, m), stop))

        async def three_dead_and_queue_empty():
            return ((await js.stream_info("RT_DLQ")).state.messages == 3
                    and (await js.stream_info("RT_JOBS")).state.messages == 0)

        await until(three_dead_and_queue_empty)
        assert done == ["flaky"], done
        fixed = True
        await redrive(js)

        async def reprocessed():
            return len(done) == 4

        await until(reprocessed)
        stop.set()
    assert sorted(done) == ["broken", "crash", "flaky", "poison"], done
    assert (await js.stream_info("RT_DLQ")).state.messages == 0
    await natsutil.close(nc, jobs, advs)
    print("OK")


if __name__ == "__main__":
    asyncio.run(crashing_worker() if sys.argv[1:] == ["crash"] else main())
```

## 3. Event fan-out to independent services

```
orders.<id>.<event> --> FAN_ORDERS (limits) --+--> consumer billing   (*.paid)  --> billing x2 (share)
                                              +--> consumer shipping  (*.paid)  --> shipping
                                              '--> consumer audit     (all)     --> audit
```

- MUST give each **service** its own durable; instances of one service share it.
- MUST NOT use a work-queue stream for fan-out (overlapping consumers are refused).
- Each service fails, retries and lags independently. A service added later can read history (`DeliverPolicy.ALL`) or only new events (`NEW`).
- Producers publish facts (`...paid`), not commands naming a recipient.

```python
# file: fanout.py
import asyncio

from nats.js import api

import natsutil

SERVICES = {"billing": "fan.orders.*.paid", "shipping": "fan.orders.*.paid",
            "audit": "fan.orders.>"}


async def instance(nc, js, durable, seen: list):
    """Run until this service has nothing left."""
    psub = await js.pull_subscribe_bind(consumer=durable, stream="FAN_ORDERS")
    while True:
        msg = await natsutil.next_msg(nc, psub, timeout=0.5)
        if msg:
            seen.append(msg.subject)
            await msg.ack_sync(timeout=2)
            continue
        info = await psub.consumer_info()
        if info.num_pending == 0 and info.num_ack_pending == 0:
            break
    await psub.unsubscribe()


async def main():
    nc = await natsutil.connect()
    js = nc.jetstream()
    await natsutil.reset(js, "FAN_ORDERS")
    await js.add_stream(api.StreamConfig(name="FAN_ORDERS", subjects=["fan.orders.>"],
                                         max_age=30 * 86400))
    for name, subject in SERVICES.items():
        await js.add_consumer("FAN_ORDERS", api.ConsumerConfig(
            durable_name=name, filter_subject=subject, max_deliver=5))

    for order in range(1, 6):
        for event in ("created", "paid"):
            await natsutil.publish_once(js, f"fan.orders.{order}.{event}", b"{}",
                                        f"order-{order}-{event}")

    b1, b2, shipping, audit, late = [], [], [], [], []
    await asyncio.gather(instance(nc, js, "billing", b1), instance(nc, js, "billing", b2),
                         instance(nc, js, "shipping", shipping), instance(nc, js, "audit", audit))
    assert len(b1) + len(b2) == 5 and not set(b1) & set(b2)
    assert len(shipping) == 5 and len(audit) == 10

    await js.add_consumer("FAN_ORDERS", api.ConsumerConfig(durable_name="analytics"))
    await instance(nc, js, "analytics", late)          # new service, full history
    assert late == audit
    await nc.drain()
    print("OK")


asyncio.run(main())
```

## 4. Idempotent processing

Redelivery and producer duplicates are normal ([04](04-jetstream-concepts.md), section 8). Make the **effect** happen once.

| Effect | Technique |
|---|---|
| Rows in your database | record the event id **in the same transaction** as the change |
| "Set X to V" | naturally idempotent; add a version check against stale replays |
| External API | send the event id as the API's idempotency key |
| External action without such a key | duplicates are possible; say so in the design |

- MUST take the id from the business event (in the payload), not from the consumer sequence.
- MUST NOT "check, then act, then record" as separate steps: two deliveries can both pass the check, and a crash can fall between them. A KV marker has the same gap, as it is not atomic with your effect.
- MUST keep processed ids at least as long as redelivery or replay can happen.

```python
# file: idempotent.py
import asyncio
import json
import sqlite3

from nats.js import api

import natsutil


def apply(db, event) -> bool:
    """True if applied now, False if seen before. One transaction."""
    with db:
        new = db.execute("INSERT OR IGNORE INTO processed VALUES (?)", (event["id"],)).rowcount
        if new:
            db.execute("INSERT INTO balance VALUES (?, ?) ON CONFLICT(account) "
                       "DO UPDATE SET total = total + excluded.total",
                       (event["account"], event["amount"]))
    return bool(new)


async def main():
    db = sqlite3.connect(":memory:")            # blocking calls: use a thread for slow queries
    db.execute("CREATE TABLE processed (id TEXT PRIMARY KEY)")
    db.execute("CREATE TABLE balance (account TEXT PRIMARY KEY, total INTEGER)")
    nc = await natsutil.connect()
    js = nc.jetstream()
    await natsutil.reset(js, "IDEM")
    await js.add_stream(api.StreamConfig(name="IDEM", subjects=["idem.>"]))
    await js.add_consumer("IDEM", api.ConsumerConfig(durable_name="ledger", ack_wait=1))
    e1 = {"id": "pay-1", "account": "a", "amount": 10}
    e2 = {"id": "pay-2", "account": "a", "amount": 20}
    # the third publish is a producer duplicate that broker dedup does not catch
    for msg_id, event in (("m1", e1), ("m2", e2), ("m3", e1)):
        await js.publish("idem.pay", json.dumps(event).encode(), headers={"Nats-Msg-Id": msg_id})

    psub = await js.pull_subscribe_bind(consumer="ledger", stream="IDEM")
    log, lost_ack = [], True
    async with asyncio.timeout(20):
        while len(log) < 4:
            msg = await natsutil.next_msg(nc, psub)
            if not msg:
                continue
            event = json.loads(msg.data)
            log.append((event["id"], apply(db, event)))
            if event["id"] == "pay-2" and lost_ack:
                lost_ack = False                # simulate a crash after commit, before ack
                continue
            await msg.ack_sync(timeout=2)
    assert sorted(log) == [("pay-1", False), ("pay-1", True),
                           ("pay-2", False), ("pay-2", True)], log
    assert db.execute("SELECT total FROM balance").fetchone() == (30,)
    await natsutil.close(nc, psub)
    print("OK")


asyncio.run(main())
```

## 5. Replay and rebuild a projection

A **projection** is state computed from events (totals, search index, cache). If the log is kept, you can delete the state and compute it again.

- Requires **limits** retention with limits long enough to hold all history. Check `state.first_seq`: if old events are gone, start from a snapshot.
- Use an ordered consumer: in order, no acks, nothing to clean up.
- MUST save the last applied stream sequence **atomically with** the projection; resume at `+1`.
- MUST decide "caught up" explicitly (a target sequence), not by waiting for silence.
- MUST NOT repeat external side effects (emails, payments) during replay.
- Start by sequence, not by time (2.17.0 ordered-consumer bug, [06](06-jetstream-consumers.md)).

```python
# file: replay.py
import asyncio

from nats.js import api
from nats.js.errors import NotFoundError

import natsutil


async def project(js, totals: dict, checkpoint: int = 0) -> int:
    """Apply events after `checkpoint` up to the current end. Returns new checkpoint."""
    try:
        target = (await js.get_last_msg("LEDGER", "ledger.>")).seq
    except NotFoundError:
        return checkpoint                       # empty stream
    if target <= checkpoint:
        return checkpoint
    sub = await js.subscribe("ledger.>", stream="LEDGER", ordered_consumer=True,
                             config=api.ConsumerConfig(
                                 deliver_policy=api.DeliverPolicy.BY_START_SEQUENCE,
                                 opt_start_seq=checkpoint + 1))
    try:
        while checkpoint < target:
            msg = await sub.next_msg(timeout=5)
            account = msg.subject.split(".")[1]
            totals[account] = totals.get(account, 0) + int(msg.data)
            checkpoint = msg.metadata.sequence.stream
    finally:
        await sub.unsubscribe()
    return checkpoint


async def main():
    nc = await natsutil.connect()
    js = nc.jetstream()
    await natsutil.reset(js, "LEDGER")
    await js.add_stream(api.StreamConfig(name="LEDGER", subjects=["ledger.>"]))
    assert await project(js, {}) == 0

    for i in range(200):
        await js.publish(f"ledger.{'ab'[i % 2]}", b"1")
    live: dict = {}
    checkpoint = await project(js, live)
    assert live == {"a": 100, "b": 100}

    for _ in range(10):
        await js.publish("ledger.a", b"5")
    checkpoint = await project(js, live, checkpoint)         # incremental
    rebuilt: dict = {}
    assert await project(js, rebuilt) == checkpoint          # from scratch
    assert rebuilt == live == {"a": 150, "b": 100}
    await nc.drain()
    print("OK")


asyncio.run(main())
```

## 6. Outbox: reliable publish

Writing to your database and publishing are two systems; a crash between them leaves one without the other. The **outbox** writes the event into your own database in the same transaction, and a relay publishes it afterwards.

```
request --> BEGIN; insert order; insert outbox row; COMMIT
relay   --> read unsent rows --> js.publish(Nats-Msg-Id = row's id) --> PubAck --> mark sent
                                        crash here ^ : resent later, dropped as duplicate
```

- MUST mark a row sent only after the PubAck.
- MUST use a stable id stored in the row. Dedup covers only `duplicate_window`; a relay that can be down longer relies on idempotent consumers (pattern 4).
- Run **one** relay per outbox if order matters; stop at the first failure.
- Keeping sent rows for a while also lets you resend if the server lost acknowledged data ([04](04-jetstream-concepts.md), section 9).

```python
# file: outbox.py
import asyncio
import json
import os
import sqlite3
import tempfile

from nats.js import api
from nats.js.errors import NoStreamResponseError

import natsutil


class Crash(Exception):
    pass


def place_order(db, order_id, total):
    with db:                                    # one transaction: both rows or neither
        db.execute("INSERT INTO orders VALUES (?, ?)", (order_id, total))
        db.execute("INSERT INTO outbox (msg_id, subject, payload) VALUES (?, ?, ?)",
                   (f"order-{order_id}-created", f"ob.orders.{order_id}.created",
                    json.dumps({"order": order_id, "total": total})))


def unsent(db):
    return db.execute("SELECT id, msg_id, subject, payload FROM outbox "
                      "WHERE seq IS NULL ORDER BY id").fetchall()


async def relay(js, db, crash_after_publish=False):
    acks = []
    for row_id, msg_id, subject, payload in unsent(db):
        ack = await natsutil.publish_once(js, subject, payload.encode(), msg_id, attempts=2)
        if crash_after_publish:
            raise Crash
        with db:
            db.execute("UPDATE outbox SET seq = ? WHERE id = ?", (ack.seq, row_id))
        acks.append(ack)
    return acks


async def main():
    nc = await natsutil.connect()
    js = nc.jetstream()
    await natsutil.reset(js, "OUTBOX")
    with tempfile.TemporaryDirectory() as tmp:
        db = sqlite3.connect(os.path.join(tmp, "app.db"))
        db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, total INTEGER)")
        db.execute("CREATE TABLE outbox (id INTEGER PRIMARY KEY AUTOINCREMENT, "
                   "msg_id TEXT UNIQUE, subject TEXT, payload TEXT, seq INTEGER)")
        for order_id in (1, 2, 3):
            place_order(db, order_id, order_id * 10)

        try:
            await relay(js, db)                 # broker side unavailable (no stream yet)
        except NoStreamResponseError:
            pass
        assert len(unsent(db)) == 3             # nothing lost

        await js.add_stream(api.StreamConfig(name="OUTBOX", subjects=["ob.>"],
                                             duplicate_window=3600))
        try:
            await relay(js, db, crash_after_publish=True)
        except Crash:
            pass
        assert len(unsent(db)) == 3
        assert (await js.stream_info("OUTBOX")).state.messages == 1

        acks = await relay(js, db)              # restart
        assert [bool(a.duplicate) for a in acks] == [True, False, False]
        assert (await js.stream_info("OUTBOX")).state.messages == 3
        assert unsent(db) == []
        db.close()
    await nc.drain()
    print("OK")


asyncio.run(main())
```

## Sources

- https://docs.nats.io/learn/jetstream/acknowledgment
- https://docs.nats.io/learn/monitoring/advisories-and-events
- https://docs.nats.io/reference/jetstream/api/headers
- https://docs.nats.io/learn/jetstream/ordered-consumer
- https://docs.nats.io/nats-concepts/jetstream/consumers
- https://docs.nats.io/nats-concepts/jetstream/obj_store
- https://github.com/nats-io/nats.py/issues/1113
