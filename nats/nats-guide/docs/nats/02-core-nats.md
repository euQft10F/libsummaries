# Core NATS (Python)

Checked 2026-12-05 with nats-server 2.15.3 and nats-py 2.17.0 (Python 3.13). "Observed" means seen in a local single-server experiment, not a documented guarantee. Programs read `NATS_URL`.

Siblings: [INDEX](INDEX.md), [server and security](01-server-and-security.md), [Python client](03-python-client.md), [JetStream concepts](04-jetstream-concepts.md), [publishing](05-jetstream-streams-and-publishing.md), [consumers](06-jetstream-consumers.md), [KV, objects, services](08-kv-objectstore-services.md), [testing and operations](10-testing-and-operations.md).

## Core or JetStream

Core NATS is **at-most-once**: no storage, no ack, no redelivery. A message with no live subscriber is gone.

| Need | Use |
|---|---|
| Latest-value telemetry, price ticks, cache invalidation | Core pub/sub |
| Synchronous query or command where the caller handles failure | Core request-reply (or [micro service](08-kv-objectstore-services.md)) |
| Work must survive a crash, restart or offline consumer; redelivery; replay | JetStream |
| Publisher must know the message was stored | JetStream publish (PubAck) |
| Latest value per key, compare-and-set | [KV](08-kv-objectstore-services.md) |
| Payload above `max_payload` | [Object Store claim-check](08-kv-objectstore-services.md) |

MUST NOT build retries and acks on top of core pub/sub to imitate durability. Use JetStream.

## Subjects

- MUST use dot-separated tokens, general to specific. Event subjects in this set are `<domain>[.<entity>][.<scope>].<id>.<event>`, e.g. `orders.1234.created` or `billing.invoice.eu.1234.paid`; job queues use `<domain>.jobs.<kind>`. Put tokens you filter or authorize on in the subject.
- MUST limit tokens to `A-Za-z0-9_-` by convention. Subjects are case-sensitive; whitespace is forbidden. Aim for at most about 16 tokens and 256 characters.
- MUST NOT put payload data, request IDs or correlation IDs in subjects (use headers). Stable entity IDs you filter on are fine.
- MUST NOT use `$...` (system: `$JS`, `$KV`, `$O`, `$SRV`, `$SYS`) or `_INBOX...` for application subjects.
- MUST validate every untrusted value before interpolating it. Observed: publishing to `a.*` is accepted and delivered as a literal subject to `a.*` and `a.>` subscribers; a `.` in an ID silently adds a token.
- Add a version token (`orders.v2...`) only for incompatible changes that must run side by side. Subjects are expensive to change later: agree the scheme first.

| Pattern | Matches | Does not match |
|---|---|---|
| `a.*` | `a.b` | `a`, `a.b.c` |
| `a.>` (`>` only as last token) | `a.b`, `a.b.c` | `a` |
| `>` | everything the account permits | |
| `A.*` | `A.b` | `a.b` |

nats-py rejects `a..b`, `a.>.b`, `a.b*` on **subscribe** (`BadSubjectError`). On publish it only rejects empty subjects and whitespace.

## Pub/sub, queue groups, scatter-gather

- `publish` only buffers to the socket. `await nc.flush()` proves the server received it, not that anyone processed it.
- MUST `await nc.flush()` after subscribing if **another** connection will publish immediately (observed without it: 75 of 200 messages lost). Never use `sleep` for this.
- Every plain subscriber gets every message; overlapping subscriptions on one connection each get a copy.
- A queue group delivers each message to one member, picked at random regardless of load. Each distinct group gets its own copy. No redelivery if the member dies mid-processing.
- MUST give all instances of a service the same stable queue name, or every replica does the work.
- Ordering: observed in order from one publishing connection to one subscription. MUST NOT rely on order across publishers, queue members or concurrent handlers.
- Scatter-gather: responders subscribe **without** a queue group; publish with `reply=nc.new_inbox()` (`request` returns only one reply). MUST bound by a deadline, optionally by count and stall gap; treat results as partial.
- With no subscribers, your inbox receives an empty message with header `Status: 503`. MUST NOT count it as a reply.

## Headers and payload limits

- Headers are `dict[str, str]` (non-string values fail). `msg.headers` is `None` when absent; lookup is case-sensitive. Values are trimmed and CR/LF become spaces. `Nats-` keys are reserved. Small metadata only.
- `max_payload` defaults to 1 MiB and counts **headers plus body**. Read it from `nc.max_payload`.
- Body alone too big: `MaxPayloadError`, connection survives.
- **Trap:** nats-py checks only `len(payload)`. If headers push it over, the server drops the socket and the client goes CLOSED with **no reconnect**. MUST check the combined size (`wire_size` in `core_basics.py`).
- Do not raise `max_payload` to ship files (the server warns above 8 MB). Use Object Store.

## Request-reply

`request` publishes with a unique `_INBOX` reply subject and returns the **first** reply.

| Outcome | nats-py | Meaning | Action |
|---|---|---|---|
| Reply | `Msg` | check your error header | handle |
| No subscriber | `nats.errors.NoRespondersError`, immediate | nothing received it | back off with jitter, retry, or report unavailable |
| No reply in time | `nats.errors.TimeoutError` (subclasses `asyncio.TimeoutError`) | **unknown**: it may have run | retry only if idempotent |
| Permission denied | plain `TimeoutError`; violation only in `error_cb` | config bug | fix permissions |

- MUST catch `NoRespondersError` separately: it is **not** a subclass of the timeout error.
- MUST pass `timeout=`. The default is 0.5 s. Size it from responder p99 (about 2-3x).
- No-responders is only raised when *no* subscription matches. Observed: any wildcard tap (`audit.>`) turns it into a timeout.
- A request that timed out **while disconnected stays buffered and is delivered after reconnect** (observed). Responders MUST tolerate late and duplicate requests.
- `msg.respond(data)` **copies the request's headers onto the reply**, including any auth or trace header. When requests carry headers, MUST reply with `nc.publish(msg.reply, data, headers=...)`.
- Errors are your own convention: a handler that raises sends nothing; the exception goes to `error_cb` and the caller times out. MUST catch and reply with an error.
- MUST NOT `request` from a callback to a subject served by the same subscription: callbacks are sequential, so it times out.

One program for subjects, request outcomes, scatter-gather and size limits (queue groups also appear in `nats_service.py` below):

```python
# file: core_basics.py
import asyncio
import os
import random
import re
import uuid

import nats
from nats.errors import NoRespondersError
from nats.errors import TimeoutError as NatsTimeoutError

URL = os.environ.get("NATS_URL", "nats://localhost:4222")


class RemoteError(Exception):
    pass


def token(value: str) -> str:
    """Validate one untrusted subject token."""
    if not re.fullmatch(r"[A-Za-z0-9_-]+", value):
        raise ValueError(f"unsafe subject token: {value!r}")
    return value


def wire_size(payload: bytes, headers: dict[str, str] | None = None) -> int:
    """Bytes the server counts against max_payload."""
    if headers is None:
        return len(payload)
    lines = sum(len(k.strip().encode()) + len(v.strip().encode()) + 4 for k, v in headers.items())
    return len(b"NATS/1.0\r\n") + lines + 2 + len(payload)


async def call(nc, subject, data=b"", *, timeout=1.0, attempts=3, idempotent=False) -> bytes:
    headers = {"Request-Id": uuid.uuid4().hex}  # same id on every attempt, for dedupe
    for attempt in range(1, attempts + 1):
        try:
            msg = await nc.request(subject, data, timeout=timeout, headers=headers)
        except NoRespondersError:
            if attempt == attempts:
                raise
        except NatsTimeoutError:
            if not idempotent or attempt == attempts:
                raise
        else:
            if msg.headers and "Error-Code" in msg.headers:
                raise RemoteError(msg.headers["Error-Code"], msg.headers.get("Error"))
            return msg.data
        await asyncio.sleep(random.uniform(0, 0.05 * 2**attempt))
    raise ValueError("attempts must be >= 1")


async def gather(nc, subject, data=b"", *, deadline=1.0, stall=None, max_replies=None) -> list:
    loop = asyncio.get_running_loop()
    inbox = nc.new_inbox()
    sub = await nc.subscribe(inbox)
    replies = []
    try:
        await nc.publish(subject, data, reply=inbox)
        end = loop.time() + deadline
        while max_replies is None or len(replies) < max_replies:
            wait = end - loop.time()
            if replies and stall is not None:
                wait = min(wait, stall)
            if wait <= 0:
                break
            try:
                msg = await sub.next_msg(timeout=wait)
            except nats.errors.TimeoutError:
                break
            if msg.headers and msg.headers.get("Status") == "503":
                raise NoRespondersError
            replies.append(msg)
    finally:
        await sub.unsubscribe()
    return replies


async def main() -> None:
    server = await nats.connect(URL, name="guide-responder")
    client = await nats.connect(URL, name="guide-client")

    async def double(msg):  # callbacks MUST be coroutine functions
        try:
            body, headers = str(int(msg.data) * 2).encode(), None
        except ValueError:
            body, headers = b"", {"Error-Code": "400", "Error": "not an integer"}
        await server.publish(msg.reply, body, headers=headers)  # not msg.respond: it echoes headers

    def region(name):
        async def cb(msg):
            await server.publish(msg.reply, name)
        return cb

    async def silent(msg):
        pass

    await server.subscribe("guide.math.double", queue="math", cb=double)
    await server.subscribe("guide.math.silent", cb=silent)
    for name in (b"eu", b"us"):
        await server.subscribe("guide.region.ping", cb=region(name))  # no queue: all answer
    await server.flush()  # interest is registered before another connection publishes

    assert await call(client, f"guide.math.{token('double')}", b"21") == b"42"
    for subject, data in [("guide.math.double", b"x"), ("guide.math.nobody", b""), ("guide.math.silent", b"")]:
        try:
            await call(client, subject, data, timeout=0.3)
        except (RemoteError, NoRespondersError, NatsTimeoutError) as exc:
            print(subject, type(exc).__name__, exc)
        else:
            raise AssertionError("expected a failure")

    got = await gather(client, "guide.region.ping", deadline=2, stall=0.2)
    assert sorted(m.data for m in got) == [b"eu", b"us"]

    headers = {"Trace-Id": "abc123"}  # largest publish that fits, headers included
    body = b"x" * (client.max_payload - wire_size(b"", headers))
    assert wire_size(body, headers) == client.max_payload
    await client.publish("guide.big", body, headers=headers)
    await client.flush()
    assert client.is_connected

    await client.drain()
    await server.drain()


asyncio.run(main())
```

## Slow consumers

| Kind | Cause | Effect | Detect |
|---|---|---|---|
| Client side | callback slower than arrival; per subscription 524288 msgs / 128 MiB (`pending_msgs_limit`, `pending_bytes_limit`) | **new messages dropped**, connection stays | `SlowConsumerError` in `error_cb`, once per drop (`.subject`) |
| Server side | client does not read its socket (e.g. blocked event loop) | server closes the connection | disconnect; `slow_consumers` in `/varz` |

MUST set `error_cb`, size limits to peak rate times tolerated lag (bytes too), and scale out with a queue group rather than only raising limits.

## Concurrency and handlers

- nats-py runs **one callback at a time per subscription**. Observed: three 0.2 s messages finished at 0.2, 0.4, 0.6 s; another subscription ran in parallel.
- For I/O-bound concurrency, dispatch to tasks behind a semaphore **acquired in the callback**, so excess stays in the bounded pending queue. Keep task references, and catch inside the task (`error_cb` does not see task exceptions).
- Keep sequential callbacks when order matters.
- MUST NOT block the event loop (`time.sleep`, sync HTTP/DB, heavy CPU): it stalls every subscription and pings. Use `asyncio.to_thread` or a process pool.

## Production connection and shutdown

- MUST use one long-lived connection per process, `name=` it, and set `error_cb`, `disconnected_cb`, `reconnected_cb`, `closed_cb`.
- MUST set `max_reconnect_attempts=-1` for services (default 60 attempts, 2 s apart, then CLOSED for good).
- MUST wrap `connect` in `asyncio.wait_for`: with some options (including `-1`) it blocks forever if the server is down.
- MUST treat an unexpected `closed_cb` as fatal and exit non-zero. Some server errors close the connection permanently. `closed_cb` also fires on a normal drain.
- While disconnected, publishes are buffered (2 MB `pending_size`, then `OutboundBufferLimitError`) and sent after reconnect; they are lost if the process exits first. Subscriptions are restored; messages published by others meanwhile are lost.
- **Trap:** During `nc.drain()` a handler can still `publish`, `respond` and `msg.ack()`, but every call that waits for a reply (`nc.request`, `js.publish`, `ack_sync`, and so KV and Object Store) times out, because drain also unsubscribes the reply inbox. The server may already have acted (observed: the JetStream message was stored and the ack applied). If handlers make such calls, MUST drain your subscriptions first, finish handlers, then drain the connection (`nats.micro` differs: [08](08-kv-objectstore-services.md#services-natsmicro)).
- **Trap:** a pull subscription still subscribed after a `fetch` that got nothing makes `nc.drain()` block for the whole `drain_timeout` (default 30 s); `DrainTimeoutError` goes to `error_cb` and `drain()` returns normally. `unsubscribe()` it first ([06](06-jetstream-consumers.md)).
- `nc.drain()` waits for running callbacks, **not** for tasks you spawned. It raises `ConnectionReconnectingError` while reconnecting; then `close()`.
- The shutdown budget below (10 s + 15 s + final drain) MUST fit the orchestrator's kill grace period.

```python
# file: nats_service.py
import asyncio
import logging
import os
import signal

import nats

URL = os.environ.get("NATS_URL", "nats://localhost:4222")
log = logging.getLogger("nats_service")


class BadRequest(Exception):
    """Caller's fault; the text is sent back."""


class Runtime:
    def __init__(self) -> None:
        self.stop = asyncio.Event()
        self.lost = False
        self.nc = None
        self._subs = []
        self._tasks: set[asyncio.Task] = set()

    async def connect(self, name: str, **options) -> None:
        async def on_error(exc):
            if isinstance(exc, nats.errors.SlowConsumerError):
                log.error("slow consumer: message DROPPED on %s", exc.subject)
            else:
                log.error("nats error: %r", exc)

        async def on_disconnected():
            if not self.stop.is_set():
                log.warning("nats disconnected")

        async def on_reconnected():
            log.warning("nats reconnected")

        async def on_closed():
            if not self.stop.is_set():  # unexpected and permanent
                self.lost = True
                self.stop.set()

        self.nc = await asyncio.wait_for(
            nats.connect(URL.split(","), name=name, max_reconnect_attempts=-1, error_cb=on_error,
                         disconnected_cb=on_disconnected, reconnected_cb=on_reconnected,
                         closed_cb=on_closed, **options),  # credentials, tls, inbox_prefix
            timeout=15,
        )

    async def serve(self, subject, queue, handler, *, concurrency=16, timeout=10.0) -> None:
        """handler: async (Msg) -> bytes."""
        slots = asyncio.Semaphore(concurrency)

        async def run(msg):
            try:
                headers = None
                try:
                    body = await asyncio.wait_for(handler(msg), timeout)
                except BadRequest as exc:
                    body, headers = b"", {"Error-Code": "400", "Error": str(exc)}
                except Exception:
                    log.exception("handler failed on %s", msg.subject)
                    body, headers = b"", {"Error-Code": "500", "Error": "internal error"}
                if msg.reply:
                    await self.nc.publish(msg.reply, body, headers=headers)
            except nats.errors.Error as exc:
                log.error("reply failed: %r", exc)
            finally:
                slots.release()

        async def dispatch(msg):
            await slots.acquire()  # backpressure
            task = asyncio.create_task(run(msg))
            self._tasks.add(task)
            task.add_done_callback(self._tasks.discard)

        self._subs.append(await self.nc.subscribe(subject, queue=queue, cb=dispatch))
        await self.nc.flush()

    async def shutdown(self) -> None:
        self.stop.set()
        try:
            if self.nc.is_closed:
                return
            if self.nc.is_reconnecting:
                raise nats.errors.ConnectionReconnectingError
            # 1. stop new deliveries; already queued messages are still dispatched
            await asyncio.wait_for(asyncio.gather(*(s.drain() for s in self._subs)), 10)
            # 2. finish handlers while requests and publishes still work
            if self._tasks:
                await asyncio.wait(self._tasks, timeout=15)
            # 3. flush and close
            await self.nc.drain()
        except Exception as exc:
            log.error("drain failed: %r", exc)
        finally:
            for task in self._tasks:
                task.cancel()
            if not self.nc.is_closed:
                await self.nc.close()


async def main() -> None:
    rt = Runtime()
    loop = asyncio.get_running_loop()
    for sig in (signal.SIGINT, signal.SIGTERM):  # Unix only
        loop.add_signal_handler(sig, rt.stop.set)
    await rt.connect("guide-rt")

    async def shout(msg) -> bytes:
        if not msg.data:
            raise BadRequest("empty input")
        await asyncio.sleep(0.2)
        return (await rt.nc.request("guide.rt.upper", msg.data, timeout=2)).data

    await rt.serve("guide.rt.shout", "shouters", shout, concurrency=2)

    # --- demo driver; a real service only does: await rt.stop.wait() ---
    peer = await nats.connect(URL)

    async def upper(msg):
        await msg.respond(msg.data.upper())

    await peer.subscribe("guide.rt.upper", cb=upper)
    await peer.flush()
    bad = await peer.request("guide.rt.shout", b"", timeout=2)
    assert bad.headers["Error-Code"] == "400"
    calls = [asyncio.create_task(peer.request("guide.rt.shout", b"hi", timeout=5)) for _ in range(5)]
    await asyncio.sleep(0.1)
    os.kill(os.getpid(), signal.SIGTERM)  # shut down with work running and queued
    # --- end demo driver ---

    await rt.stop.wait()
    await rt.shutdown()  # the lines below are demo checks, except the exit code
    replies = await asyncio.gather(*calls)
    assert [r.data for r in replies] == [b"HI"] * 5
    print("all in-flight requests answered")
    await peer.drain()
    if rt.lost:
        raise SystemExit("nats connection closed unexpectedly")  # exit code 1


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(main())
```

## Anti-patterns

| MUST NOT | Instead |
|---|---|
| Connect per message or request | one shared connection |
| Core publish for orders, payments, jobs (silent loss) | JetStream |
| Assume a returned `publish` means delivered or permitted (violations only reach `error_cb`) | flush, request-reply or PubAck |
| Treat a timeout as "not executed" | idempotency key |
| Gather without a deadline | bounded gather |
| Spawn unbounded tasks per message | semaphore |
| `nc.close()` for normal shutdown (drops queued messages) | ordered drain |
| Subscribe to `>` in application code (floods the client, masks no-responders) | narrow subjects |

## Sources

- https://docs.nats.io/concepts/subjects.md
- https://docs.nats.io/concepts/queue-groups.md
- https://docs.nats.io/concepts/request-reply.md
- https://docs.nats.io/learn/core-nats/headers.md
- https://docs.nats.io/learn/core-nats/scatter-gather
- https://docs.nats.io/learn/resilient-clients/slow-consumers
- https://docs.nats.io/learn/resilient-clients/drain-and-shutdown
- https://synadia.com/blog/designing-nats-subject-hierarchies
- https://github.com/nats-io/nats.py (`aio/client.py`, `aio/subscription.py`, `aio/msg.py`, read in the installed 2.17.0 package)
