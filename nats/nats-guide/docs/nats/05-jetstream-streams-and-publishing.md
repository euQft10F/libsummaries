# JetStream streams and publishing (nats-py)

Checked 2026-12-05: nats-server 2.15.3 (single node), nats-py 2.17.0, Python 3.11+. Not tested on a cluster. Concepts: [04](04-jetstream-concepts.md). Reading side: [06](06-jetstream-consumers.md). Programs: [07](07-jetstream-patterns.md). Also: [INDEX](INDEX.md), [Python client](03-python-client.md).

## 1. What a stream is

A **stream** is a server-side, numbered log of the messages published to its subjects. Its configuration answers: which subjects, how long, how big, what happens when full, how safe. It exists so that data outlives the publisher and the readers. Create one per data set with one set of those answers.

## 2. StreamConfig fields

`from nats.js import api` -> `api.StreamConfig(...)`. **Durations are seconds** (int/float); nats-py converts to nanoseconds. MUST NOT pass nanoseconds (rejected as `invalid JSON`). Sizes are bytes.

| Field | Default | Meaning / rule |
|---|---|---|
| `name` | required | no `.`, wildcards or spaces; permanent |
| `subjects` | `[name]` | wildcards allowed; MUST NOT overlap another stream (10065) |
| `description`, `metadata` | none | `metadata`: str->str. Server adds `_nats.*` keys |
| `retention` | `limits` | `limits`, `interest`, `workqueue` ([04](04-jetstream-concepts.md)) |
| `max_msgs` | -1 (unlimited) | message count |
| `max_bytes` | -1 | total stored bytes, per-message overhead included |
| `max_age` | 0 (unlimited) | seconds; minimum 0.1 |
| `max_msgs_per_subject` | -1 | keep last N per subject (1 = latest value per subject) |
| `max_msg_size` | -1 | per message; over it: `BadRequestError` 10054 |
| `max_consumers` | -1 | exceeded: 10026 |
| `discard` | `old` | `old` or `new` (section 3) |
| `discard_new_per_subject` | False | needs `discard=new` and `max_msgs_per_subject` |
| `duplicate_window` | 120 | seconds. MUST be <= `max_age` (10052); unset with `max_age=60` becomes 60 |
| `storage` | `file` | `file` or `memory` |
| `num_replicas` | 1 | up to 5; >1 needs a cluster (10074) |
| `placement` | none | `api.Placement(cluster=, tags=)`; cluster only, not tested |
| `no_ack` | False | stream sends no PubAck, so `js.publish` times out. Leave False |
| `compression` | `none` | `none` or `s2` (file storage) |
| `first_seq` | 1 | starting sequence for a new stream |
| `sealed` | False | read-only forever; update only, irreversible; publish gives 10109 |
| `deny_delete`, `deny_purge` | False | forbid deleting messages / purging; cannot be turned off again |
| `allow_rollup_hdrs` | False | permit `Nats-Rollup` (section 10) |
| `allow_direct` | False via nats-py | faster `get_msg(..., direct=True)`; required for counters |
| `consumer_limits` | none | `api.StreamConsumerLimits(inactive_threshold=, max_ack_pending=)`: defaults and ceiling for consumers (10121) |
| `subject_transform` | none | `api.SubjectTransform(src="tr.*", dest="out.{{wildcard(1)}}")` rewrites the subject before storing |
| `republish` | none | `api.RePublish(src=, dest=)`: re-emit stored messages on core NATS with `Nats-Sequence` headers |
| `mirror` | none | `api.StreamSource(name=)`: read-only copy of one stream |
| `sources` | none | list of `StreamSource`: aggregate several streams |
| `mirror_direct` | None | direct gets served by mirrors; not tested |
| `allow_msg_ttl`, `subject_delete_marker_ttl` | off | per-message TTL (section 10) |
| `allow_atomic`, `allow_msg_counter`, `allow_msg_schedules` | off | section 10 |
| `allow_batched` | off | fast batch publish (2.14); **unverified** |
| `persist_mode` | unset | `api.PersistMode.ASYNC`: ack before flush, R1; weaker durability, effect not tested |
| `template_owner` | none | do not set |

Mirror, sources, republish and transform were tried on one server only.

## 3. Limits and discard

When a limit (`max_msgs`, `max_bytes`, `max_msgs_per_subject`) is hit:

```
discard=old (default)   [1][2][3] + 4  ->  [2][3][4]      publisher sees success; 1 is gone
discard=new             [1][2][3] + 4  ->  [1][2][3]      publisher gets ServiceUnavailableError 10077
```

- `max_age` expires messages under either policy.
- With `max_msgs_per_subject` and `discard=old` the newest per subject wins. A subject only errors when `discard_new_per_subject=True`.
- MUST set `max_age` and/or `max_bytes` on every production stream: unlimited streams can fill the disk and take the server down.
- MUST use `discard=new` for work queues and anything that must not be silently dropped, and handle 10077 in the publisher.

| Stream purpose | retention | limits | discard |
|---|---|---|---|
| Event log / audit | limits | max_age + max_bytes | old |
| Job queue | workqueue | max_bytes (plus max_msgs) sized to backlog | new |
| Transient fan-out | interest | max_age | old |
| Latest state per entity | limits | max_msgs_per_subject=1 | old |
| Dead letters | limits | long max_age | old |

## 4. Provisioning and updates

Behaviour you must code around (all tested):

| Call | Result |
|---|---|
| `add_stream`, identical config | succeeds (idempotent) |
| `add_stream`, different config | `BadRequestError` 10058 |
| `update_stream`, missing stream | `NotFoundError` 10059 |
| `update_stream` | **replaces** the whole config; omitted fields revert to defaults |

Can change: subjects, limits, `duplicate_window`, limits <-> interest retention, compression. Can be enabled but not disabled: `deny_delete`, `deny_purge`, `allow_msg_ttl`, `sealed`. Cannot change (`ServerError`): `storage`, retention to or from `workqueue`, `allow_msg_counter`. Enabling `allow_msg_schedules` by update also switched `allow_rollup_hdrs` on.

- MUST keep the full desired `StreamConfig` in code and send all of it on update.
- MUST NOT delete and recreate a stream to apply a change: that destroys data. Let the error fail the deployment.
- MUST NOT build an update from `stream_info().config` without care: nats-py ignores server fields it does not know, so they would be reset.

```python
# file: ensure_stream.py
import asyncio
import os

import nats
from nats.js import api
from nats.js.errors import BadRequestError, NotFoundError, ServerError


async def ensure_stream(js, cfg: api.StreamConfig) -> api.StreamInfo:
    """Create, or bring up to date. Pass the COMPLETE desired config."""
    try:
        return await js.add_stream(cfg)
    except BadRequestError as e:
        if e.err_code != 10058:                      # exists with a different config
            raise
        return await js.update_stream(cfg)


async def main():
    nc = await nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"))
    js = nc.jetstream()
    try:
        await js.delete_stream("PROV")               # demo reset only
    except NotFoundError:
        pass

    cfg = api.StreamConfig(
        name="PROV", subjects=["prov.>"],
        max_age=24 * 3600, max_bytes=50_000_000, max_msg_size=100_000,
        duplicate_window=300, storage=api.StorageType.FILE, num_replicas=1,
    )
    await ensure_stream(js, cfg)
    await ensure_stream(js, cfg)                     # same config: no-op
    info = await ensure_stream(js, cfg.evolve(max_msgs=1000))
    assert info.config.max_msgs == 1000 and info.config.max_age == 24 * 3600

    try:
        await ensure_stream(js, cfg.evolve(storage=api.StorageType.MEMORY))
    except ServerError as e:
        assert e.err_code == 10052
        print("immutable change refused:", e.description)
    else:
        raise AssertionError("storage change should fail")
    await nc.drain()
    print("OK")


asyncio.run(main())
```

Admin calls: `js.stream_info(name, subjects_filter=">")`, `js.streams_info()`, `js.find_stream_name_by_subject(s)`, `js.get_msg(stream, seq)`, `js.get_last_msg(stream, subject)`, `js.delete_msg(stream, seq)`, `js.purge_stream(name, subject=, seq=, keep=)`, `js.account_info()`.

## 5. Publish with ack

`await js.publish(subject, payload, timeout=None, stream=None, headers=None, msg_ttl=None)` is a request: the server stores the message, then replies with `PubAck(stream, seq, duplicate, domain, batch_id, batch_size, val)`. Default timeout 5 s. **No automatic retry.**

```
publisher                server
   | --- message ----------> |  store
   | <-- PubAck ------------ |      reply received      => stored
   |         X               |      error reply         => NOT stored
   |   ...timeout...         |      timeout / disconnect => UNKNOWN: may or may not be stored
```

A publish that raised `TimeoutError` during an outage can be buffered by the client and stored after reconnect (tested). So retrying without a `Nats-Msg-Id` creates duplicates.

| Exception | Meaning | Retry? |
|---|---|---|
| `nats.errors.TimeoutError` | outcome unknown | yes, **same msg id** |
| `nats.js.errors.NoStreamResponseError` | nothing answered: no stream binds the subject (or JetStream unavailable) | briefly; then fix config |
| `nats.js.errors.ServiceUnavailableError` | 503: includes stream full (10077) | with backoff; alert |
| `nats.js.errors.BadRequestError` | 10054 too big, 10060 wrong stream, 10070/10071 expectation failed, 10109 sealed, 10166/10165 TTL | no |
| `nats.errors.MaxPayloadError` | payload > server `max_payload` (default 1 MiB) | no |
| `nats.errors.ConnectionClosedError` | client closed | no; reconnect or exit |

- MUST await every publish and treat an exception as "not confirmed".
- MUST NOT let headers + payload exceed `max_payload`. The client checks only the payload; if headers push it over, the server drops the connection and nats-py stays **closed** with no reconnect (tested). Put large data in Object Store ([08](08-kv-objectstore-services.md)) and publish a reference.
- MUST NOT reuse one `headers` dict across calls: `stream=` and `msg_ttl=` mutate it.
- SHOULD pass `stream="NAME"` to fail if the subject is bound elsewhere.

## 6. Deduplication with `Nats-Msg-Id`

**What:** the stream remembers each `Nats-Msg-Id` for `duplicate_window` seconds. A repeat is not stored; you get a **successful** PubAck with the original `seq` and `duplicate=True`.
**Why:** makes publish retries safe.

- The id is scoped to the whole **stream**, not the subject: the same id on another subject is a duplicate.
- It is still remembered after the message was acked and removed from a work queue.
- After the window, the same id is stored again.
- MUST derive the id from the business event (`order-8831-paid`), never `uuid4()` generated inside the retry loop.
- MUST size the window to exceed your longest retry (including outbox relays).
- MUST NOT treat `duplicate=True` as an error.

## 7. Optimistic concurrency

**What:** "store only if nobody wrote since I looked". **Why:** several writers appending events for one entity must not overwrite each other's assumptions.

| Header | Stored only if |
|---|---|
| `Nats-Expected-Last-Subject-Sequence` | last sequence on this subject equals N; `0` = subject is empty |
| `+ Nats-Expected-Last-Subject-Sequence-Subject` | apply the check to this subject filter (e.g. `order.7.*`) |
| `Nats-Expected-Last-Sequence` | stream's last sequence equals N |
| `Nats-Expected-Last-Msg-Id` | last stored msg id equals value |
| `Nats-Expected-Stream` | stream name equals value |

Failure is `BadRequestError` (10071 for sequences). MUST handle it by re-reading (`get_last_msg`), re-deciding, then publishing; MUST NOT just overwrite the expected number and resend.

## 8. Concurrent publishing

Awaiting one publish at a time costs a round trip each. Two ways to overlap them:

1. **Bounded `gather` of `js.publish`** (default choice): every error raises normally.
2. **`js.publish_async`**: returns a future per message. Client-wide limit `nc.jetstream(publish_async_max_pending=4000)`.

**nats-py 2.17.0 trap (reproduced; no upstream report found in a quick search):** when the server replies with an *error* to `publish_async` (wrong sequence, message too big, ...), the future **never completes**. The error only reaches `error_cb`, `publish_async_completed()` hangs forever, and the pending slot leaks until `publish_async` stalls (`TooManyStalledMsgsError` with `wait_stall`, otherwise forever). A missing stream and successes complete normally.

- MUST wait with a timeout, `cancel()` unfinished futures (frees the slot) and treat them as failed.
- MUST pass `wait_stall=`, and keep each batch below the pending limit.
- MUST give each message a `Nats-Msg-Id` so failed ones can be resent.
- MUST NOT assume stored order matches intent when retries or concurrency are involved; for strict order publish one at a time.

## 9. Publisher program

```python
# file: publisher.py
import asyncio
import os

import nats
from nats.js import api
from nats.js.errors import (BadRequestError, NoStreamResponseError,
                            NotFoundError, ServiceUnavailableError)


async def publish_once(js, subject, data: bytes, msg_id: str, attempts=5):
    """Retry-safe publish. msg_id must identify the business event."""
    for attempt in range(1, attempts + 1):
        try:
            return await js.publish(subject, data, timeout=2, headers={"Nats-Msg-Id": msg_id})
        except (nats.errors.TimeoutError, NoStreamResponseError, ServiceUnavailableError):
            if attempt == attempts:
                raise
            await asyncio.sleep(0.2 * attempt)


async def publish_gather(js, items, limit=64):
    """items: (subject, data, msg_id). Returns PubAck or exception per item."""
    sem = asyncio.Semaphore(limit)

    async def one(item):
        async with sem:
            return await publish_once(js, *item)

    return await asyncio.gather(*(one(i) for i in items), return_exceptions=True)


async def publish_async_batch(js, items, timeout=5.0):
    """items: (subject, data, headers). Returns indexes that were NOT confirmed."""
    futures = [await js.publish_async(s, d, wait_stall=timeout, headers=dict(h))
               for s, d, h in items]
    if futures:
        await asyncio.wait(futures, timeout=timeout)
    failed = []
    for i, f in enumerate(futures):
        if not f.done():
            f.cancel()                               # server-side errors never resolve it
            failed.append(i)
        elif f.exception() is not None:
            failed.append(i)
    await asyncio.sleep(0)                           # let cancel callbacks free the slots
    return failed


async def main():
    errors = []

    async def on_error(e):
        errors.append(e)
        print("async error:", type(e).__name__)

    nc = await nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"), error_cb=on_error)
    js = nc.jetstream()
    try:
        await js.delete_stream("PUB")                # demo reset only
    except NotFoundError:
        pass
    await js.add_stream(api.StreamConfig(name="PUB", subjects=["pub.>"], max_age=3600,
                                         duplicate_window=120))

    # dedup
    first = await publish_once(js, "pub.order.1.created", b"{}", "order-1-created")
    again = await publish_once(js, "pub.order.1.created", b"{}", "order-1-created")
    assert not first.duplicate and again.duplicate and again.seq == first.seq

    # optimistic concurrency: two writers both saw the same last sequence
    seen = (await js.get_last_msg("PUB", "pub.order.1.created")).seq
    guard = {"Nats-Expected-Last-Subject-Sequence": str(seen),
             "Nats-Expected-Last-Subject-Sequence-Subject": "pub.order.1.*"}
    await js.publish("pub.order.1.paid", b"writer A", headers=dict(guard))
    try:
        await js.publish("pub.order.1.cancelled", b"writer B", headers=dict(guard))
    except BadRequestError as e:
        assert e.err_code == 10071
    else:
        raise AssertionError("stale write accepted")

    # bounded concurrency
    results = await publish_gather(js, [(f"pub.bulk.{i}", b"x", f"bulk-{i}") for i in range(500)])
    assert all(isinstance(r, api.PubAck) for r in results)

    # publish_async with one message the server rejects
    items = [("pub.async.1", b"a", {"Nats-Msg-Id": "async-1"}),
             ("pub.async.2", b"b", {"Nats-Expected-Last-Sequence": "999999"}),
             ("pub.async.3", b"c", {"Nats-Msg-Id": "async-3"})]
    assert await publish_async_batch(js, items, timeout=1.0) == [1]
    assert js.publish_async_pending() == 0

    try:
        await js.publish("nobody.listens", b"x")
    except NoStreamResponseError:
        pass
    else:
        raise AssertionError("expected NoStreamResponseError")

    assert (await js.stream_info("PUB")).state.messages == 1 + 1 + 500 + 2
    await nc.drain()
    print("OK")


asyncio.run(main())
```

## 10. Newer server features

| Feature (server) | nats-py 2.17.0 | Enable with | Use for |
|---|---|---|---|
| Per-message TTL (2.11) | native | `allow_msg_ttl=True`; `publish(msg_ttl=)` | some messages expire sooner |
| Delete markers (2.11) | native | `subject_delete_marker_ttl=` (s) | observers learn of age expiry |
| Rollup | header | `allow_rollup_hdrs=True`; `Nats-Rollup: sub\|all` | replace history with a snapshot |
| Atomic batch (2.12) | **headers only** | `allow_atomic=True` | several messages, all or none |
| Counter (2.12) | **headers only** | `allow_msg_counter=True, allow_direct=True` (at creation) | distributed counts |
| Schedules (2.12; repeating 2.14) | **headers only** | `allow_msg_schedules=True` | delayed / periodic publish |
| Fast batch (2.14) | **unverified** | `allow_batched=True` | not covered |

Rules and facts:

- **TTL:** minimum 1 s (10165); stream not enabled gives 10166. `msg_ttl` is truncated with `int()` (1.9 -> 1, 0.5 -> error). For `never` or `1m30s` set the `Nats-TTL` header yourself. TTL streams cannot also be counters. Delete markers carry `Nats-Marker-Reason`.
- **Atomic batch:** same `Nats-Batch-Id`, `Nats-Batch-Sequence` 1..n, `Nats-Batch-Commit: 1` on the last. Nothing is stored before commit; a gap fails the batch (10176); disabled stream 10174. `Nats-Batch-Commit: eob` (2.14) commits without storing that last message. Docs: default 1,000 messages per batch, 50 batches in flight, abandoned after 10 s idle with no error reply. Only the final PubAck proves commit.
- **Counter:** `Nats-Incr: +1`; `PubAck.val` is a **str**; the stored body is `{"val":"6"}`; a plain publish is rejected (10169). `Nats-Msg-Id` deduplicates increments.
- **Schedules:** publish to a schedule subject with `Nats-Schedule` and `Nats-Schedule-Target` (both subjects in the same stream, 10190). Accepted: `@at <RFC3339>`, `@every 1s`, `@daily`, 6-field cron (with seconds), optional `Nats-Schedule-Time-Zone`. Rejected: 5-field cron, `@every 100ms` (10189). Disabled: 10188. A one-shot schedule message is removed after it fires. Delivery across restarts: unverified.

```python
# file: features.py
import asyncio
import datetime as dt
import os

import nats
from nats.js import api
from nats.js.errors import NotFoundError


async def fresh(js, name, **kw):
    try:
        await js.delete_stream(name)                 # demo reset only
    except NotFoundError:
        pass
    await js.add_stream(api.StreamConfig(name=name, subjects=[f"{name.lower()}.>"], **kw))


async def main():
    nc = await nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"))
    js = nc.jetstream()

    await fresh(js, "FTTL", allow_msg_ttl=True)
    await js.publish("fttl.short", b"x", msg_ttl=1)
    await js.publish("fttl.keep", b"x", headers={"Nats-TTL": "1m30s"})

    await fresh(js, "FROLL", allow_rollup_hdrs=True)
    for body in (b"1", b"2"):
        await js.publish("froll.a", body)
    await js.publish("froll.a", b"snapshot", headers={"Nats-Rollup": "sub"})
    assert (await js.stream_info("FROLL")).state.messages == 1

    await fresh(js, "FBATCH", allow_atomic=True)
    def hdr(seq, **extra):
        return {"Nats-Batch-Id": "batch-1", "Nats-Batch-Sequence": str(seq), **extra}
    await nc.request("fbatch.a", b"a", headers=hdr(1), timeout=2)   # reply = batch accepted
    await nc.publish("fbatch.b", b"b", headers=hdr(2))
    ack = await js.publish("fbatch.c", b"c", headers=hdr(3, **{"Nats-Batch-Commit": "1"}))
    assert (ack.batch_id, ack.batch_size) == ("batch-1", 3)

    await fresh(js, "FCOUNT", allow_msg_counter=True, allow_direct=True)
    await js.publish("fcount.hits", b"", headers={api.Header.INCR: "+5"})
    ack = await js.publish("fcount.hits", b"", headers={api.Header.INCR: "+1"})
    assert int(ack.val) == 6

    await fresh(js, "FSCHED", allow_msg_schedules=True)
    at = (dt.datetime.now(dt.timezone.utc) + dt.timedelta(seconds=2)).strftime("%Y-%m-%dT%H:%M:%SZ")
    await js.publish("fsched.plan.job1", b"run me", headers={
        api.Header.SCHEDULE: f"@at {at}", api.Header.SCHEDULE_TARGET: "fsched.due.job1"})
    due = await js.pull_subscribe("fsched.due.>", durable="due", stream="FSCHED")
    (msg,) = await due.fetch(1, timeout=6)
    assert msg.data == b"run me"
    await msg.ack_sync()
    await due.unsubscribe()

    await asyncio.sleep(1)
    assert (await js.stream_info("FTTL")).state.messages == 1       # the 1 s message expired
    await nc.drain()
    print("OK")


asyncio.run(main())
```

## 11. Pitfalls

| Pitfall | Fix |
|---|---|
| Unlimited stream fills disk | set limits |
| `update_stream` with partial config resets fields | send full config |
| Work queue with `discard=old` drops jobs | `discard=new` |
| Retrying without msg id duplicates | stable `Nats-Msg-Id` |
| `publish_async_completed()` hangs | timeout + cancel (section 8) |
| Memory stream vanishes on restart | use file |
| Interest stream "loses" early messages | create consumers first |
| 2.15 allows 1000 consumers per stream when `max_consumers` is unset (the next fails with 10026) | set `max_consumers` if you need more |

## Sources

- https://docs.nats.io/nats-concepts/jetstream/streams
- https://docs.nats.io/reference/jetstream/api/headers
- https://docs.nats.io/nats-concepts/jetstream/headers
- https://docs.nats.io/learn/jetstream/advanced-publishing
- https://docs.nats.io/learn/jetstream/message-ttl
- https://docs.nats.io/release-notes/whats_new/whats_new_212
- https://docs.nats.io/release-notes/whats_new/whats_new_214
- https://nats.io/blog/nats-server-2.15-release/
- https://github.com/nats-io/nats.py
