# NATS with TypeScript (Node and browser)

Checked 2026-12-05: `@nats-io/*` 3.5.0, Node 22, TypeScript 7.0.2, nats-server 2.15.3. Siblings: [INDEX](INDEX.md), [server and security](01-server-and-security.md), [core NATS](02-core-nats.md), [JetStream concepts](04-jetstream-concepts.md), [consumers](06-jetstream-consumers.md), [KV and services](08-kv-objectstore-services.md), [testing and operations](10-testing-and-operations.md).

## Libraries

| Need | Use |
|---|---|
| Node connection | `@nats-io/transport-node` (re-exports core) |
| Browser connection | `@nats-io/nats-core` `wsconnect` |
| JetStream / KV / Object Store / services | `@nats-io/jetstream` / `kv` / `obj` / `services` |
| `nats` 2.x or `nats.ws` | **Never**: deprecated on npm |

```json
{
  "type": "module",
  "engines": { "node": ">=22" },
  "dependencies": {
    "@nats-io/transport-node": "3.5.0",
    "@nats-io/jetstream": "3.5.0",
    "@nats-io/kv": "3.5.0",
    "@nats-io/services": "3.5.0"
  },
  "devDependencies": { "typescript": "7.0.2", "@types/node": "^22" }
}
```

Add `@nats-io/nats-core` 3.5.0 for the browser, `@nats-io/obj` 3.5.0 for Object Store, and `vitest` 5.1.2 for tests.

tsconfig: `"target": "es2022", "module": "nodenext", "strict": true, "types": ["node"]`.

## TypeScript traps (MUST / MUST NOT)

- MUST NOT assume publishes survive a disconnect. nats.js **silently drops** core publishes made while disconnected. Use JetStream publish (awaits an ack) for anything that matters.
- MUST track in-flight async handlers yourself. `sub.drain()` and `nc.drain()` do **not** await them; replies are lost.
- MUST bound concurrency. A `callback` that is `async` is not awaited, so calls pile up without limit. A `for await` loop processes one at a time.
- MUST set `waitOnFirstConnect: true` for services (otherwise the first failed connect rejects), and `maxReconnectAttempts: -1` (default 10).
- MUST watch `nc.status()` and `nc.closed()`. `closed()` **resolves** (with an error or `undefined`), it does not reject.
- Two auth errors in a row stop reconnecting unless `ignoreAuthErrorAbort: true`.
- `nc.request` does not throw on a service error reply: check `ServiceError.toServiceError(r)`.
- `kv.get` returns `null` for a missing key but an entry with `operation` `"DEL"` or `"PURGE"` for a removed one. Test `operation === "PUT"`.
- MUST NOT use `StringCodec`, `JSONCodec`, `nc.jetstream()` (all removed). Use `msg.string()`, `msg.json<T>()`, `jetstream(nc)`.
- `msg.json<T>()` is a cast, not validation. Validate untrusted payloads.
- MUST give JetStream durations such as `ack_wait` in **nanoseconds** here, and `nak(ms)` delays in milliseconds. nats-py uses seconds.
- `max_payload` (1 MiB) counts headers plus data. The TypeScript client checks both and throws `InvalidArgumentError`; the connection survives.

| Default | Value |
|---|---|
| request timeout | 1 s |
| connect timeout | 20 s |
| reconnect wait / jitter | 2 s / 100 ms (1 s with TLS) |

## Core: connection, pub/sub, request-reply

```ts
// file: core.ts
import { connect, NoRespondersError, RequestError, TimeoutError } from "@nats-io/transport-node";

const nc = await connect({
  servers: process.env.NATS_URL ?? "nats://localhost:4222",
  name: "core-demo",
  maxReconnectAttempts: -1,
  waitOnFirstConnect: true,
  // user, pass, inboxPrefix, tls: see 01-server-and-security.md
});
void (async () => {
  for await (const s of nc.status()) {
    if (s.type === "error") console.error("nats error", s.error);
    else if (s.type === "disconnect" || s.type === "reconnect") console.warn("nats", s.type);
  }
})();

// pub/sub: the iterator handles one message at a time
const events = nc.subscribe("demo.events.*", { max: 3 });
const consumed = (async () => {
  for await (const m of events) console.log(m.subject, m.json<{ n: number }>().n);
})();

// request-reply responder in a queue group
nc.subscribe("demo.upper", {
  queue: "upper",
  callback: (err, msg) => {
    if (err) return console.error(err);
    msg.respond(msg.string().toUpperCase());
  },
});
await nc.flush(); // server has registered the subscriptions

for (let n = 0; n < 3; n++) nc.publish(`demo.events.${n}`, JSON.stringify({ n }));
await consumed;

const reply = await nc.request("demo.upper", "hello", { timeout: 2000 });
console.log(reply.string());

try {
  await nc.request("demo.nobody", "", { timeout: 2000 });
} catch (e) {
  if (e instanceof RequestError && e.cause instanceof NoRespondersError) console.log("no responders");
  else if (e instanceof TimeoutError) console.log("timeout");
  else throw e;
}

await nc.drain();
const err = await nc.closed();
if (err) throw err;
```

## JetStream: publish and consume

- Create streams and consumers in provisioning ([01](01-server-and-security.md)); services only `get` them. The demo creates and deletes its own.
- Publish with `msgID` (a business ID) so retries deduplicate.
- `ack()` after the side effect succeeds; `nak(ms)` for transient errors; `term(reason)` for poison messages; `working()` for long jobs.
- `ack()` is fire-and-forget; `await m.ackAck()` confirms the server got it.
- Handlers MUST be idempotent: delivery is at least once.

```ts
// file: jetstream.ts
import { connect } from "@nats-io/transport-node";
import { AckPolicy, jetstream, jetstreamManager } from "@nats-io/jetstream";

const nc = await connect({ servers: process.env.NATS_URL ?? "nats://localhost:4222" });
const jsm = await jetstreamManager(nc);
await jsm.streams.add({ name: "TS_JOBS", subjects: ["ts.jobs.*"], max_bytes: 8 * 1024 * 1024 });
await jsm.consumers.add("TS_JOBS", {
  durable_name: "workers",
  ack_policy: AckPolicy.Explicit,
  ack_wait: 30_000_000_000, // nanoseconds
  max_deliver: 5,
});

const js = jetstream(nc);
for (const id of ["a", "b", "bad"]) {
  const ack = await js.publish("ts.jobs.new", JSON.stringify({ id }), { msgID: id });
  console.log("stored", ack.stream, ack.seq, ack.duplicate);
}
const again = await js.publish("ts.jobs.new", JSON.stringify({ id: "a" }), { msgID: "a" });
console.log("duplicate:", again.duplicate); // true

const consumer = await js.consumers.get("TS_JOBS", "workers");
const messages = await consumer.consume({ max_messages: 10 });
let done = 0;
for await (const m of messages) { // sequential; max_messages bounds the client buffer
  try {
    const job = m.json<{ id: string }>();
    if (job.id === "bad") {
      m.term("unprocessable");
    } else if (job.id === "b" && m.info.deliveryCount === 1) {
      m.nak(100); // simulate a transient failure
      continue;
    } else {
      await m.ackAck();
    }
  } catch (e) {
    console.error(e);
    m.nak(1000);
    continue;
  }
  if (++done === 3) break; // a service would instead call messages.close() on shutdown
}

await jsm.streams.delete("TS_JOBS");
await nc.drain();
```

| Consume API | Use when |
|---|---|
| `consumer.next({ expires })` | one message, scripts, Lambda-style work; returns `null` when empty |
| `consumer.fetch({ max_messages, expires })` | bounded batch |
| `consumer.consume({ max_messages })` | long-running worker; `max_messages: 1` spreads load best across instances |
| `js.consumers.get("STREAM")` (no name) | ordered, ephemeral replay by one reader |

## KV

```ts
// file: kv.ts
import { connect } from "@nats-io/transport-node";
import { JetStreamApiError } from "@nats-io/jetstream";
import { Kvm } from "@nats-io/kv";

const nc = await connect({ servers: process.env.NATS_URL ?? "nats://localhost:4222" });
const kv = await new Kvm(nc).create("ts_cfg", { history: 5, max_bytes: 4 * 1024 * 1024 });
// services with read-only or no admin rights: await new Kvm(nc).open("ts_cfg")

const watch = await kv.watch({ key: "limit" });
const seen = (async () => {
  for await (const e of watch) {
    console.log("watch", e.key, e.operation, e.operation === "PUT" ? e.string() : "");
    if (e.operation === "DEL") break;
  }
})();

const rev = await kv.create("limit", "10"); // fails if the key exists
await kv.update("limit", "11", rev); // compare-and-set on revision
try {
  await kv.update("limit", "12", rev); // stale revision
} catch (e) {
  if (!(e instanceof JetStreamApiError)) throw e;
  console.log("conflict: re-read and retry");
}

const entry = await kv.get("limit");
console.log(entry?.operation === "PUT" ? entry.string() : "absent");
await kv.delete("limit");
console.log((await kv.get("limit"))?.operation); // DEL
await seen;

await kv.destroy(); // demo cleanup only
await nc.drain();
```

History is at most 64. Object Store (`new Objm(nc)`, `putBlob`/`getBlob`, or streams) is for values larger than a message: see [08](08-kv-objectstore-services.md).

## Service, with graceful shutdown

- Handler throw or rejection: caller gets 500 `internal error`; the process stays up.
- Shutdown order MUST be: `svc.stop()`, await in-flight work, `nc.drain()`. This is the **opposite** of Python `nats.micro`, where `stop()` first loses requests ([08](08-kv-objectstore-services.md#services-natsmicro)).
- A long-running service waits on `await nc.closed()` and exits non-zero if it returns an error. This demo calls itself, then signals itself.

```ts
// file: service.ts
import { connect } from "@nats-io/transport-node";
import { ServiceError, Svcm } from "@nats-io/services";

const url = process.env.NATS_URL ?? "nats://localhost:4222";
const nc = await connect({ servers: url, name: "pricing", maxReconnectAttempts: -1, waitOnFirstConnect: true });
const svc = await new Svcm(nc).add({ name: "pricing", version: "1.0.0" });

const inflight = new Set<Promise<void>>();
function track(work: Promise<void>): void {
  const p: Promise<void> = work
    .catch((e) => console.error(e))
    .finally(() => inflight.delete(p));
  inflight.add(p);
}

svc.addGroup("price").addEndpoint("get", (err, msg) => {
  if (err) return console.error(err);
  track((async () => {
    try {
      if (msg.string() === "") return void msg.respondError(400, "empty symbol");
      await new Promise((r) => setTimeout(r, 50)); // simulated I/O
      msg.respond(JSON.stringify({ symbol: msg.string(), px: 42 }));
    } catch (e) {
      console.error(e);
      msg.respondError(500, "internal error");
    }
  })());
});

let stopping: Promise<void> | undefined;
function shutdown(): Promise<void> {
  return (stopping ??= (async () => {
    await svc.stop(); // stop new requests
    await Promise.all(inflight); // finish and reply
    await nc.drain(); // flush and close
  })());
}
process.once("SIGINT", () => void shutdown());
process.once("SIGTERM", () => void shutdown());
await nc.flush();

// --- demo client (a separate connection, so it outlives the service) ---
const client = await connect({ servers: url });
const ok = await client.request("price.get", "SPX", { timeout: 2000 });
console.log(ServiceError.toServiceError(ok)?.message ?? ok.string());
const bad = await client.request("price.get", "", { timeout: 2000 });
console.log(ServiceError.toServiceError(bad)?.code); // 400

const pending = client.request("price.get", "VIX", { timeout: 2000 });
await client.flush();
await new Promise((r) => setTimeout(r, 10));
process.kill(process.pid, "SIGTERM"); // arrives while the request is in flight
console.log((await pending).string());
await nc.closed();
await client.drain();
```

For a plain queue subscriber use the same pattern with `sub.drain()` in place of `svc.stop()`.

## Browser (WebSocket)

- Server needs a `websocket` listener ([01](01-server-and-security.md#websocket)).
- MUST give `wsconnect` an explicit scheme and port: its default port is 443 (80 for `ws://`), not a NATS port. Use `wss://` outside local development.
- MUST NOT ship shared or privileged credentials to a browser. Issue per-user, subscribe-mostly permissions and set `inboxPrefix` to match.
- `import` from `@nats-io/nats-core`, not `transport-node`.
- In React, create one connection per app, and drain it on teardown; do not connect inside a render.
- Status: `wsconnect` was run from Node 22, and an `esbuild --platform=browser` bundle of core, jetstream and kv builds. Not run in a real browser.

```ts
import { wsconnect } from "@nats-io/nats-core";

export async function watchPrices(url: string, onPrice: (subject: string, px: number) => void) {
  const nc = await wsconnect({ servers: url, maxReconnectAttempts: -1 }); // "wss://nats.example.com:8443"
  const sub = nc.subscribe("prices.>");
  void (async () => {
    for await (const m of sub) {
      try { onPrice(m.subject, m.json<{ px: number }>().px); }
      catch (e) { console.error("bad message", e); }
    }
  })();
  return () => nc.drain(); // call on teardown
}
```

High-rate feeds: keep only the latest value per subject and render on a timer or animation frame, not per message.

## Sources

- https://github.com/nats-io/nats.js
- https://github.com/nats-io/nats.js/blob/main/migration.md
- https://registry.npmjs.org/@nats-io/transport-node
- https://registry.npmjs.org/@nats-io/nats-core
- https://registry.npmjs.org/@nats-io/jetstream
- https://registry.npmjs.org/@nats-io/kv
- https://registry.npmjs.org/@nats-io/services
- https://registry.npmjs.org/nats
- https://registry.npmjs.org/nats.ws
- https://docs.nats.io/running-a-nats-service/configuration/websocket/websocket_conf
