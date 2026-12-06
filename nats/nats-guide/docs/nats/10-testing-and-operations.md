# Testing and operations

Checked 2026-12-05: nats-server 2.15.3, nats-py 2.17.0, pytest 9.2.0, pytest-asyncio 1.5.0, vitest 5.1.2. Siblings: [INDEX](INDEX.md), [server and security](01-server-and-security.md), [Python client](03-python-client.md), [consumers](06-jetstream-consumers.md), [patterns](07-jetstream-patterns.md), [KV and services](08-kv-objectstore-services.md), [TypeScript](09-typescript.md).

## Testing rules

- MUST test against a real `nats-server`. MUST NOT mock the client to prove delivery, ack, redelivery, permissions or reconnect behaviour.
- MUST use unique stream and subject names per test and delete them: one server is shared.
- MUST give every wait a timeout. MUST NOT `sleep` to wait for a subscription; `await nc.flush()`.
- Pin the server version in CI to the production version.

| Option | Use when |
|---|---|
| Local binary fixture (below) | default: fast, no Docker |
| `testcontainers[nats]==4.15.0`: `from testcontainers.community.nats import NatsContainer`, `NatsContainer("nats:2.15.3-alpine", jetstream=True)`, `.nats_uri()` | CI already uses Docker. Always pass the image (default is `latest`). Container not run here |
| `pytest-nats` 0.0.2 (third party, new, Python >= 3.11): `nats_server = nats_server_fixture(jetstream=True)` | small projects accepting a young dependency |
| `@testcontainers/nats` 12.2.2 | TS with Docker. Sets user/password `test`/`test`; use `getConnectionOptions()`. Not run here |

### pytest

Uses `NATS_URL` if set; otherwise starts a private `nats-server` from `PATH`; otherwise `nats://localhost:4222`.

```ini
# file: pytest.ini
[pytest]
asyncio_mode = auto
asyncio_default_fixture_loop_scope = function
```

```python
# file: conftest.py
import json
import os
import shutil
import subprocess
import time
import urllib.request
import uuid

import nats
import pytest
import pytest_asyncio


@pytest.fixture(scope="session")
def nats_url(tmp_path_factory):
    url = os.environ.get("NATS_URL")
    binary = shutil.which("nats-server")
    if url or not binary:
        yield url or "nats://localhost:4222"
        return
    work = tmp_path_factory.mktemp("nats")
    proc = subprocess.Popen(
        [binary, "-a", "127.0.0.1", "-p", "-1", "-m", "-1", "-js", "-sd", str(work / "js"),
         "--ports_file_dir", str(work), "-l", str(work / "nats.log")]
    )
    try:
        deadline = time.monotonic() + 10
        while True:
            assert proc.poll() is None, "nats-server exited during startup"
            try:
                ports = json.loads(next(work.glob("*.ports")).read_text())
                urllib.request.urlopen(ports["monitoring"][0] + "/healthz", timeout=1).read()
                break
            except (StopIteration, OSError, ValueError, KeyError):
                assert time.monotonic() < deadline, "nats-server not ready"
                time.sleep(0.05)
        yield ports["nats"][0]
    finally:
        proc.terminate()
        proc.wait(timeout=10)


@pytest_asyncio.fixture
async def nc(nats_url):
    client = await nats.connect(nats_url, connect_timeout=2)
    yield client
    await client.close()


@pytest_asyncio.fixture
async def stream(nc):
    """A throwaway stream; yields (js, stream_name, subject)."""
    token = uuid.uuid4().hex[:8]
    name, subject = f"T_{token}", f"t.{token}.job"
    js = nc.jetstream()
    await js.add_stream(name=name, subjects=[subject])
    yield js, name, subject
    await js.delete_stream(name)
```

```python
# file: test_orders.py
import uuid

from nats.js.api import ConsumerConfig


async def test_request_reply(nc):
    subject = f"price.{uuid.uuid4().hex}"

    async def handler(msg):
        await msg.respond(b"42")

    await nc.subscribe(subject, cb=handler)
    await nc.flush()
    assert (await nc.request(subject, b"", timeout=2)).data == b"42"


async def test_publish_is_deduplicated(stream):
    js, _, subject = stream
    first = await js.publish(subject, b"x", headers={"Nats-Msg-Id": "order-1"})
    second = await js.publish(subject, b"x", headers={"Nats-Msg-Id": "order-1"})
    assert not first.duplicate and second.duplicate


async def test_nak_redelivers(stream):
    js, name, subject = stream
    await js.publish(subject, b"x")
    sub = await js.pull_subscribe(subject, durable="w", stream=name,
                                  config=ConsumerConfig(ack_wait=5, max_deliver=3))
    (first,) = await sub.fetch(1, timeout=2)
    await first.nak()
    (second,) = await sub.fetch(1, timeout=2)
    assert second.metadata.num_delivered == 2
    await second.ack_sync()
    assert (await sub.consumer_info()).num_ack_pending == 0
```

Also test: handler raising, duplicate delivery (idempotency), poison message (`term` / `max_deliver`), each role's permissions with the production config, and server restart while the service runs.

### vitest

Run `nats-server -js` (or start a container in a global setup), then `npx vitest run` with `vitest@5.1.2`. Use unique names, as in pytest.

```ts
// file: orders.test.ts
import { connect, type NatsConnection } from "@nats-io/transport-node";
import { afterAll, beforeAll, expect, test } from "vitest";

let nc: NatsConnection;
beforeAll(async () => { nc = await connect({ servers: process.env.NATS_URL ?? "nats://localhost:4222" }); });
afterAll(async () => { await nc?.drain(); });

test("request-reply", async () => {
  const subject = `price.${crypto.randomUUID()}`;
  nc.subscribe(subject, { callback: (_err, msg) => { msg.respond("42"); } });
  await nc.flush();
  const reply = await nc.request(subject, "", { timeout: 2000 });
  expect(reply.string()).toBe("42");
});
```

## Observability

| Signal | Where | Alert when |
|---|---|---|
| Server health | `/healthz` (also `?js-meta-only=true`) | non-200 |
| Slow consumers | `/varz` `slow_consumers` | increasing |
| Connections, memory, CPU | `/varz` | near limits |
| JetStream usage | `/jsz`; stream bytes vs `max_bytes` | > 80% |
| Consumer lag | consumer info `num_pending` | rising over time |
| Stuck processing | `num_ack_pending` at `max_ack_pending`, `num_redelivered` | sustained / rising |
| Exhausted or terminated messages | advisories `$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.<stream>.<consumer>` and `...MSG_TERMINATED...` | any |
| Client errors | `error_cb`, disconnect/reconnect callbacks | any `SlowConsumerError`, permission violation, flapping |

- MUST register `error_cb` / watch `nc.status()`: permission violations and client-side drops are visible nowhere else.
- MUST set `name=` on every connection so `/connz` identifies it.
- `MAX_DELIVERIES` can wait for the consumer's next pull request, so it can lag or seem missing (observed). Keep workers pulling, and do not make it the only dead-letter signal.
- Advisories are core messages (not stored). To keep them, capture the subjects in a stream.
- Prometheus (documented, not run here): `prometheus-nats-exporter -jsz=all -prefix nats -port 7777 http://localhost:8222`.
- Tracing: no verified guidance. General practice: propagate a trace context header (e.g. `traceparent`) and log subject, stream sequence and delivery count.

Dead-letter and lag check (fragment; `events` is an `asyncio.Queue`, `sub` a pull subscription on consumer `w` of stream `OBS`):

```python
await nc.subscribe("$JS.EVENT.ADVISORY.CONSUMER.MSG_TERMINATED.OBS.*", cb=events.put)
(msg,) = await sub.fetch(1, timeout=2)
await msg.term()
advisory = json.loads((await asyncio.wait_for(events.get(), 5)).data)
log.error("terminated stream_seq=%s", advisory["stream_seq"])

info = await js.consumer_info("OBS", "w")
log.info("pending=%s ack_pending=%s redelivered=%s",
         info.num_pending, info.num_ack_pending, info.num_redelivered)
```

## Debugging checklist

Check in order: server `/healthz` and log; client `error_cb`; `/connz?subs=1&auth=1` (who is connected and subscribed); stream and consumer info.

| Symptom | Likely cause |
|---|---|
| `NoRespondersError` | nobody subscribed: wrong subject, wrong account, service down, subscribe not yet flushed |
| Python request times out, responder is fine | publish permission or inbox prefix denied (see `error_cb`); default timeout is only 0.5 s |
| Publisher gets no error, nothing arrives | core NATS is at-most-once; permission violation; TS dropped it while disconnected |
| `NoStreamResponseError` on publish | no stream covers the subject, or quorum lost |
| `err_code=10039` | account lacks `jetstream` |
| Redeliveries, duplicate work | processing longer than `ack_wait` (use `in_progress()`), missing ack, handler crash |
| Consumer receives nothing | filter mismatch; `max_ack_pending` reached; another instance owns the work; deliver policy |
| Messages vanish in a Python subscriber | `SlowConsumerError`: client dropped them |
| Disconnects, `slow_consumers` rising | consumer too slow or blocking the event loop |
| Python connection CLOSED, never reconnects | headers pushed a message over `max_payload` (client checks only payload size), or another fatal `-ERR` |
| Python shutdown takes 30 s, `DrainTimeoutError` | pull subscription not unsubscribed before `nc.drain()` |
| `connect()` hangs | wrap in `asyncio.wait_for` |
| Connect fails TLS on Python 3.13 | CA lacks `keyUsage`; name not in SAN |
| Expired KV key returns an entry | with delete markers: Python `value is None`, TS `operation` `"PURGE"` |
| Per-key TTL longer than requested | raised to the bucket marker TTL when history > 1 |

```bash
curl -s localhost:8222/healthz
curl -s localhost:8222/varz | grep -E '"slow_consumers"|"connections"'
curl -s 'localhost:8222/connz?subs=1&auth=1'
curl -s 'localhost:8222/jsz?streams=true&consumers=true'
```

`nats` CLI (v0.5.2) is useful for the same checks (`nats stream info`, `nats consumer info`, `nats sub`, `nats server report jetstream`), but **its command syntax is unverified here**: check `nats --help`.

Guard against the header trap before publishing, with `wire_size` from `core_basics.py` ([02](02-core-nats.md#request-reply)):

```python
size = wire_size(data, headers)
if size > nc.max_payload:
    raise ValueError(f"message of {size} bytes exceeds max_payload {nc.max_payload}")
```

## Graceful shutdown (Python)

Rules:
- MUST handle SIGTERM: stop pulling, finish or `nak` fetched messages, ack, then `await nc.drain()`.
- MUST `unsubscribe()` pull subscriptions before `nc.drain()`. In nats-py 2.17.0, a pull subscription still subscribed after a `fetch` that got nothing makes `nc.drain()` block for the whole `drain_timeout` (default 30 s); `DrainTimeoutError` goes to `error_cb` and `drain()` returns normally.
- During `nc.drain()` a handler can still `publish`, `respond` and `msg.ack()`, but every call that waits for a reply (`nc.request`, `js.publish`, `ack_sync`, and so KV and Object Store) times out, because drain also unsubscribes the reply inbox. The server may already have acted (observed: the JetStream message was stored and the ack applied).
- Core subscriptions whose handlers only publish or reply: `nc.drain()` alone finishes queued callbacks. If handlers wait for replies: drain the subscriptions first, finish handlers, then the connection ([02](02-core-nats.md#production-connection-and-shutdown)).
- Micro services: MUST NOT call `svc.stop()` first, or leave `async with add_service(...)` as the shutdown path: queued requests are lost. For downstream calls use a second connection ([08](08-kv-objectstore-services.md#services-natsmicro)).
- `drain()` raises `ConnectionReconnectingError` while reconnecting: fall back to `close()`.
- `closed_cb` and `disconnected_cb` also fire on a normal drain. Treat them as failures only if you did not ask to stop; then exit non-zero so the supervisor restarts.
- The supervisor's kill timeout MUST exceed `drain_timeout` (default 30 s) plus the longest job.
- TypeScript differs: see [09](09-typescript.md) (drain does not await handlers).

```python
# file: shutdown_demo.py
"""A service with a responder and a pull worker. The demo sends itself SIGTERM under load."""
import asyncio
import logging
import os
import signal

import nats
from nats.js.api import ConsumerConfig
from nats.js.errors import FetchDisconnectedError

URL = os.environ.get("NATS_URL", "nats://localhost:4222")
log = logging.getLogger("app")


async def serve(stop: asyncio.Event, ready: asyncio.Event) -> None:
    lost = False

    async def on_error(e):
        log.error("nats error: %r", e)

    async def on_closed():
        nonlocal lost
        if not stop.is_set():  # unexpected and permanent
            lost = True
            stop.set()

    nc = await asyncio.wait_for(
        nats.connect(URL, name="demo-svc", max_reconnect_attempts=-1,
                     error_cb=on_error, closed_cb=on_closed),
        timeout=15,
    )

    async def on_request(msg):
        await asyncio.sleep(0.05)  # one callback at a time per subscription
        await msg.respond(b"42")

    async def work():
        sub = await nc.jetstream().pull_subscribe_bind(consumer="workers", stream="DEMO")
        while not stop.is_set():
            try:
                msgs = await sub.fetch(5, timeout=1)
            except FetchDisconnectedError:  # subclass of TimeoutError: catch first
                await asyncio.sleep(0.5)
                continue
            except nats.errors.TimeoutError:
                continue
            except asyncio.CancelledError:  # nats.py bug #1113 in 2.17.0
                if asyncio.current_task().cancelling():
                    raise  # a real cancellation
                await asyncio.sleep(0.5)
                continue
            except Exception:
                log.exception("fetch failed")
                await asyncio.sleep(1)
                continue
            for msg in msgs:
                if stop.is_set():
                    await msg.nak()  # hand unstarted work to another instance
                    continue
                try:
                    await asyncio.sleep(0.02)  # the job
                    await msg.ack()
                except Exception:
                    log.exception("job failed")
                    await msg.nak(delay=5)
        await sub.unsubscribe()  # required before nc.drain(), see rules

    await nc.subscribe("demo.price", queue="price", cb=on_request)
    worker = asyncio.create_task(work())
    await nc.flush()
    ready.set()
    await stop.wait()
    if not nc.is_closed:
        try:
            await worker  # acks must be sent before the connection drains
            await nc.drain()
        except nats.errors.ConnectionReconnectingError:
            await nc.close()
    if lost:
        raise SystemExit(1)


async def main() -> None:
    stop, ready = asyncio.Event(), asyncio.Event()
    loop = asyncio.get_running_loop()
    for sig in (signal.SIGINT, signal.SIGTERM):
        loop.add_signal_handler(sig, stop.set)

    # demo setup; in production this belongs to provisioning
    client = await nats.connect(URL, connect_timeout=2)
    js = client.jetstream()
    await js.add_stream(name="DEMO", subjects=["demo.jobs"])
    try:
        await js.add_consumer("DEMO", ConsumerConfig(durable_name="workers", ack_wait=30))
        for i in range(40):
            await js.publish("demo.jobs", str(i).encode())

        service = asyncio.create_task(serve(stop, ready))
        await asyncio.wait_for(ready.wait(), 20)
        requests = [asyncio.create_task(client.request("demo.price", b"", timeout=5))
                    for _ in range(4)]
        await asyncio.sleep(0.08)
        os.kill(os.getpid(), signal.SIGTERM)

        replies = await asyncio.gather(*requests)
        await asyncio.wait_for(service, 40)
        info = await js.consumer_info("DEMO", "workers")
        print(f"replies={len(replies)}/4 unacked={info.num_ack_pending} left={info.num_pending}")
        assert len(replies) == 4
    finally:
        await js.delete_stream("DEMO")
        await client.drain()


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(main())
```

Messages that were `nak`ed show as unacked until another instance takes them; that is expected.

## Deployment checklist

- [ ] Server and clients pinned ([01](01-server-and-security.md)); config passes `-t` in CI.
- [ ] TLS, per-service users, monitoring private, route auth set.
- [ ] 3 nodes in separate failure domains, R3 for data that matters, all URLs given to clients.
- [ ] Local block storage for `store_dir`; `max_file_store` set to what the volume holds; backups planned and a restore rehearsed.
- [ ] Set `GOMEMLIMIT` below the container memory limit; raise `LimitNOFILE` for large clusters; leave 20-30% CPU headroom.
- [ ] Orchestrator stop signal triggers lame duck (SIGUSR2) with a grace period longer than `lame_duck_duration`. The Helm chart uses 10 s / 30 s with `terminationGracePeriodSeconds: 60`.
- [ ] Roll one node at a time; wait for replicas to be current before the next.
- [ ] Services idempotent; shutdown tested; alerts from the table above.

## AWS

Server hosting. The EBS, EFS and Fargate points follow Synadia's article; the rest is reasoning, not tested on AWS.

- EC2 + EBS is the safest default for JetStream. EKS with the Helm chart: EBS-backed volumes, nodes across 3 AZs.
- Avoid EFS/NFS for `store_dir` by default. Be skeptical of Fargate for JetStream (plausible for core-only, disposable servers).
- Reasoning: load balance at TCP level (NLB, not HTTP) and set `no_advertise` or `client_advertise`; private subnets; security groups open 4222 to clients, 6222 between nodes only, 8222 to monitoring only.

### Lambda

**Documented by AWS:** the execution environment is frozen after an invocation and may be reused; objects outside the handler persist; unfinished background work resumes later; idle connections are purged and reusing one fails; write idempotent code; use reserved concurrency to protect downstreams.

**Measured in a local simulation (not real Lambda):** `asyncio.run()` per invocation with a cached connection made later requests time out. With a persistent loop idle past the server's ping limit, `is_connected` stayed `True`, a `publish` returned normally and **the message was lost**.

**Recommendations (reasoning, not documented by NATS or AWS):**

| Situation | Do |
|---|---|
| Publish from Lambda (default) | connect, JetStream publish with `Nats-Msg-Id`, drain, every invocation |
| Connect latency too high | keep one event loop and connection, publish with ack, retry once on a fresh connection |
| Cached connection + `asyncio.run()` per call | never |
| Fire-and-forget core publish | never; await a PubAck (or at least `flush()`) |
| Subscriptions, long-running consumers, request responders | not Lambda: ECS, EKS or EC2 |

- Bound the whole connect with `asyncio.wait_for`, shorter than the function timeout.
- Attach the function to the VPC with security group access to 4222. Load credentials from a secret store.
- Use a business ID from the event for `Nats-Msg-Id`. Deduplication only covers the stream's duplicate window.

```python
# file: lambda_publish.py
"""Handler composed from locally verified calls; not run on AWS Lambda."""
import asyncio
import json
import os

import nats

URL = os.environ.get("NATS_URL", "nats://localhost:4222")


async def publish_once(subject: str, data: bytes, msg_id: str) -> int:
    nc = await asyncio.wait_for(nats.connect(URL, connect_timeout=2), 5)
    try:
        ack = await nc.jetstream().publish(subject, data, headers={"Nats-Msg-Id": msg_id}, timeout=3)
        return ack.seq
    finally:
        await nc.drain()


def handler(event, context):
    data = json.dumps(event).encode()
    return {"seq": asyncio.run(publish_once("lambda.orders.created", data, event["order_id"]))}


async def _create_demo_stream() -> None:
    nc = await nats.connect(URL, connect_timeout=2)
    await nc.jetstream().add_stream(name="LAMBDA_DEMO", subjects=["lambda.orders.*"])
    await nc.drain()


if __name__ == "__main__":  # local demo only
    asyncio.run(_create_demo_stream())
    first, retry = handler({"order_id": "o-1"}, None), handler({"order_id": "o-1"}, None)
    print(first, retry)
    assert first == retry  # deduplicated: same sequence
```

## Sources

- https://github.com/nats-io/nats.py
- https://github.com/nats-io/nats.js
- https://pypi.org/project/pytest-nats/
- https://github.com/testcontainers/testcontainers-python
- https://node.testcontainers.org/modules/nats
- https://github.com/nats-io/nats-server
- https://docs.nats.io/running-a-nats-service/configuration/monitoring
- https://docs.nats.io/learn/monitoring/prometheus-and-dashboards
- https://docs.nats.io/learn/deployment/sizing-and-resources
- https://docs.nats.io/running-a-nats-service/nats_admin/upgrading_cluster
- https://github.com/nats-io/k8s
- https://github.com/nats-io/natscli
- https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html
- https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html
- https://www.synadia.com/blog/running-nats-on-aws-ec2-ebs-fargate-efs
