# Python client: libraries, project setup, errors, asyncio, schemas, traps

Checked 2026-12-05: nats-server 2.15.3, nats-py 2.17.0, Python 3.13.18, pydantic 2.14.4. Single node: no cluster behaviour was tested. Siblings: [INDEX](INDEX.md), [server and security](01-server-and-security.md), [core NATS](02-core-nats.md), [JetStream concepts](04-jetstream-concepts.md), [publishing](05-jetstream-streams-and-publishing.md), [consumers](06-jetstream-consumers.md), [patterns](07-jetstream-patterns.md), [KV and services](08-kv-objectstore-services.md), [testing and operations](10-testing-and-operations.md).

## Library choice

**Default: `nats-py` (`import nats`).** MUST use it unless a row below applies.

| Library | Version | Python | Status on PyPI | Pick when | Cost |
|---|---|---|---|---|---|
| `nats-py` | 2.17.0 | >=3.7 | no status classifier | default: core, push/pull/ordered consumers, KV, Object Store, `nats.micro` | traps below |
| `faststream[nats]` | 0.7.9 | >=3.10 | Production/Stable | the team wants a decorator framework | wraps nats-py; see FastStream rules |
| `nats-core` + `nats-jetstream` (rewrite, same repo) | 0.3.0 / 0.3.0 | >=3.13 / >=3.11 | Beta | experiments only | different API; unit bug below; smoke-tested only |
| orbit.py: `nats-extra`, `nats-jetstream-extra`, `nats-counters` | 0.1.0 | >=3.13 | Alpha | you need their helpers and already run the rewrite | built on the rewrite, not nats-py; API behaviour unverified |

### FastStream rules (0.7.9)

- MUST set `ack_policy` on every JetStream subscriber. The default `REJECT_ON_ERROR` calls `term()`: one transient exception discards the message.
- `NACK_ON_ERROR` sends a plain `nak()`: immediate redelivery, so set `max_deliver`.
- MUST pin `nats-py==2.16.0` with it. With 2.17.0 a pull subscriber stopped consuming after a server restart (5/5 runs; 2.16.0 recovered 5/5). FastStream's range (`>=2.14.0,<=3.0.0`) otherwise selects 2.17.0. Trade-off: 2.16.0 lacks 2.17.0's TLS-enforcement fixes and priority groups.

### Rewrite (nats-core / nats-jetstream 0.3.0), if you must

- `from nats.client import connect`; `from nats.jetstream import new`; `js = new(nc)`; `ConsumerConfig` is in `nats.jetstream.consumer`. One server URL only.
- Durations are `timedelta` (int `ack_wait` raises `AttributeError`) **except `backoff`, sent as raw nanoseconds**: `[1, 5]` caused 10 deliveries in about 1 s. Pass `[1_000_000_000, 5_000_000_000]`.
- Empty `fetch()` returns an empty batch; empty `next()` raises builtin `TimeoutError`.
- `nats-extra` 0.1.0 needs `nats-core<0.3`: installing it with the other orbit packages downgrades `nats-core`.

## Versions and project layout

```toml
[project]
requires-python = ">=3.11"   # tested on 3.13 only: deploy 3.13
dependencies = ["nats-py[nkeys]==2.17.0", "pydantic==2.14.4"]  # add the aiohttp extra for WebSocket
[dependency-groups]
dev = ["pytest==9.2.0", "pytest-asyncio==1.5.0"]
```

- Server 2.15.3. Python 3.11 is the floor for this code (`Task.cancelling()`, `TaskGroup`, `asyncio.timeout`).
- MUST keep the #1113 guard (in `next_batch` below) on 2.17.0; the fix (PR 1116) was unmerged when checked. `FetchDisconnectedError` does not exist in 2.16.0.

```text
orders-service/
  pyproject.toml
  src/orders/
    __main__.py     # wiring only: settings -> connect -> TaskGroup -> drain
    settings.py     # environment -> connect options
    schemas.py      # wire models; no nats import
    handlers.py     # business logic on models; no nats import
    consumers.py    # fetch loops, ack decisions
    publishers.py   # the only place for subjects, headers, Nats-Msg-Id
  deploy/provision.py   # streams, consumers, buckets; admin credentials
  tests/                # real nats-server, see 10
```

- MUST keep NATS types out of business logic, so it is testable without a server and handlers cannot forget an ack.
- MUST NOT create or update streams or consumers from the service: `add_consumer` silently applies changes and service users should lack the permission. Bind with `pull_subscribe_bind`.

## Configuration and connection factory

| Variable | Meaning |
|---|---|
| `NATS_URL` | seed URLs, comma-separated; default `nats://localhost:4222` |
| `NATS_NAME` | connection name shown in monitoring |
| `NATS_USER`, `NATS_PASSWORD` / `NATS_NKEY_SEED_FILE` / `NATS_CREDS` | one auth method |
| `NATS_CA`, `NATS_CERT`, `NATS_KEY` | TLS CA; client pair for mTLS |
| `NATS_INBOX_PREFIX` | MUST match the user's `_INBOX_...` subscribe permission |

The factory is deliberately thin. For the full callback set, request-serving concurrency and ordered shutdown use `Runtime` in [02 `nats_service.py`](02-core-nats.md#production-connection-and-shutdown): pass its `connect()` the `settings.options` entries other than `servers` and `name` (it reads the comma-separated `NATS_URL` itself).

```python
# file: settings.py
"""NATS settings from the environment (fail fast) and the connection factory."""
import asyncio
import os
import ssl
from collections.abc import Mapping
from dataclasses import dataclass
from typing import Any

import nats
from nats.aio.client import Client


@dataclass(frozen=True)
class NatsSettings:
    options: dict[str, Any]  # keyword arguments for nats.connect()

    @classmethod
    def from_env(cls, env: Mapping[str, str] = os.environ) -> "NatsSettings":
        urls = env.get("NATS_URL", "nats://localhost:4222")  # comma-separated seeds
        opts: dict[str, Any] = {
            "servers": [u.strip() for u in urls.split(",") if u.strip()],
            "name": env.get("NATS_NAME", "orders-service"),
            "inbox_prefix": env.get("NATS_INBOX_PREFIX", "_INBOX"),
        }
        if not opts["servers"]:
            raise ValueError("NATS_URL is empty")
        user, password = env.get("NATS_USER"), env.get("NATS_PASSWORD")
        if bool(user) != bool(password):
            raise ValueError("set both NATS_USER and NATS_PASSWORD, or neither")
        if user:
            opts.update(user=user, password=password)
        if seed := env.get("NATS_NKEY_SEED_FILE"):
            opts["nkeys_seed"] = seed  # needs nats-py[nkeys]
        if creds := env.get("NATS_CREDS"):
            opts["user_credentials"] = creds  # JWT mode: untested
        ca, cert, key = (env.get(n) for n in ("NATS_CA", "NATS_CERT", "NATS_KEY"))
        if bool(cert) != bool(key):
            raise ValueError("set both NATS_CERT and NATS_KEY, or neither")
        if ca or cert:
            context = ssl.create_default_context(cafile=ca)
            if cert:
                context.load_cert_chain(cert, key)
            opts["tls"] = context
        return cls(opts)  # never log this object: it holds the password


async def connect(settings: NatsSettings, **callbacks: Any) -> Client:
    """The only place that calls nats.connect()."""
    attempt = nats.connect(**settings.options, **callbacks, connect_timeout=2,
                           max_reconnect_attempts=-1)  # default 60, then closed for good
    return await asyncio.wait_for(attempt, 15)  # connect() alone can block forever
```

## Serialization and schemas

- MUST validate every inbound message with a model before business logic. NATS carries bytes; nothing else checks them.
- MUST send JSON from `model_dump_json()` and parse with `model_validate_json()`. MUST NOT use `pickle` (executes code from whoever can publish).
- MUST carry the schema version in a header (as here) or a subject token (`orders.v2.created`, when consumers must filter by version). One scheme per project.
- Same version: only add optional fields with defaults. Rename, removal, type or meaning change: new version.
- MUST deploy consumers before producers. Keep old decoders while old messages can still be delivered or replayed (stream retention).
- Invalid or unknown version is permanent: dead-letter then `term()`, never `nak`. MUST NOT log raw payloads.

```python
# file: schemas.py
"""Wire contracts for order events. No NATS imports: unit-testable on its own."""
from decimal import Decimal

from pydantic import BaseModel, ConfigDict, Field, ValidationError

VERSION_HEADER = "Schema-Version"  # never invent headers starting with "Nats-"


class InvalidMessage(Exception):
    """Permanent: redelivery cannot fix it."""


class _Wire(BaseModel):
    # ignore unknown fields so that producers may add optional ones
    model_config = ConfigDict(extra="ignore", frozen=True)
    order_id: str = Field(pattern=r"^[A-Za-z0-9_-]{1,64}$")


class OrderCreatedV1(_Wire):
    amount: Decimal = Field(gt=0, decimal_places=2)  # EUR implied


class OrderCreated(_Wire):  # version 2 (current): money fields changed
    amount_minor: int = Field(gt=0, strict=True)
    currency: str = Field(pattern=r"^[A-Z]{3}$")


def encode(order: OrderCreated) -> tuple[bytes, dict[str, str]]:
    # a new headers dict on every call: publish() may mutate it
    return order.model_dump_json().encode(), {VERSION_HEADER: "2"}


def decode(data: bytes, headers: dict[str, str] | None) -> OrderCreated:
    """Return the current model whatever supported version arrived."""
    version = (headers or {}).get(VERSION_HEADER)
    try:
        if version == "2":
            return OrderCreated.model_validate_json(data)
        if version == "1":
            old = OrderCreatedV1.model_validate_json(data)
            return OrderCreated(order_id=old.order_id, currency="EUR",
                                amount_minor=int(old.amount * 100))
    except ValidationError as e:
        errors = e.errors(include_url=False, include_input=False)  # no payload in logs
        raise InvalidMessage(f"schema v{version}: {errors}") from e
    raise InvalidMessage(f"unsupported schema version {version!r}")
```

## Exceptions (nats-py 2.17.0)

```text
nats.errors.Error
  TimeoutError (also builtin TimeoutError/OSError on 3.11+): FlushTimeoutError, DrainTimeoutError,
      js FetchTimeoutError, js FetchDisconnectedError
  NoRespondersError, ConnectionClosedError, NoServersError, MaxPayloadError, SlowConsumerError, ...
  nats.js.errors.Error: NoStreamResponseError (not an APIError, not a timeout), ...
    APIError(code, err_code): ServiceUnavailableError 503, ServerError 500, NotFoundError 404,
        BadRequestError 400; KeyNotFoundError (a NotFoundError), KeyWrongLastSequenceError
        (a BadRequestError), NoKeysError
```

| Operation | Catch | Do |
|---|---|---|
| `connect` via factory | builtin `TimeoutError`; `NoServersError` (finite attempts) | exit non-zero. Bad credentials look the same: the reason is only in `error_cb` |
| `nc.publish` | `MaxPayloadError`, `BadSubjectError`, `BadHeaderError` | bug or bad input: do not retry |
| | `OutboundBufferLimitError` / `ConnectionClosedError` | back off / fatal |
| `nc.request` | `NoRespondersError`, `nats.errors.TimeoutError` | retry only if idempotent; also check service error headers |
| `js.publish` | `nats.errors.TimeoutError` | **outcome unknown**: retry with the same `Nats-Msg-Id` |
| | `NoStreamResponseError`, `ServiceUnavailableError` | bounded retry; then no stream, no quorum, or full (10077) |
| | `BadRequestError` | no blind retry: 10071 conflict (re-read), 10054 too big |
| `js.publish_async` | wait with a timeout, never bare `publish_async_completed()` | an unresolved future is a failure: `cancel()` it, resend with the same id ([05](05-jetstream-streams-and-publishing.md#8-concurrent-publishing)) |
| `fetch` | order as in `next_batch` below | `ServiceUnavailableError` is immediate when the consumer is gone: sleep |
| ack, nak, term | `nats.errors.Error` | log; redelivery follows. `MsgAlreadyAckdError` is a bug |
| stream/consumer admin | `NotFoundError`, `BadRequestError`, `ServerError` | 10058: stream exists with a different config; `ServerError` 10052 / 10012: setting cannot be changed |
| KV | `KeyNotFoundError`, `KeyWrongLastSequenceError`, `NoKeysError` | see [08](08-kv-objectstore-services.md) |

- MUST catch subclasses first (`FetchDisconnectedError` before `TimeoutError`, KV errors before `NotFoundError`/`BadRequestError`).
- MUST catch `nats.errors.TimeoutError`, not bare `TimeoutError` or `OSError`, when `asyncio.timeout` is also in play: the broad forms swallow your own deadline.
- MUST branch on class or `err_code`, never on message text.
- MUST NOT write `except Exception: pass` around NATS calls. Permission violations never raise from `publish`/`subscribe`: log in `error_cb`.

## asyncio rules

- MUST NOT block the loop (`time.sleep`, `requests`, sync DB drivers or boto3, heavy CPU). It stalls every subscription, pings and `in_progress()` heartbeats. Use `await asyncio.to_thread(...)`; use a process pool for CPU work.
- Cancelling or timing out `to_thread` does not stop the thread: give blocking clients their own timeouts.
- MUST keep a reference to every task; the loop holds only weak ones. Use `tasks.add(t); t.add_done_callback(tasks.discard)`, and log exceptions inside the task (`error_cb` does not see them).
- MUST NOT swallow `CancelledError`. Re-raise after cleanup. The one exception is the #1113 guard, which re-raises when `cancelling()` is non-zero.
- MUST run long-lived loops under a `TaskGroup` (or watch them), so a dead consumer takes the process down instead of leaving it idle.
- MUST bound concurrency (semaphore) and every handler (`asyncio.timeout`). Jobs near `ack_wait` need an `in_progress()` heartbeat ([06](06-jetstream-consumers.md)).
- One callback runs at a time per subscription. Concurrency means spawning tasks, and `nc.drain()` does not wait for them.
- MUST run one `asyncio.run()` per process lifetime. A connection cannot be reused across loops (Lambda: [10](10-testing-and-operations.md#lambda)).

## Consume example

Needs the two files above. It shows the fetch exception order, the #1113 guard and the ack decision. Heartbeats, final-delivery dead-lettering and signal handling are in [07](07-jetstream-patterns.md) and [10](10-testing-and-operations.md#graceful-shutdown-python).

```python
# file: orders_app.py
"""Fetch, validate, settle. Demo: creates a stream, consumes 3 messages, exits 0."""
import asyncio
import logging

import nats
from nats.js import api
from nats.js.errors import FetchDisconnectedError

from schemas import VERSION_HEADER, InvalidMessage, OrderCreated, decode, encode
from settings import NatsSettings, connect

log = logging.getLogger("orders")
saved: dict[str, OrderCreated] = {}


def save(order: OrderCreated) -> None:  # blocking I/O stand-in; MUST be idempotent
    saved[order.order_id] = order


async def next_batch(sub) -> list:
    """One fetch, with the exception order that matters. [] means: loop again."""
    try:
        return await sub.fetch(1, timeout=1)
    except FetchDisconnectedError:  # subclass of TimeoutError: catch first
        await asyncio.sleep(0.5)
    except nats.errors.TimeoutError:  # idle
        pass
    except asyncio.CancelledError:  # nats.py bug #1113 in 2.17.0
        if asyncio.current_task().cancelling():
            raise  # a real cancellation
        await asyncio.sleep(0.5)
    except nats.errors.Error as e:  # e.g. consumer deleted
        log.error("fetch failed: %r", e)
        await asyncio.sleep(1)
    return []


async def process(msg) -> None:
    try:
        order = decode(msg.data, msg.headers)
    except InvalidMessage as e:
        log.warning("rejected: %s", e)
        await msg.term()  # in production publish to a dead-letter subject first (07)
        return
    try:
        await asyncio.to_thread(save, order)  # never block the event loop
    except Exception:
        log.exception("save failed")
        await msg.nak(delay=min(2**msg.metadata.num_delivered, 60))
    else:
        await msg.ack_sync(timeout=2)


async def main() -> None:
    async def on_error(e: Exception) -> None:
        log.error("nats error: %r", e)

    nc = await connect(NatsSettings.from_env(), error_cb=on_error)
    js = nc.jetstream()
    try:
        # demo only: in production a provisioning job owns streams and consumers
        await js.add_stream(name="PYDEMO", subjects=["pydemo.orders"])
        await js.add_consumer("PYDEMO", api.ConsumerConfig(
            durable_name="workers", ack_wait=30, max_deliver=5))  # seconds
        data, headers = encode(OrderCreated(order_id="o-2", amount_minor=500, currency="USD"))
        headers["Nats-Msg-Id"] = "order-created-o-2"  # from the business event
        await js.publish("pydemo.orders", data, headers=headers)
        for body, version in ((b'{"order_id":"o-1","amount":"9.99"}', "1"), (b"junk", "2")):
            await js.publish("pydemo.orders", body, headers={VERSION_HEADER: version})

        sub = await js.pull_subscribe_bind(consumer="workers", stream="PYDEMO")
        handled = 0
        async with asyncio.timeout(15):
            while handled < 3:  # a service loops until its stop event (see 02, 10)
                for msg in await next_batch(sub):
                    try:
                        await process(msg)
                    except nats.errors.Error as e:  # not settled: it will be redelivered
                        log.error("could not settle: %r", e)
                    handled += 1
        await sub.unsubscribe()  # otherwise nc.drain() blocks for drain_timeout
        assert saved["o-1"].amount_minor == 999 and saved["o-2"].currency == "USD"
        async with asyncio.timeout(5):  # term() returns before the server has applied it
            while (await js.consumer_info("PYDEMO", "workers")).num_ack_pending:
                await asyncio.sleep(0.05)
        await js.delete_stream("PYDEMO")
        print(f"saved={sorted(saved)} rejected=1")
    finally:
        await nc.drain()


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(main())
```

## Traps reproduced against a real server (unless marked "source")

Connection and core:

| Trap | Rule |
|---|---|
| Headers push a message over `max_payload`: client checks only the payload, server drops the socket, client ends CLOSED, no reconnect | check headers plus body ([02](02-core-nats.md#headers-and-payload-limits)) |
| `connect()` never returns with the server down and unlimited attempts (also with bad credentials) | `asyncio.wait_for` |
| Default 60 reconnect attempts, then closed for good | `max_reconnect_attempts=-1`, handle `closed_cb` |
| Other server `-ERR`s also close permanently (source) | closed unexpectedly: exit |
| Publishes while disconnected are buffered (2 MB) and sent later | not proof of delivery or of failure |
| Denied publish/subscribe does not raise; a denied request is a plain timeout | `error_cb`; test permissions |
| `request()` default timeout is 0.5 s | pass `timeout=` |
| `publish` accepts `a..b`; only `subscribe` rejects empty tokens | validate built subjects |
| Slow subscriber: client drops messages, reports `SlowConsumerError` | `error_cb`, queue groups |
| `closed_cb`/`disconnected_cb` fire on a normal drain | flag intentional shutdown |
| `drain()` raises `ConnectionReconnectingError` while reconnecting | fall back to `close()` |
| During `nc.drain()`, `publish`, `respond` and `msg.ack()` work, but calls that wait for a reply (`nc.request`, `js.publish`, `ack_sync`, KV, Object Store) time out, even if the server acted | drain subscriptions, finish handlers, then connection ([02](02-core-nats.md#production-connection-and-shutdown)) |
| Pull subscription still subscribed after an empty fetch: `nc.drain()` blocks for `drain_timeout`, reports `DrainTimeoutError` to `error_cb`, returns normally | `unsubscribe()` first |
| WebSocket without the `aiohttp` extra: error only in `error_cb`, keeps retrying | install the extra |
| Python 3.13 rejects a CA without `keyUsage` | issue CAs with it ([01](01-server-and-security.md)) |

JetStream:

| Trap | Rule |
|---|---|
| `fetch(1)` raised `CancelledError` on graceful server shutdown (5/5; nats.py #1113) | keep the guard |
| A publish that timed out during an outage was still stored after reconnect | stable `Nats-Msg-Id` |
| A duplicate is a success with `duplicate=True`, not an error | do not treat as failure |
| `publish` adds to your `headers` dict with `stream=`/`msg_ttl=` | new dict per call |
| Durations are **seconds**; nanoseconds give `BadRequestError invalid JSON` | never convert |
| `msg_ttl` is truncated with `int()`: 1.9 becomes 1, 0.5 is rejected | whole seconds |
| `publish_async`: a publish the server rejects leaves its future unresolved forever; `publish_async_completed()` hangs | wait with a timeout, `cancel()` unfinished futures and treat them as failed; check `exception()` on finished ones ([05](05-jetstream-streams-and-publishing.md#8-concurrent-publishing)) |
| `add_consumer` is create-or-update; omitted fields revert. `update_stream` replaces the config | send the full config |
| `pull_subscribe` on an existing durable silently ignores `config` and filter | provision, then bind |
| `pull_subscribe_bind` to a missing consumer succeeds; `fetch` fails | handle in the loop |
| `ack()`, `nak()`, `term()` return before the server applies them; consumer info can lag | `ack_sync()` when it matters; poll in tests |
| `fetch(n)` may return fewer than `n` | do not index blindly |
| `nak()` redelivers immediately. With `backoff`, `nak(delay=d)` waits `d + backoff[n-1] - backoff[0]` | no `backoff` if you nak with delays |
| `term()` on a work-queue stream deletes the message | publish to DLQ first |
| Callback `subscribe` auto-acks on return | prefer pull; or `manual_ack=True` |
| Ordered consumer: `consumer_info()` raised `NotFoundError` after a reset (once) | do not depend on it |
| Ordered consumer from `BY_START_TIME` stops after its first reset (source; fixed upstream after 2.17.0) | avoid that combination |

KV and services (details in [08](08-kv-objectstore-services.md)):

| Trap | Rule |
|---|---|
| `kv.update` without `last` fails on an existing key | `put` for blind writes |
| Empty value reads as `None` | do not store empty values |
| With `limit_marker_ttl`, an expired key returns `value=None` instead of `KeyNotFoundError`, and `create` fails | treat `None` as absent |
| `keys(filters=[...])` is a substring match; `keys()` on empty raises `NoKeysError` | filter yourself; catch it |
| `nats.micro`: `svc.stop()` before `nc.drain()` loses queued requests | drain the connection only |
| `nats.micro` sends `repr(exception)` to the caller | catch inside handlers |
| `nc.request` does not raise on a service error | check `Nats-Service-Error-Code` |

## Sources

- https://github.com/nats-io/nats.py
- https://github.com/nats-io/nats.py/blob/main/nats/CHANGELOG.md
- https://github.com/nats-io/nats.py/issues/1113
- https://github.com/nats-io/nats.py/pull/1116
- https://github.com/nats-io/nats.py/issues/1094
- https://pypi.org/project/nats-py/
- https://pypi.org/project/nats-core/
- https://pypi.org/project/nats-jetstream/
- https://pypi.org/project/faststream/
- https://github.com/ag2ai/faststream
- https://github.com/synadia-io/orbit.py
- https://docs.python.org/3/library/asyncio-task.html
- https://docs.pydantic.dev/latest/
