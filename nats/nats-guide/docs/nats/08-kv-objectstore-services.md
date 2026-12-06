# KV, Object Store and Services (Python)

Checked 2026-12-05 with nats-server 2.15.3 and nats-py 2.17.0; examples need Python 3.11+. "Observed" means seen in a local single-server experiment. KV and Object Store need JetStream; Services run on core NATS. Programs read `NATS_URL`, delete and recreate their own `guide_*` / `GUIDE_*` resources. Do not copy that: in production a deploy step provisions buckets.

Siblings: [INDEX](INDEX.md), [server and security](01-server-and-security.md), [core NATS](02-core-nats.md), [Python client](03-python-client.md), [JetStream concepts](04-jetstream-concepts.md), [consumers](06-jetstream-consumers.md), [patterns](07-jetstream-patterns.md), [testing and operations](10-testing-and-operations.md).

| Need | Use | Not for |
|---|---|---|
| Config, flags, latest state, locks, small values | KV | large blobs, queries, multi-key transactions |
| Files and payloads above `max_payload` | Object Store | in-place or ranged updates |
| Discoverable request-reply endpoints with stats | Services (`nats.micro`) | durable work (at-most-once; use JetStream) |

## KV rules

A bucket is the stream `KV_<bucket>`; a key is a subject under `$KV.<bucket>.`.

- Keys: `A-Za-z0-9 - / _ = .`, no leading or trailing dot (else `InvalidKeyError`).
- nats-py defaults: `history=1` (max 64), file storage, `replicas=1`, `allow_direct=False`. Set `replicas=3` in production clusters, and `max_bytes`.
- `create_key_value` is a no-op for an identical config and raises `BadRequestError` (`err_code=10058`) for a different one. Use `js.key_value(name)` in applications (`BucketNotFoundError` if absent).
- With `direct=True` (other clients may create buckets that way) reads can hit a lagging replica: **no read-after-write**. CAS writes stay safe.
- MUST use `create`/`update(last=...)` for read-modify-write. MUST NOT `get` then `put`.
- MUST pass `last=` to `update`. Omitted means 0: it only succeeds if the key was never written.
- `max_value_size` also counts headers. Observed with 100: `update` of 90 bytes failed, and with 10 even `delete` failed. Leave at least 100 bytes of headroom.
- A stored empty value reads back from `get` as `value=None`. SHOULD NOT store empty values.
- `keys(filters=[...])` is a **substring** match, not a wildcard (`cfg.api` also returns `x.cfg.apix`; `cfg.>` returns nothing). Filter yourself, or `watch("cfg.>")`.

| Call | Failure |
|---|---|
| `get` missing or deleted | `KeyNotFoundError` |
| `create` on a live key; `update` with stale `last` | `KeyWrongLastSequenceError` |
| `delete(key, last=stale)` | `BadRequestError` (`err_code=10071`), **not** `KeyWrongLastSequenceError` |
| `keys()` / `history()` with nothing | `NoKeysError` |
| bucket full (`max_bytes`) | `APIError` subclass, `err_code=10077` |

`delete` writes a marker (history kept); `purge` removes history. `create` works again after either. Revisions are bucket-wide: increasing, not consecutive per key.

## KV watch

- `watch(pattern)` / `watchall()` yields the latest value of each matching key, then **`None`** ("initial state complete"), then live changes. MUST handle `None` and keep iterating.
- `entry.operation` is `None` for a put, `"DEL"` or `"PURGE"` for removals. Initial values include delete markers unless `ignore_deletes=True`.
- Consume promptly and keep per-entry work small (watcher queue holds 256).
- `await watcher.stop()` ends the `async for`. `watcher.updates(timeout=)` raises `nats.errors.TimeoutError` when idle.
- After a server restart the watch recovers by itself, but observed only about 16 s later (missed updates then arrive). A cache MAY be stale meanwhile: `get` when freshness matters.
- Supervise the watch task: if it dies, the cache silently freezes.

```python
# file: kv_state.py
import asyncio
import json
import os
import random

import nats
from nats.js.errors import KeyNotFoundError, KeyWrongLastSequenceError, NotFoundError

URL = os.environ.get("NATS_URL", "nats://localhost:4222")
BUCKET = "guide_kv_state"


async def modify(kv, key: str, fn, attempts: int = 50) -> None:
    """Compare-and-set loop. fn: current dict or None -> new dict, without side effects."""
    for attempt in range(attempts):
        try:
            entry = await kv.get(key)
        except KeyNotFoundError:
            entry = None
        data = json.dumps(fn(json.loads(entry.value) if entry else None)).encode()
        try:
            if entry is None:
                await kv.create(key, data)
            else:
                await kv.update(key, data, last=entry.revision)
            return
        except KeyWrongLastSequenceError:
            await asyncio.sleep(random.uniform(0, 0.002 * (attempt + 1)))
    raise RuntimeError(f"too much contention on {key}")


async def follow(watcher, cache: dict, ready: asyncio.Event) -> None:
    async for entry in watcher:
        if entry is None:
            ready.set()
        elif entry.operation in ("DEL", "PURGE"):
            cache.pop(entry.key, None)
        else:
            cache[entry.key] = entry.value or b""


async def main() -> None:
    nc = await nats.connect(URL)
    js = nc.jetstream()
    try:
        await js.delete_key_value(BUCKET)
    except NotFoundError:
        pass
    kv = await js.create_key_value(bucket=BUCKET, history=5, max_bytes=1_000_000)
    await kv.put("app.old", b"1")

    cache, ready = {}, asyncio.Event()
    watcher = await kv.watch("app.>")
    task = asyncio.create_task(follow(watcher, cache, ready))
    await asyncio.wait_for(ready.wait(), 5)  # do not serve before this
    assert cache == {"app.old": b"1"}

    def increment(current):
        return {"n": (current or {"n": 0})["n"] + 1}

    await asyncio.gather(*(modify(kv, "app.jobs", increment) for _ in range(20)))
    await kv.delete("app.old")
    async with asyncio.timeout(5):  # Python 3.11+
        while cache != {"app.jobs": b'{"n": 20}'}:
            await asyncio.sleep(0.01)
    print(cache, [e.revision for e in await kv.history("app.jobs")])

    await watcher.stop()
    await asyncio.wait_for(task, 5)
    await js.delete_key_value(BUCKET)
    await nc.drain()


asyncio.run(main())
```

## KV TTL and leases

| Mechanism (seconds) | Behaviour | Traps |
|---|---|---|
| Bucket `ttl=` | each revision expires this long after it was written; every write renews | observed: **no watch event** on expiry |
| Per key `create(..., msg_ttl=)` (server 2.11+) | that revision expires | whole seconds only; `put`/`update` take no TTL, and the next write makes the key permanent |
| Bucket `limit_marker_ttl=` | watchers receive `PURGE` on expiry | below |

With `limit_marker_ttl`, observed in nats-py 2.17.0 while the marker lives: `get` returns an entry with `value=None` instead of raising, and `create` raises `KeyWrongLastSequenceError`. With `history > 1`, a per-key TTL shorter than the marker TTL is silently raised to it.

- Leases: MUST use bucket `ttl=` (not `msg_ttl`) and no `limit_marker_ttl`.
- Renew at about `ttl/3`. On **any** renew error, including a timeout, stop the protected work.
- A lease is not a hard lock (a paused holder can overrun). Pass the revision to the protected resource as a fencing token and have it reject older ones.

```python
# file: kv_lease.py
import asyncio
import os

import nats
from nats.js.errors import KeyWrongLastSequenceError, NotFoundError

URL = os.environ.get("NATS_URL", "nats://localhost:4222")
BUCKET = "guide_kv_lease"
TTL = 2.0


async def main() -> None:
    nc = await nats.connect(URL)
    js = nc.jetstream()
    try:
        await js.delete_key_value(BUCKET)
    except NotFoundError:
        pass
    kv = await js.create_key_value(bucket=BUCKET, ttl=TTL)

    rev = await kv.create("leader", b"worker-a")  # acquire
    try:
        await kv.create("leader", b"worker-b")
        raise AssertionError("two leaders")
    except KeyWrongLastSequenceError:
        pass

    for _ in range(4):  # renew past the original TTL
        await asyncio.sleep(TTL / 3)
        rev = await kv.update("leader", b"worker-a", last=rev)

    await asyncio.sleep(TTL + 1)  # holder stalls; lease expires
    new_rev = await kv.create("leader", b"worker-b")
    assert new_rev > rev
    try:
        await kv.update("leader", b"worker-a", last=rev)
    except KeyWrongLastSequenceError:
        print("old holder fenced off")

    await kv.delete("leader", last=new_rev)  # release
    await js.delete_key_value(BUCKET)
    await nc.drain()


asyncio.run(main())
```

## Object Store (claim check)

An object is chunked (128 KiB default) into the stream `OBJ_<bucket>` with a SHA-256 digest, verified on `get` (`DigestMismatchError`).

- Send the **reference** in a message, not the bytes: store the object first, then publish its name (JetStream if the job must not be lost).
- MUST set `ttl` and `max_bytes` on the bucket; TTL is the backstop for orphans.
- MUST use immutable, unique object names. Overwriting purges the old chunks under any reader.
- **Trap:** MUST wrap `get` in `asyncio.wait_for`. Observed: if the chunks are gone (purged) while metadata remains, `get` never returns. The cancelled call does not unsubscribe internally (code reading), so do not retry in a tight loop.
- For large objects, MUST pass a file to `put` and `writeinto=` to `get` (`result.data` is then empty). Without it the object is built in memory (64 MiB locally: 3.0 s vs 1.5 s to file).
- Missing or deleted: `ObjectNotFoundError`. `list()` on an empty bucket raises `nats.js.errors.NotFoundError`; pass `ignore_deletes=True` to hide deleted entries.
- Object names are arbitrary strings: MUST NOT use them as local file paths.
- With one consumer per object, delete after the ack. With several consumers, rely on TTL.

```python
# file: claim_check.py
import asyncio
import hashlib
import json
import os
import tempfile
import uuid

import nats
from nats.js.errors import DigestMismatchError, NotFoundError, ObjectNotFoundError

URL = os.environ.get("NATS_URL", "nats://localhost:4222")
BUCKET, STREAM, SUBJECT = "guide_claims", "GUIDE_CLAIMS", "guide.claims.report"


async def produce(js, store, data: bytes) -> None:
    name = uuid.uuid4().hex
    await store.put(name, data)  # 1. object first
    ref = json.dumps({"object": name, "sha256": hashlib.sha256(data).hexdigest()}).encode()
    await js.publish(SUBJECT, ref, headers={"Nats-Msg-Id": name})  # 2. then reference


async def consume_one(store, psub, workdir: str) -> bool:
    [msg] = await psub.fetch(1, timeout=5)
    ref = json.loads(msg.data)
    path = os.path.join(workdir, "job.bin")  # our own name, not the object's
    try:
        with open(path, "wb") as f:
            await asyncio.wait_for(store.get(ref["object"], writeinto=f), 20)  # below ack_wait (30 s)
    except ObjectNotFoundError:
        await msg.term()  # expired: redelivery cannot help
        return False
    except (asyncio.TimeoutError, DigestMismatchError):
        await msg.nak(delay=5)
        return False
    with open(path, "rb") as f:
        assert hashlib.file_digest(f, "sha256").hexdigest() == ref["sha256"]  # real work goes here
    await msg.ack_sync()
    await store.delete(ref["object"])
    return True


async def main() -> None:
    nc = await nats.connect(URL)
    js = nc.jetstream()
    for remove, name in ((js.delete_stream, STREAM), (js.delete_object_store, BUCKET)):
        try:
            await remove(name)
        except NotFoundError:
            pass
    await js.add_stream(name=STREAM, subjects=["guide.claims.*"])
    store = await js.create_object_store(BUCKET, ttl=3600, max_bytes=64 * 1024 * 1024)
    psub = await js.pull_subscribe(SUBJECT, durable="reports", stream=STREAM)

    await produce(js, store, os.urandom(4 * 1024 * 1024))  # 4x the default max_payload
    with tempfile.TemporaryDirectory() as workdir:
        assert await consume_one(store, psub, workdir)
    print("claim check ok")

    await psub.unsubscribe()  # before nc.drain(), see 06
    await js.delete_stream(STREAM)
    await js.delete_object_store(BUCKET)
    await nc.drain()


asyncio.run(main())
```

## Services (`nats.micro`)

- `add_service(nc, name=, version=)` returns a **started** service. Name: `A-Za-z0-9_-`; version: SemVer. Endpoint names have no dots; use `add_group(name=...)` (not awaited) for subject prefixes.
- Instances share queue group `q` per endpoint (nats-py cannot opt out). Discovery: `$SRV.{PING|INFO|STATS}[.<name>[.<id>]]`. A plain `request` returns one instance; [gather](02-core-nats.md) to see all. Stats are in memory, per instance.
- Each endpoint handles **one request at a time** per instance. Run more instances for concurrency; keep handlers short.
- Errors travel in `Nats-Service-Error` and `Nats-Service-Error-Code` (use numeric codes). `nc.request` does **not** raise: the caller MUST check.
- **Trap:** an uncaught exception sends `repr(exc)` to the caller (code 500) and exposes it in `$SRV.STATS`. MUST wrap every handler.
- Shutdown: MUST call `nc.drain()`, **not** `svc.stop()` first: stop drops queued and in-flight requests. So does leaving `async with add_service(...)`.
- During `nc.drain()` a handler can still `publish`, `respond` and `msg.ack()`, but every call that waits for a reply (`nc.request`, `js.publish`, `ack_sync`, and so KV and Object Store) times out, because drain also unsubscribes the reply inbox. The server may already have acted (observed: the JetStream message was stored and the ack applied). A micro endpoint cannot be drained without `stop()`, so if handlers make such calls, MUST use a **second connection** for them and drain it **after** the serving one.
- Production connection options and signals: see [02](02-core-nats.md). Permissions (`$SRV.>`, `allow_responses`): see [01](01-server-and-security.md).

```python
# file: svc_pricing.py
import asyncio
import json
import logging
import os

import nats
import nats.micro
from nats.micro.request import ServiceError

URL = os.environ.get("NATS_URL", "nats://localhost:4222")
log = logging.getLogger("pricing")


def safe(handler, timeout: float = 10.0):
    async def wrapped(req):
        try:
            await asyncio.wait_for(handler(req), timeout)
        except ServiceError:
            raise  # deliberate: sent as code + description
        except Exception:
            log.exception("handler failed on %s", req.subject)
            raise ServiceError("500", "internal error") from None

    return wrapped


async def call(nc, subject: str, data: bytes, timeout: float = 2.0) -> bytes:
    msg = await nc.request(subject, data, timeout=timeout)
    headers = msg.headers or {}
    if "Nats-Service-Error-Code" in headers:
        raise ServiceError(headers["Nats-Service-Error-Code"], headers.get("Nats-Service-Error", ""))
    return msg.data


async def shutdown(inbound, outbound) -> None:
    for nc in (inbound, outbound):  # order matters
        try:
            await nc.drain()
        except nats.errors.Error:
            await nc.close()


async def main() -> None:
    inbound = await nats.connect(URL, name="pricing")
    outbound = await nats.connect(URL, name="pricing-out")
    client = await nats.connect(URL, name="client")

    async def rate(msg):  # stands in for a downstream dependency
        await msg.respond(b"2")

    await client.subscribe("guide.rates", cb=rate)
    await client.flush()

    async def quote(req):
        try:
            qty = int(req.data)
        except ValueError:
            raise ServiceError("400", "quantity must be an integer") from None
        await asyncio.sleep(0.1)
        reply = await outbound.request("guide.rates", timeout=1)
        await req.respond(str(qty * int(reply.data)).encode())

    service = await nats.micro.add_service(inbound, name="guide-pricing", version="1.0.0")
    await service.add_group(name="guide.price").add_endpoint(name="quote", handler=safe(quote))
    await inbound.flush()

    assert await call(client, "guide.price.quote", b"21") == b"42"
    try:
        await call(client, "guide.price.quote", b"x")
    except ServiceError as exc:
        print("error", exc.code, exc.description)
    info = json.loads((await client.request(f"$SRV.INFO.guide-pricing.{service.id}", timeout=1)).data)
    print("endpoints", [e["subject"] for e in info["endpoints"]])

    pending = [asyncio.create_task(call(client, "guide.price.quote", b"1")) for _ in range(3)]
    await asyncio.sleep(0.05)
    await shutdown(inbound, outbound)  # with requests running and queued
    assert await asyncio.gather(*pending) == [b"2"] * 3
    print("drained without loss")
    await client.drain()


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    asyncio.run(main())
```

## Sources

- https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-8.md (KV)
- https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-20.md (Object Store)
- https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-32.md (Services)
- https://docs.nats.io/learn/key-value/history-and-revisions
- https://docs.nats.io/learn/key-value/ttl-and-limits
- https://docs.nats.io/learn/services
- https://github.com/nats-io/nats.py (`js/kv.py`, `js/object_store.py`, `micro/service.py`; behaviour read from the installed 2.17.0 package)
