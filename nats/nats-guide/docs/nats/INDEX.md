# NATS implementation guide: index

Python first, some TypeScript. Checked 2026-12-05 against nats-server 2.15.3, nats-py 2.17.0 and `@nats-io/*` 3.5.0.

## How a coding agent uses this set

1. Read this file first. Then read **only** the files listed for your task. Do not load all ten.
2. Follow MUST / MUST NOT rules. If a project must break one, say so and why.
3. Blocks starting `# file:` / `// file:` are complete programs run against a local server. Other blocks are fragments.
4. **Demo programs delete and recreate streams and buckets.** Run them only against a throwaway local server. Never copy the reset code into a service.
5. Demos cut corners (plain `connect`, few stream limits, provisioning inside the program). For services use the factory in [03](03-python-client.md#configuration-and-connection-factory) and the runtime and shutdown in [02](02-core-nats.md#production-connection-and-shutdown).
6. Do not fill gaps from memory: check [Unverified](#unverified), then the installed library source or official docs.

## Task -> file

| Task | Read |
|---|---|
| Choose core NATS, JetStream, KV or services | [04](04-jetstream-concepts.md), [02](02-core-nats.md) |
| Subjects, pub/sub, queue groups, request-reply | [02](02-core-nats.md) |
| Python project layout, connection, schemas, errors, asyncio, library choice | [03](03-python-client.md) |
| Create or change streams; publish, dedup, concurrency, TTL, batches, schedules | [05](05-jetstream-streams-and-publishing.md) |
| Write a worker; acks, retries, backoff, fetch, lag, push, ordered | [06](06-jetstream-consumers.md) |
| Long jobs, dead letters, fan-out, idempotency, replay, outbox | [07](07-jetstream-patterns.md) |
| KV, locks and leases, large payloads, `nats.micro` | [08](08-kv-objectstore-services.md) |
| TypeScript (Node, browser) | [09](09-typescript.md) (plus [04](04-jetstream-concepts.md) for concepts) |
| Server config, TLS, auth, permissions, cluster, upgrades, Compose | [01](01-server-and-security.md) |
| Tests, monitoring, debugging, graceful shutdown, AWS and Lambda | [10](10-testing-and-operations.md) |

## JetStream reading order

1. [04 concepts](04-jetstream-concepts.md): streams, consumers, retention, acks, delivery guarantees, durability, design decisions.
2. [05 streams and publishing](05-jetstream-streams-and-publishing.md).
3. [06 consumers](06-jetstream-consumers.md).
4. [07 patterns](07-jetstream-patterns.md): start from the closest pattern, do not invent one.
5. [10 testing and operations](10-testing-and-operations.md). [08](08-kv-objectstore-services.md) if you need KV or Object Store.

## Non-negotiable rules

Connection and core:

- One named, long-lived connection per process; `error_cb` set; `max_reconnect_attempts=-1`; `connect` inside `asyncio.wait_for`; unexpected close exits non-zero. [02](02-core-nats.md#production-connection-and-shutdown)
- Core NATS is at-most-once. Work that must not be lost uses JetStream. [02](02-core-nats.md#core-or-jetstream)
- Validate every value put into a subject token, and every inbound payload. [02](02-core-nats.md#subjects), [03](03-python-client.md#serialization-and-schemas)
- Headers plus body must fit `max_payload`; large data goes to Object Store. [02](02-core-nats.md#headers-and-payload-limits)
- Never block the event loop; bound concurrency; keep task references. [03](03-python-client.md#asyncio-rules)

JetStream:

- Publish with `js.publish` and await the PubAck; retry only with the same business-derived `Nats-Msg-Id`. [05](05-jetstream-streams-and-publishing.md#5-publish-with-ack)
- Every production stream is bounded (`max_bytes` and/or `max_age`); work queues use `discard=new`. [05](05-jetstream-streams-and-publishing.md#3-limits-and-discard)
- A provisioning job owns streams and consumers, and sends the full config. Services bind (`pull_subscribe_bind`). [05](05-jetstream-streams-and-publishing.md#4-provisioning-and-updates), [06](06-jetstream-consumers.md#3-consumerconfig)
- Pull consumers, explicit ack **after** the work, idempotent handlers. Never claim exactly-once. [04](04-jetstream-concepts.md#8-delivery-guarantees)
- Heartbeat long jobs with `in_progress()` and bound them with a timeout; failures use `nak(delay=...)`. [06](06-jetstream-consumers.md#6-ackwait-heartbeats-backoff-maxdeliver-maxackpending)
- Finite `max_deliver` plus **both** dead-letter paths: handler failure, and the `MAX_DELIVERIES` advisory (it can wait for a later pull). [07](07-jetstream-patterns.md#2-retries-and-dead-letter-stream)
- Every long-running fetch loop carries the #1113 `CancelledError` guard. [06](06-jetstream-consumers.md#8-a-robust-worker)
- Shutdown: stop fetching, finish and settle jobs, `unsubscribe()` pull subscriptions, then `nc.drain()`. [06](06-jetstream-consumers.md#11-graceful-shutdown-and-the-drain-trap)
- Durations are **seconds** in nats-py, **nanoseconds** in `@nats-io/jetstream`. [05](05-jetstream-streams-and-publishing.md#2-streamconfig-fields), [09](09-typescript.md#typescript-traps-must--must-not)

Security and testing:

- Pinned, patched server; TLS; one least-privilege user and inbox prefix per service; monitoring and route ports private. [01](01-server-and-security.md)
- Test against a real `nats-server`, including redelivery, duplicates, poison messages, permissions and restart. [10](10-testing-and-operations.md#testing-rules)

## Version pins

| Item | Pin |
|---|---|
| nats-server | `2.15.3` (maintained previous line: `2.14.10`); image `nats:2.15.3-alpine`; Helm chart 2.15.3 |
| Python | `>=3.11` for this code; only 3.13 was tested, so deploy 3.13 |
| Python packages | `nats-py[nkeys]==2.17.0` (add `aiohttp` extra for WebSocket), `pydantic==2.14.4` |
| Python tests | `pytest==9.2.0`, `pytest-asyncio==1.5.0` |
| TypeScript | `@nats-io/{transport-node,nats-core,jetstream,kv,obj,services}` `3.5.0`; Node >= 22; `typescript` 7.0.2; `vitest` 5.1.2 |

## Library choice

- **Python: `nats-py`.** `faststream[nats]==0.7.9` only if the team wants the framework: pin `nats-py==2.16.0` with it and set `ack_policy` on every subscriber. The `nats-core` / `nats-jetstream` rewrite is Beta: experiments only. [03](03-python-client.md#library-choice)
- **TypeScript: `@nats-io/transport-node`** (Node) or `wsconnect` from `@nats-io/nats-core` (browser), plus `@nats-io/jetstream`, `kv`, `obj`, `services`. Never `nats` 2.x or `nats.ws` (deprecated). [09](09-typescript.md#libraries)

## Known client bugs and traps

| Client | Problem | Workaround |
|---|---|---|
| nats-py 2.17.0 | `publish_async`: a rejected publish never resolves its future; `publish_async_completed()` hangs | wait with a timeout, `cancel()` unfinished, treat as failed ([05](05-jetstream-streams-and-publishing.md#8-concurrent-publishing)) |
| nats-py 2.17.0 | `fetch(1)` can raise a spurious `CancelledError` after a server shutdown (#1113) | guard: re-raise only if `current_task().cancelling()` ([06](06-jetstream-consumers.md#7-fetching)) |
| nats-py | headers pushing a message over `max_payload` close the connection for good | check headers plus body ([02](02-core-nats.md#headers-and-payload-limits)) |
| nats-py | after an empty `fetch`, `nc.drain()` blocks for `drain_timeout` | `unsubscribe()` first ([06](06-jetstream-consumers.md#11-graceful-shutdown-and-the-drain-trap)) |
| nats-py | during `nc.drain()`, `request`, `js.publish`, `ack_sync` from handlers time out | drain subscriptions, finish handlers, then connection ([02](02-core-nats.md#production-connection-and-shutdown)) |
| nats-py | `connect()` can block forever | `asyncio.wait_for` |
| nats-py | ordered consumer started `BY_START_TIME` stops after a reset (#1094) | start by sequence ([06](06-jetstream-consumers.md#12-push-and-ordered-consumers-lag)) |
| nats-py | KV with `limit_marker_ttl`: expired key returns `value=None` | treat as absent ([08](08-kv-objectstore-services.md#kv-ttl-and-leases)) |
| nats-py | Object Store `get` hangs if chunks are gone | `asyncio.wait_for` ([08](08-kv-objectstore-services.md#object-store-claim-check)) |
| `nats.micro` | `stop()` before drain loses requests; exceptions leak to callers | drain the connection; catch in handlers ([08](08-kv-objectstore-services.md#services-natsmicro)) |
| FastStream 0.7.9 + nats-py 2.17.0 | pull subscriber stops after a server restart | `nats-py==2.16.0` |
| nats-jetstream 0.3.0 | `backoff` is read as nanoseconds | pass nanosecond integers |
| nats.js | core publishes while disconnected are silently dropped | JetStream publish for anything that matters |
| nats.js | drain does not await async handlers | track promises ([09](09-typescript.md#service-with-graceful-shutdown)) |

Re-test these, and drop workarounds, when upgrading a client.

## Unverified

Check these yourself before relying on them. "Verified" elsewhere means one local machine.

- **Clusters** beyond a local 3-node check: replica behaviour under failure, leader elections, rolling restart and upgrade, lame duck, mirrors and sources across servers.
- **Containers and orchestration:** Docker, Compose (config parsed only), Helm, testcontainers, Kubernetes.
- **AWS:** hosting advice and real Lambda (only a local simulation). **Browser:** never run in a real one.
- **`nats` CLI command syntax.** Prometheus exporter and tracing.
- **Auth:** JWT/operator mode and `.creds`, auth callout, `verify_and_map`, `handshake_first`, bcrypt tooling, leafnodes, gateways, MQTT. Advisory-forwarder permissions.
- **Durability:** no power-loss testing; whether the other Jepsen 2.12.1 findings are fixed.
- **Features:** fast batch publish, async persist mode's effect, schedules across restarts, orbit.py behaviour.
- **Security advisories** 2026-20, -21, -25 to -27 were not read.
- Anything released after 2026-12-05.

## For the human: adding this to a project

1. Copy `INDEX.md` and the ten numbered files into `docs/nats/` in your repository (keep the names: links are relative).
2. Add this line to the project's `CLAUDE.md`:

   ```markdown
   Before any NATS or JetStream work, read docs/nats/INDEX.md, then only the files it lists for the task.
   ```

3. Keep it a plain path. Do not `@`-import the files: that would load them into every session.
4. When you upgrade the server or a client, re-check the pins, the known bugs and the unverified list.
