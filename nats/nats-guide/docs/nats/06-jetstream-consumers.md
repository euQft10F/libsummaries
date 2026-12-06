# JetStream consumers (nats-py)

Checked 2026-12-05: nats-server 2.15.3 (single node), nats-py 2.17.0, Python 3.11+. Concepts: [04](04-jetstream-concepts.md). Streams and publishing: [05](05-jetstream-streams-and-publishing.md). Full patterns: [07](07-jetstream-patterns.md). Also: [INDEX](INDEX.md), [Python client](03-python-client.md), [testing and operations](10-testing-and-operations.md).

## 1. What a consumer is

A **consumer** is server-side state over one stream: which messages to deliver (filter, start point), which are delivered but unacked, and when to deliver them again. Your process only asks and answers. That is why a restarted worker continues where the group left off.

```
 STREAM  1 2 3 4 5 6 7 8 9
             ^     ^
             |     '-- last delivered (6): 7..9 are num_pending
             '-------- ack floor (3): everything up to 3 is acked;
                       unacked among 4..6 are num_ack_pending
```

## 2. Pull, push, ordered

| | pull (default choice) | push | ordered |
|---|---|---|---|
| Who sets the pace | client `fetch` | server | server, with client flow control |
| Created by | `add_consumer` + `pull_subscribe_bind` | `js.subscribe(...)` | `js.subscribe(..., ordered_consumer=True)` |
| Acks | explicit | explicit (callback auto-acks) | none |
| Durable | yes | yes | never |
| Share work | same durable | `queue=` | no |
| Use for | workers, anything important | simple low-rate handlers | replay, projections, tailing |

- MUST use pull for work processing: you take a message only when you have capacity. (Design choice; no official push-vs-pull statement was found.)

## 3. ConsumerConfig

`api.ConsumerConfig(...)`; durations in **seconds**.

| Field | Default | Meaning |
|---|---|---|
| `durable_name` | none | set it for anything that must survive |
| `name` | none | consumer name; for durables same as `durable_name` |
| `description`, `metadata` | none | documentation |
| `deliver_policy` | `all` | where to start (section 4). Immutable |
| `opt_start_seq` / `opt_start_time` | none | stream sequence / `datetime` for the by-start policies |
| `replay_policy` | `instant` | `original` replays at publish speed. Immutable |
| `filter_subject` / `filter_subjects` | all | one or a list, never both (10136); no overlap within the list (10138) |
| `ack_policy` | `explicit` | `explicit`, `all` (acks everything up to this one), `none`. Immutable. (`flow_control` is for stream sourcing) |
| `ack_wait` | 30 | seconds to ack before redelivery |
| `max_deliver` | -1 (unlimited) | delivery attempts |
| `backoff` | none | list of seconds per redelivery (section 6) |
| `max_ack_pending` | 1000 | max unacked **across all clients** of the consumer |
| `max_waiting` | 512 | max outstanding pull requests. Immutable |
| `headers_only` | False | empty body plus `Nats-Msg-Size` header |
| `inactive_threshold` | none; 5 s for ephemerals | delete after idle. **Also deletes a durable** |
| `num_replicas` | 0 (inherit) | cluster only |
| `mem_storage` | False | keep consumer state in memory |
| `deliver_subject`, `deliver_group` | none | push / push queue group |
| `flow_control`, `idle_heartbeat` | none | push only |
| `rate_limit_bps`, `sample_freq` | none | push rate limit / ack sampling; not tested |
| `pause_until` | none | RFC 3339 string (2.11) |
| `priority_policy`, `priority_groups`, `priority_timeout` | none | pull priority groups (2.11+) |

nats-py 2.17.0 has no fields for the server's per-pull limits (`max_batch`, `max_expires`, `max_bytes`).

Provisioning rules (tested):

- `add_consumer` is **create or update**. Changing `ack_wait` or the filter applies silently; changing `deliver_policy` or `ack_policy` raises `ServerError` 10012. Omitted fields revert to defaults: always pass the full config.
- `pull_subscribe(subject, durable=X, config=...)` on an **existing** durable silently ignores both config and subject. MUST create with `add_consumer`, then attach with `pull_subscribe_bind`.
- A filter that matches nothing in the stream (typo) can be accepted; the consumer just receives nothing. MUST test filters.
- Work-queue streams: filters of different consumers MUST be disjoint (10100, 10099 for a second unfiltered one), ack explicit (10084, 10098), deliver all (10101).

## 4. Deliver policies (only matter when the consumer is created)

| `DeliverPolicy` | Starts at | Use |
|---|---|---|
| `ALL` | first retained | workers, rebuild |
| `NEW` | messages published after creation | live tail |
| `LAST` | the newest one | current value |
| `LAST_PER_SUBJECT` | newest per subject; needs a filter (10094) | load current state |
| `BY_START_SEQUENCE` | `opt_start_seq` | resume from checkpoint |
| `BY_START_TIME` | `opt_start_time` | replay from an incident |

A durable that already exists resumes from its own position. To re-read: create a new consumer, or `js.reset_consumer(stream, name, seq=N)` (server 2.14+).

## 5. Acks

| Call | Effect | When |
|---|---|---|
| `await msg.ack()` | done; fire-and-forget (a lost ack means redelivery) | cheap, duplicates harmless |
| `await msg.ack_sync(timeout=1)` | done, server confirmed | after expensive or side-effecting work |
| `await msg.nak(delay=5)` | redeliver after delay (seconds) | transient failure |
| `await msg.nak()` | redeliver **immediately**, ignoring `ack_wait` and `backoff` | handing back on shutdown |
| `await msg.in_progress()` | restart the `ack_wait` timer; repeatable | long work |
| `await msg.term()` | never redeliver. **Deletes** on a work queue | poison message, after saving a copy |

A second final ack raises `nats.errors.MsgAlreadyAckdError`. `term()` takes no reason in nats-py; `await nc.publish(msg.reply, b"+TERM why")` records one in the advisory.

- MUST ack only after the work is durably done.
- MUST NOT use `nak()` without delay for failures: it creates a hot retry loop.
- MUST NOT `term()` for transient errors.

## 6. AckWait, heartbeats, BackOff, MaxDeliver, MaxAckPending

```
ack_wait=30, long job:
 t=0 deliver     in_progress at t=10, 20, 30, 40       t=45 ack_sync     -> one delivery
 t=0 deliver     (silence)          t=30 redelivered to another worker   -> job runs twice
```

- The timer starts at **delivery**, also for messages waiting in your own buffer (tested). MUST NOT fetch more than you can start and finish (or heartbeat) within `ack_wait`.
- Long jobs: MUST send `in_progress()` about every `ack_wait / 3`, and MUST bound the job with a timeout, or heartbeats keep a hung job forever. Blocking code stops the heartbeat: use `asyncio.to_thread` or a subprocess.
- Keep `ack_wait` short (30-60 s) and heartbeat; do not set it to hours, or a dead worker is noticed late.

**BackOff** is a per-attempt list that replaces the ack timeout: `backoff=[1, 3]`, `max_deliver=4`, never acked -> deliveries at 0, 1, 4, 7 s (last value repeats).

- `backoff[0]` **replaces** `ack_wait`. `max_deliver` MUST be >= `len(backoff)` (10116).
- Plain `nak()` ignores backoff. `nak(delay=d)` does **not**: actual wait for delivery n is `max(0, d + backoff[min(n,len)-1] - backoff[0])`.
- MUST choose one: `ack_wait` + `nak(delay=...)` (recommended) **or** `backoff` and never nak.

**MaxDeliver.** After the last attempt the consumer abandons the message and publishes `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>`. The message stays in the stream (stuck on a work queue). No built-in dead-letter queue.

- Advisory timing (tested): it can wait until the consumer **receives another pull request**. With a worker polling it fired when `ack_wait` expired; with nobody pulling it sometimes did not fire until someone did. MUST keep workers pulling, and MUST NOT treat a missing advisory as proof that nothing was abandoned.
- Raising `max_deliver` later did not revive an exhausted message.
- MUST set a finite `max_deliver` and a dead-letter path ([07](07-jetstream-patterns.md), pattern 2).
- A worker that dies or hangs on the last attempt runs none of your code. `worker.py` below dead-letters only failures it sees: in production MUST also run the advisory forwarder from that pattern.

**MaxAckPending** is the consumer-wide cap on in-flight messages. At the cap, fetches just time out. Size it >= workers x concurrency x batch. `1` gives strict one-at-a-time order, also across `nak(delay)`; with more, redelivered messages arrive after newer ones.

## 7. Fetching

`await psub.fetch(batch=1, timeout=5, heartbeat=None, min_pending=None, min_ack_pending=None, priority=None)`

| Situation | Result |
|---|---|
| fewer than `batch` available | partial list |
| nothing, no `heartbeat` | `nats.errors.TimeoutError` (normal) |
| nothing, with `heartbeat=` | `nats.js.errors.FetchTimeoutError` (subclass) |
| connection lost while waiting | `nats.js.errors.FetchDisconnectedError` (subclass; catch first) |
| consumer deleted | `nats.js.errors.ServiceUnavailableError` at once |
| after graceful server shutdown, `fetch(1)` | may raise a **spurious `asyncio.CancelledError`** |

The last row is [nats.py #1113](https://github.com/nats-io/nats.py/issues/1113) (2.17.0; fix [PR 1116](https://github.com/nats-io/nats.py/pull/1116) unmerged when checked). Without the guard below the worker task dies silently. Needs Python 3.11+ (`cancelling()`).

## 8. A robust worker

```python
# file: worker.py
"""python worker.py         demo: reset and create streams, run sample jobs, assert, exit
   python worker.py serve   run until SIGINT/SIGTERM; provisions nothing (run the demo once first)"""
import asyncio
import contextlib
import os
import signal
import sys
import time

import nats
from nats.js import api
from nats.js.errors import APIError, FetchDisconnectedError, NotFoundError

STREAM, DURABLE = "WRK", "wrk-workers"
ACK_WAIT = 2            # demo value; use 30+ in production
MAX_DELIVER = 3
JOB_TIMEOUT = 60
GRACE = 10              # seconds given to in-flight jobs on shutdown


class Poison(Exception):
    """This message can never succeed."""


async def heartbeat(msg):
    while True:
        await asyncio.sleep(ACK_WAIT / 3)
        with contextlib.suppress(nats.errors.Error):
            await msg.in_progress()


async def dead_letter(js, msg, reason):
    seq = msg.metadata.sequence.stream
    await js.publish(f"wrkdlq.{msg.subject}", msg.data, headers={      # store FIRST
        "Nats-Msg-Id": f"dlq-{STREAM}-{seq}", "X-Reason": reason[:200]})
    await msg.term()


async def process(js, msg, handler):
    beat = asyncio.create_task(heartbeat(msg))
    try:
        async with asyncio.timeout(JOB_TIMEOUT):
            await handler(msg)
    except asyncio.CancelledError:
        await msg.nak()                       # shutting down: hand back now
        raise
    except Poison as e:
        await dead_letter(js, msg, str(e))
    except Exception as e:
        attempt = msg.metadata.num_delivered
        if attempt >= MAX_DELIVER:
            await dead_letter(js, msg, repr(e))
        else:
            await msg.nak(delay=min(2 ** (attempt - 1), 60))
    else:
        await msg.ack_sync(timeout=2)
    finally:
        beat.cancel()


async def consume(nc, psub, handler, stop: asyncio.Event, concurrency=2):
    js = nc.jetstream()
    tasks: set[asyncio.Task] = set()
    stopping = asyncio.create_task(stop.wait())

    async def run(msg):
        try:
            await process(js, msg, handler)
        except nats.errors.Error as e:        # ack/DLQ not confirmed: redelivery follows
            print("could not settle message:", e)

    while not stop.is_set() and not nc.is_closed:
        if len(tasks) >= concurrency:         # full: wait for a slot OR for shutdown
            await asyncio.wait({stopping, *tasks}, return_when=asyncio.FIRST_COMPLETED)
            continue
        if not nc.is_connected:
            await asyncio.sleep(0.25)
            continue
        msgs = []
        try:                                  # fetch only when a slot is free
            msgs = await psub.fetch(1, timeout=1)
        except FetchDisconnectedError:        # subclass of TimeoutError: catch first
            await asyncio.sleep(0.5)
        except nats.errors.TimeoutError:
            pass                              # idle
        except asyncio.CancelledError:        # nats.py #1113
            if asyncio.current_task().cancelling():
                raise                         # a real cancellation
            await asyncio.sleep(0.5)
        except (APIError, nats.errors.Error) as e:
            print("fetch failed:", e)
            await asyncio.sleep(1)
        for msg in msgs:
            task = asyncio.create_task(run(msg))
            tasks.add(task)
            task.add_done_callback(tasks.discard)

    stopping.cancel()
    if tasks:                                 # graceful: let running jobs finish
        _, late = await asyncio.wait(tasks, timeout=GRACE)
        for t in late:
            t.cancel()
        await asyncio.gather(*late, return_exceptions=True)


async def provision(js, reset):
    if reset:                                 # demo only: destroys data
        for name in (STREAM, "WRK_DLQ"):
            with contextlib.suppress(NotFoundError):
                await js.delete_stream(name)
    await js.add_stream(api.StreamConfig(
        name=STREAM, subjects=["wrk.>"], retention=api.RetentionPolicy.WORK_QUEUE,
        discard=api.DiscardPolicy.NEW, max_msgs=100_000))
    await js.add_stream(api.StreamConfig(name="WRK_DLQ", subjects=["wrkdlq.>"],
                                         max_age=14 * 24 * 3600))
    await js.add_consumer(STREAM, api.ConsumerConfig(
        durable_name=DURABLE, ack_policy=api.AckPolicy.EXPLICIT,
        ack_wait=ACK_WAIT, max_deliver=MAX_DELIVER, max_ack_pending=100))


async def main(serve: bool):
    errors, seen = [], {}

    async def on_error(e):
        errors.append(e)
        print("nats error:", repr(e))

    async def handler(msg):                   # business logic; MUST be idempotent
        kind = msg.subject.split(".")[1]
        seen.setdefault(kind, []).append(msg.metadata.num_delivered)
        if kind == "slow":
            await asyncio.sleep(ACK_WAIT * 1.5)
        if kind == "poison":
            raise Poison("bad input")
        if kind == "broken" or (kind == "flaky" and msg.metadata.num_delivered == 1):
            raise RuntimeError("downstream unavailable")

    nc = await asyncio.wait_for(                    # connect() alone can block forever
        nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"),
                     max_reconnect_attempts=-1,             # default: give up after 60
                     error_cb=on_error, drain_timeout=10), 15)
    js = nc.jetstream()
    if not serve:                                   # services bind; a deploy job provisions
        await provision(js, reset=True)

    stop = asyncio.Event()
    for sig in (signal.SIGINT, signal.SIGTERM):
        asyncio.get_running_loop().add_signal_handler(sig, stop.set)

    # two subscriptions on one durable stand in for two worker processes
    subs = [await js.pull_subscribe_bind(consumer=DURABLE, stream=STREAM) for _ in range(2)]
    async with asyncio.TaskGroup() as tg:     # a dead loop must take the process down
        for psub in subs:
            tg.create_task(consume(nc, psub, handler, stop))
        if not serve:
            for kind in ("ok", "slow", "flaky", "poison", "broken"):
                await js.publish(f"wrk.{kind}", b"{}", headers={"Nats-Msg-Id": f"demo-{kind}"})
            async with asyncio.timeout(30):
                while (await js.stream_info(STREAM)).state.messages:
                    await asyncio.sleep(0.2)
            stop.set()

    if nc.is_closed:
        sys.exit("connection closed unexpectedly")
    for psub in subs:
        await psub.unsubscribe()              # BEFORE drain, see section 11
    started = time.monotonic()
    if nc.is_connected:
        await nc.drain()
    else:
        await nc.close()                      # drain() raises while reconnecting
    if not serve:
        assert time.monotonic() - started < 5
        assert seen == {"ok": [1], "slow": [1], "flaky": [1, 2],
                        "poison": [1], "broken": [1, 2, 3]}, seen
        nc2 = await nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"))
        assert (await nc2.jetstream().stream_info("WRK_DLQ")).state.messages == 2
        await nc2.close()
        print("OK", seen)


asyncio.run(main(serve=sys.argv[1:] == ["serve"]))
```

## 9. Scaling workers

- Start more processes bound to the **same durable**. Each message goes to one of them.
- Different job types with different cost or limits: one consumer each, disjoint filters.
- Concurrency per process = the in-flight task limit. `batch > 1` only for short jobs.
- Wait for a free slot **or** the stop signal. Blocking only on a semaphore delays shutdown until a job finishes, so the grace period never applies.
- Raise `max_ack_pending` if workers sit idle while `num_pending > 0` and ack pending is at the cap.
- Priority groups (2.11+; `prioritized` 2.12+; pull only): `PINNED` one active client with failover, `OVERFLOW` helpers join above a backlog, `PRIORITIZED` by `priority` 0-9. Bind with `priority_group=`.
- `js.pause_consumer(stream, name, rfc3339_str)` / `js.resume_consumer` stop delivery for maintenance.

## 10. Restart and reconnect

| Event | What happens | Your job |
|---|---|---|
| Worker crashes | unacked messages return after `ack_wait` | idempotency |
| Server restarts | file streams and durables survive; pending pulls are dropped | keep looping; guard #1113 |
| Connection lost | nats-py reconnects; default gives up after 60 attempts, then closed for good | `max_reconnect_attempts=-1` |
| Ack sent while disconnected | not confirmed; expect redelivery | handle errors, idempotency |
| Push / ordered subscriptions after restart | resumed by themselves (tested) | |

## 11. Graceful shutdown, and the drain trap

```
SIGTERM -> set stop -> stop fetching -> wait for jobs (grace) -> nak the rest
        -> await psub.unsubscribe() for every pull subscription -> await nc.drain()
```

**Trap (reproduced 3/3, with `fetch(1)` and `fetch(5)`):** a pull subscription still subscribed after a `fetch` that got nothing makes `nc.drain()` block for the whole `drain_timeout` (default 30 s); `DrainTimeoutError` goes to `error_cb` and `drain()` returns normally. Unsubscribing the pull subscription first makes drain immediate. In an orchestrator the hang can exceed the kill grace period.

**Second trap:** During `nc.drain()` a handler can still `publish`, `respond` and `msg.ack()`, but every call that waits for a reply (`nc.request`, `js.publish`, `ack_sync`, and so KV and Object Store) times out, because drain also unsubscribes the reply inbox. The server may already have acted (observed: the JetStream message was stored and the ack applied). Finish handlers and their `ack_sync` before draining.

- MUST `unsubscribe()` pull subscriptions before `nc.drain()`. This does not delete the durable.
- MUST call `nc.close()` instead when not connected: `drain()` raises `ConnectionReconnectingError` during an outage.
- MUST NOT rely on `drain()` to wait for your own job tasks: it only knows subscriptions.
- MUST NOT cancel the fetching task as the normal stop signal; use an Event and a short fetch timeout.

## 12. Push and ordered consumers, lag

Push with a callback: **returning normally auto-acks**, an exception leaves the message to redeliver after `ack_wait` (reported to `error_cb`), `manual_ack=True` disables auto-ack. Callbacks of one subscription run one at a time. `queue="x"` creates durable `x` shared by subscribers.

Ordered: no acks, delivered in order, library recreates the consumer after a gap. When the server-side consumer vanished, recovery took about 20 s with the default heartbeat and 4 s with `idle_heartbeat=1`. MUST NOT use it for work that must not be lost mid-processing: there is nothing to redeliver after your crash. In 2.17.0 MUST NOT combine it with `BY_START_TIME`: it stops after its first reset ([#1094](https://github.com/nats-io/nats.py/issues/1094), fixed after the release; source-read, not reproduced).

**Lag** = how far a consumer is behind. Monitor per consumer:

| `ConsumerInfo` field | Alert when |
|---|---|
| `num_pending` (not yet delivered) | grows steadily: add workers |
| `num_ack_pending` (in flight) | stuck at `max_ack_pending`: slow or hung handlers |
| `num_redelivered` | rising: crashes, timeouts, failing handlers |
| `num_waiting` (open pull requests) | 0 for long while pending > 0: workers are gone or all busy |
| `ack_floor.stream_seq` | not moving: one message blocks |

Also watch `MAX_DELIVERIES` and `MSG_TERMINATED` advisories and the DLQ size ([10](10-testing-and-operations.md)).

```python
# file: consumers_tour.py
import asyncio
import contextlib
import os

import nats
from nats.js import api
from nats.js.errors import NotFoundError


async def read(js, **cfg):
    """Read everything a throwaway pull consumer with this config sees."""
    info = await js.add_consumer("TOUR", api.ConsumerConfig(inactive_threshold=30, **cfg))
    psub = await js.pull_subscribe_bind(consumer=info.name, stream="TOUR")
    try:
        msgs = await psub.fetch(20, timeout=1)
    except nats.errors.TimeoutError:
        msgs = []
    for m in msgs:
        await m.ack()
    await psub.unsubscribe()
    await js.delete_consumer("TOUR", info.name)
    return [m.data.decode() for m in msgs]


async def main():
    nc = await nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"))
    js = nc.jetstream()
    with contextlib.suppress(NotFoundError):
        await js.delete_stream("TOUR")                  # demo reset only
    await js.add_stream(api.StreamConfig(name="TOUR", subjects=["tour.>"]))
    for subject, body in [("a", "a1"), ("b", "b1"), ("a", "a2"), ("b", "b2")]:
        await js.publish(f"tour.{subject}", body.encode())

    P = api.DeliverPolicy
    assert await read(js) == ["a1", "b1", "a2", "b2"]
    assert await read(js, filter_subject="tour.a") == ["a1", "a2"]
    assert await read(js, deliver_policy=P.LAST) == ["b2"]
    assert await read(js, deliver_policy=P.LAST_PER_SUBJECT, filter_subject="tour.*") == ["a2", "b2"]
    assert await read(js, deliver_policy=P.BY_START_SEQUENCE, opt_start_seq=3) == ["a2", "b2"]
    assert await read(js, deliver_policy=P.NEW) == []

    # ordered consumer: read-only, no acks
    sub = await js.subscribe("tour.>", stream="TOUR", ordered_consumer=True)
    seen = []
    while len(seen) < 4:
        seen.append((await sub.next_msg(timeout=2)).data.decode())
    await sub.unsubscribe()
    assert seen == ["a1", "b1", "a2", "b2"]

    # push queue group: two members share one durable; returning from cb acks
    got, done = [], asyncio.Event()

    async def on_msg(msg):
        got.append(msg.data.decode())
        if len(got) == 4:
            done.set()

    members = [await js.subscribe("tour.>", stream="TOUR", queue="tour-push", cb=on_msg)
               for _ in range(2)]
    await asyncio.wait_for(done.wait(), 5)
    assert sorted(got) == ["a1", "a2", "b1", "b2"]
    for m in members:
        await m.unsubscribe()

    # lag report
    await js.add_consumer("TOUR", api.ConsumerConfig(durable_name="slowpoke"))
    for c in await js.consumers_info("TOUR"):           # first page only (256)
        print(f"{c.name:10} pending={c.num_pending} ack_pending={c.num_ack_pending} "
              f"redelivered={c.num_redelivered} waiting={c.num_waiting}")
    assert (await js.consumer_info("TOUR", "slowpoke")).num_pending == 4
    await nc.drain()
    print("OK")


asyncio.run(main())
```

## Sources

- https://docs.nats.io/nats-concepts/jetstream/consumers
- https://docs.nats.io/learn/jetstream/acknowledgment
- https://docs.nats.io/learn/jetstream/delivery-and-acknowledgment
- https://docs.nats.io/learn/jetstream/ordered-consumer
- https://docs.nats.io/learn/monitoring/advisories-and-events
- https://www.synadia.com/blog/pull-consumer-priority-groups
- https://github.com/nats-io/nats.py/issues/1113
- https://github.com/nats-io/nats.py/pull/1116
- https://github.com/nats-io/nats.py/issues/1094
- https://github.com/nats-io/nats.py/blob/main/nats/CHANGELOG.md
