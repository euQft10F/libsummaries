# JetStream concepts

Checked 2026-12-05: nats-server 2.15.3 (single node), nats-py 2.17.0, Python 3.11+. Nothing here was tested on a cluster. Read this before writing JetStream code. Siblings: [INDEX](INDEX.md), [server and security](01-server-and-security.md), [core NATS](02-core-nats.md), [Python client](03-python-client.md), [streams and publishing](05-jetstream-streams-and-publishing.md), [consumers](06-jetstream-consumers.md), [patterns](07-jetstream-patterns.md), [KV, Object Store, services](08-kv-objectstore-services.md), [testing and operations](10-testing-and-operations.md).

## 1. Core NATS vs JetStream

**Core NATS** is a live message router. A published message goes to the subscribers connected *now*. Nothing is stored; if nobody listens, or a subscriber crashes mid-message, it is gone (at-most-once).

**JetStream** is the persistence layer inside the same server (`nats-server -js`). A **stream** records messages published to chosen subjects; **consumers** read them back, track progress and redeliver what was not acknowledged. It exists so that publisher and reader need not be alive at the same time and a crash does not lose work.

```
core:       pub --> server --> whoever is subscribed right now            (no memory)

JetStream:  pub --> server --> STREAM (stored log) <-- CONSUMER (cursor) <-- worker
            pub <-- PubAck                           worker --> ack
```

| Need | Use |
|---|---|
| Request/reply (RPC) with a caller waiting | core request/reply |
| Live telemetry where the next value replaces a lost one | core pub/sub |
| Work that must happen even if workers are down | JetStream, work-queue stream |
| Events several services must each receive, including after downtime | JetStream, one durable consumer per service |
| History, audit, replay | JetStream, limits retention |
| Latest value per key | KV ([08](08-kv-objectstore-services.md), built on streams) |
| Large blobs | Object Store ([08](08-kv-objectstore-services.md)); pass a reference in the message |

- MUST NOT use JetStream for plain request/reply: a stored request outlives the caller that gave up.
- MUST publish to streams with `js.publish`, not `nc.publish`. Core publish *is* stored if the subject matches, but returns no ack, so rejections and losses are silent.

## 2. Mental model

Three server-side objects. Keep them separate in your head.

```
                  STREAM "ORDERS"   subjects: orders.>          (the data)
   publish        +----+----+----+----+----+----+
  ------------->  | 1  | 2  | 3  | 4  | 5  | 6  |  append only, numbered
                  +----+----+----+----+----+----+
                        ^                   ^
          CONSUMER "billing"      CONSUMER "email"              (cursors + ack state)
          filter orders.*.paid    filter orders.>
              |         |                |
          worker A   worker B         worker C                  (your processes)
          (A and B SHARE billing's messages; email gets its OWN copy of everything)
```

1. A **stream** owns data: which subjects, how much, how long.
2. A **consumer** owns a reading position over one stream: what to deliver, what is still unacked, when to redeliver. It stores no copy of the data.
3. A **client** is stateless with respect to progress. It asks a consumer for messages and acks them.

Consequences:

- Same consumer name from many processes = load balancing. Different consumer names = fan-out.
- Restarting a worker loses nothing: the position is on the server.
- Reading does not delete (except under work-queue or interest retention).

## 3. Subjects and streams

A **subject** is a dot-separated name such as `orders.1234.created`. `*` matches one token, `>` matches one or more trailing tokens (details: [02](02-core-nats.md)).

A stream **binds** subjects. One publish to a bound subject is stored in that one stream. Two streams cannot bind overlapping subjects (error 10065), and a stream cannot be renamed. A stream created without `subjects` binds its own name.

- MUST design event subjects as `domain[.entity][.scope].id.event` (the scheme in [02](02-core-nats.md#subjects)), putting what consumers filter on into tokens (`orders.<order_id>.paid`). Filtering and per-subject limits work on subjects, not on payload or headers.
- MUST NOT bind `>` or other catch-all patterns; bind a prefix your application owns.
- SHOULD create one stream per domain with one retention need, not one per subject. Split when limits, retention, durability or ownership differ.

## 4. Messages and sequences

A stored message has subject, headers, payload, timestamp and a **stream sequence**.

| Number | Where | Meaning |
|---|---|---|
| stream sequence | `PubAck.seq`, `msg.metadata.sequence.stream` | position in the stream; assigned once, never reused for another message. Gaps appear after deletes, limits or acks |
| consumer sequence | `msg.metadata.sequence.consumer` | counts deliveries by this consumer, redeliveries included |
| delivery count | `msg.metadata.num_delivered` | 1 on first delivery, 2+ means redelivery |
| pending | `msg.metadata.num_pending` | matching messages not yet delivered to this consumer |

- MUST use the stream sequence (or your own business id) to identify a message. MUST NOT use the consumer sequence: it changes on redelivery.

## 5. Streams: retention

Retention decides **when a message may be removed**.

```
limits (default):  keep until max_msgs / max_bytes / max_age says otherwise. Acks do not delete.
                   [1][2][3][4]   consumer acks 1,2  ->  [1][2][3][4]     log, replayable

workqueue:         one ack removes it. Each message is handled by one consumer.
                   [1][2][3][4]   worker acks 1,2    ->  [3][4]           to-do list

interest:          removed once EVERY consumer interested in it has acked.
                   [1][2]   A acks 1  -> [1][2] ;  B acks 1 -> [2]
                   no consumer exists at publish time -> publish is acked, message NOT stored
```

| Question | limits | workqueue | interest |
|---|---|---|---|
| Replay possible | yes | no | no |
| Several independent readers | yes | only with non-overlapping filters | yes |
| Consumer rules | nothing special | explicit ack, deliver-all, filters must not overlap | create consumers before publishing |
| Message survives `max_deliver` exhaustion | yes | yes, stuck until you delete it | yes |
| `term()` | stays | **removed** | removed once no other consumer needs it |

(`interest` with `term()` was tested with one consumer.)

Limits apply under **all three** policies. A work queue with `max_age` expires unprocessed jobs; with `max_msgs` and the default `discard=old` it silently drops the oldest unprocessed job (both tested).

- MUST pick limits retention when in doubt; it is the only one that lets you fix a bug and re-read.
- MUST create interest-stream consumers **before** the first publish.
- MUST NOT put `max_age` on a work queue shorter than the longest backlog you intend to survive.

## 6. Consumers

| Kind | What it is | Use for |
|---|---|---|
| **durable** (has `durable_name`) | server keeps it and its position until deleted (unless you set `inactive_threshold`) | services, workers |
| **ephemeral** (no durable name) | removed after inactivity (nats-py: 5 s default) | throwaway reads |
| **pull** | client asks for N messages (`fetch`) | workers; flow control is built in |
| **push** | server sends to a delivery subject (`js.subscribe`) | simple low-volume callbacks |
| **ordered** | client-managed ephemeral, no acks, in order, recreated after gaps | replay, rebuild, tailing |

Details and code: [06](06-jetstream-consumers.md).

## 7. Acknowledgements and message life cycle

An **ack** is the reader telling the consumer what happened. Without it the server cannot know whether the work survived.

```
 stored --fetch--> DELIVERED (pending, timer = ack_wait)
                      |-- ack / ack_sync ------------> done  (work queue: deleted)
                      |-- in_progress ---------------> timer restarts, stays pending
                      |-- nak(delay) ----------------> redelivered after delay
                      |-- term ----------------------> never again (work queue: deleted)
                      |-- ack_wait expires ----------> redelivered
                      '-- delivered max_deliver times -> abandoned by this consumer,
                                                         advisory published (it can wait for a later pull,
                                                         see 06), NOT dead-lettered for you
```

## 8. Delivery guarantees

| Guarantee | Meaning | How you get it |
|---|---|---|
| at-most-once | may be lost, never repeated | core NATS, or `AckPolicy.NONE` |
| at-least-once | never lost while retained and within `max_deliver`; may repeat | explicit ack after the work (default policy). **The normal case** |
| "exactly once" | see below | not provided end to end |

What people call exactly-once in JetStream is two narrow mechanisms:

1. **Publish deduplication**: a repeated `Nats-Msg-Id` within the stream's `duplicate_window` (default 120 s) is not stored again.
2. **Double ack** (`ack_sync`): the reader learns the server received the ack.

Where duplicates still happen:

```
 producer --publish--> [stream] --deliver--> worker --> side effect (DB, email, HTTP) --> ack
     (a)                                                   (b)                          (c)

 (a) retry after the dedup window, or with a new id        -> stored twice
 (b) worker dies after the side effect, before the ack     -> side effect runs again
 (c) ack lost, or ack_wait expires while still working     -> another delivery
```

Neither mechanism covers (b): the server cannot roll back your database or un-send an email.

- MUST make every handler idempotent (pattern 4 in [07](07-jetstream-patterns.md)). Dedup and `ack_sync` reduce duplicates; they do not remove the need.
- MUST NOT tell users or write in docs that the system is "exactly once" unless the effect itself is deduplicated.

**Ordering.** A stream stores in arrival order. Delivery order is *not* preserved across redeliveries: after `nak(delay)`, later messages are delivered first (tested). If order matters set `max_ack_pending=1` (one in flight in the whole consumer; a delayed message then blocks the rest, tested) or order by a version number in your data.

## 9. Storage, replicas, durability

| Setting | Options | Meaning |
|---|---|---|
| `storage` | `file` (default), `memory` | memory is lost on restart. On a single server the **stream definition disappears too** (tested) |
| `num_replicas` | 1 (default) to 5 | copies across cluster servers, kept consistent by majority vote |
| server `sync_interval` | duration or `always` | when file writes are forced to disk (fsync) |

**Replicas** exist to survive server loss. Per the docs (not tested here): R1 has no fault tolerance; R3 survives one server failure; R5 survives two and is the maximum; use odd numbers; without a majority writes block. More than 1 needs a cluster (a single server returns error 10074).

**Durability and fsync.** A PubAck means the server accepted and wrote the message, **not** that it reached the disk platter. On 2.15.3 `sync_interval` defaults to **2 minutes**. A power loss or kernel crash can lose acknowledged messages. Jepsen showed acknowledged-write loss from this on 2.12.1 (it also reported file and snapshot corruption problems; whether those are fixed in 2.15 was **not verified**).

```
# nats-server.conf: when losing an acked message is unacceptable (costs throughput; needs restart)
jetstream { store_dir: /data/js, sync_interval: always }
```

For replicated streams, the 2.15 release notes say `sync: always` now relies on Raft and no longer syncs each stream message (not tested).

| Requirement | Setup |
|---|---|
| Dev, rebuildable data | file, R1, defaults |
| Survive a node failure | 3+ node cluster, R3 |
| Single server, acked data must survive power loss | R1 + `sync_interval: always` + backups |
| Important data, cluster | R3, independent power/zones; decide explicitly on `sync_interval` |
| Cache, loss acceptable | memory |

- MUST state the durability choice in the design. MUST NOT assume "file storage" means "fsynced".
- MUST NOT read nats-py's `PersistMode.DEFAULT` docstring ("synchronous writes with fsync") as overriding the 2-minute server default. `PersistMode.ASYNC` (2.12+, R1) weakens durability further.
- MUST keep the source of truth recoverable (database, [outbox](07-jetstream-patterns.md)) if the data matters.

## 10. First program

```python
# file: hello_jetstream.py
import asyncio
import os

import nats
from nats.js import api
from nats.js.errors import NotFoundError


async def main():
    nc = await nats.connect(os.getenv("NATS_URL", "nats://localhost:4222"))
    js = nc.jetstream()
    try:
        await js.delete_stream("HELLO")                 # demo reset only
    except NotFoundError:
        pass
    await js.add_stream(api.StreamConfig(name="HELLO", subjects=["hello.>"], max_msgs=1000))

    for i in range(1, 4):                               # stored although nobody reads yet
        ack = await js.publish(f"hello.{i}", f"msg {i}".encode())
        assert (ack.stream, ack.seq) == ("HELLO", i)

    for name in ("alpha", "beta"):                      # two consumers, two independent cursors
        await js.add_consumer("HELLO", api.ConsumerConfig(durable_name=name))
        sub = await js.pull_subscribe_bind(consumer=name, stream="HELLO")
        msgs = await sub.fetch(3, timeout=2)
        for m in msgs:
            await m.ack_sync()
        assert [m.metadata.sequence.stream for m in msgs] == [1, 2, 3]
        print(name, [m.data.decode() for m in msgs])
        await sub.unsubscribe()                         # before drain: see 06

    assert (await js.stream_info("HELLO")).state.messages == 3   # limits retention keeps them
    await nc.drain()


asyncio.run(main())
```

## 11. Design decisions, in order

| # | Decide | Default | Change when |
|---|---|---|---|
| 1 | Subjects | `domain.id.event` | you need other filter axes |
| 2 | Retention | limits | to-do semantics: workqueue |
| 3 | Limits | always set `max_age` and/or `max_bytes` | never leave all unlimited in production |
| 4 | Discard | `old` | work queue or "must not lose": `new` (publisher gets an error) |
| 5 | Storage / replicas | file / 1 | availability: R3 |
| 6 | Dedup window | 120 s | publisher may retry later than that |
| 7 | Consumer per | service or job type | |
| 8 | Delivery | pull, explicit ack | read-only replay: ordered |
| 9 | `ack_wait` | 30 s + `in_progress` for long jobs | fast detection of dead workers |
| 10 | `max_deliver` | finite (e.g. 5) plus a dead-letter path | -1 only if infinite retry is truly wanted |
| 11 | Duplicates | idempotent handler | |

## Glossary

- **Ack floor**: sequence up to which everything is acked for a consumer.
- **Advisory**: event the server publishes about JetStream (`$JS.EVENT.ADVISORY.>`).
- **Dead-letter queue (DLQ)**: your own stream for messages that cannot be processed. Not built in.
- **Dedup window**: period in which a repeated `Nats-Msg-Id` is ignored.
- **Discard policy**: what happens at a limit: drop oldest (`old`) or refuse new (`new`).
- **Durable**: named, persistent consumer.
- **Filter subject**: part of a stream a consumer sees.
- **PubAck**: server's reply confirming a JetStream publish.
- **Pending (`num_pending`)**: not yet delivered. **Ack pending**: delivered, not yet acked.
- **Redelivery**: the same message delivered again.
- **Replicas**: copies of a stream or consumer in a cluster.
- **Work queue**: retention where an ack deletes the message.

## Sources

- https://docs.nats.io/nats-concepts/jetstream/streams
- https://docs.nats.io/nats-concepts/jetstream/consumers
- https://docs.nats.io/nats-concepts/jetstream/js_model
- https://docs.nats.io/learn/jetstream/acknowledgment
- https://docs.nats.io/learn/jetstream/delivery-and-acknowledgment
- https://docs.nats.io/learn/jetstream/surviving-node-loss
- https://docs.nats.io/reference/config/jetstream/sync_interval
- https://jepsen.io/analyses/nats-2.12.1
- https://www.synadia.com/blog/jepsen-nats-2-12-1
- https://nats.io/blog/nats-server-2.15-release/
