# NATS server and security

Checked 2026-12-05 against nats-server 2.15.3, nats-py 2.17.0, @nats-io/* 3.5.0. Siblings: [INDEX](INDEX.md), [JetStream concepts](04-jetstream-concepts.md), [Python client](03-python-client.md), [TypeScript](09-typescript.md), [testing and operations](10-testing-and-operations.md).

## Rules

- MUST run 2.15.3 (or maintained 2.14.10). MUST NOT go below 2.14.3 / 2.12.12: advisories 2026-24 (`no_auth_user` bypass) and 2026-28 (remote crash) are fixed there. 2.11 is end of life.
- MUST pin exact versions and image tags. MUST NOT use `nats:latest` or a release candidate.
- MUST run `nats-server -c server.conf -t` in CI. Unknown keys and missing env vars are errors.
- MUST keep the monitoring port private: it has no auth.
- MUST give each service its own user with explicit publish AND subscribe permissions.
- MUST set `store_dir` on persistent storage and set explicit JetStream limits (the default `store_dir` is in the system temp directory).
- MUST NOT expose the cluster port 6222 publicly or keep a default route password.
- MUST NOT provision streams, consumers or buckets from service credentials. Use an admin job.

## Versions

| Item | Version |
|---|---|
| Server stable / previous line | 2.15.3 / 2.14.10 (2.13 was never released) |
| Images | `nats:2.15.3`, `nats:2.15.3-alpine`, `nats:2.15.3-scratch` |
| Helm chart `nats/nats` | 2.15.3 |
| nats-py | 2.17.0 |
| `@nats-io/*` | 3.5.0, Node >= 22 |

| Security fix (advisory numbers are 2026-NN) | Fixed in |
|---|---|
| 16, 17, 18: route auth and subscribe/queue authz bypass | 2.14.0, 2.12.7, 2.11.16 |
| 19: leafnode INFO crash | 2.12.8, 2.11.17 (2.14 status unverified) |
| 22: MQTT protocol injection | 2.14.1, 2.12.9 |
| 23: JWT issuer crash | 2.14.2, 2.12.10 |
| 24, 28: `no_auth_user` bypass, monitoring crash | 2.14.3, 2.12.12 |

Advisories 20, 21 and 25-27 were not checked. Later releases carry security-relevant fixes with no advisory (2.15.1/2.14.8: auth callout `auth_users` bypass, deny filters; 2.15.2: auth callout connection types, leafnode `$MQTT.>` permissions). Stay on the newest patch.

## Install

```bash
V=2.15.3
B=https://github.com/nats-io/nats-server/releases/download/v$V
curl -fsSLO $B/nats-server-v$V-linux-amd64.tar.gz
curl -fsSL  $B/SHA256SUMS | grep 'linux-amd64.tar.gz' | sha256sum -c -
tar -xzf nats-server-v$V-linux-amd64.tar.gz
sudo install nats-server-v$V-linux-amd64/nats-server /usr/local/bin/

nats-server -js -m 8222 -sd ./nats-data     # local development only
```

- Dev/CI without a system install: PyPI `nats-server-bin==2.15.3` ships the binary (third-party packager). PyPI `nats-server` is an empty placeholder: do not use it.
- Kubernetes (from the chart README, not installed here): `helm repo add nats https://nats-io.github.io/k8s/helm/charts/`, then `helm upgrade --install nats nats/nats -f values.yaml` with `config.cluster.enabled: true`, `config.cluster.replicas: 3`, `config.jetstream.enabled: true`, `config.jetstream.fileStore.pvc.size: 10Gi`.

## Production config (single node)

```conf
# file: server.conf
server_name: n1
listen: 0.0.0.0:4222
http: 127.0.0.1:8222            # monitoring has no auth: keep it private
max_payload: 1MB
max_connections: 1000
write_deadline: "10s"
lame_duck_grace_period: "10s"
lame_duck_duration: "30s"

jetstream {
  store_dir: "/data/js"
  max_memory_store: 256MB
  max_file_store: 2GB
}

tls {
  cert_file: "/etc/nats/tls/server.pem"
  key_file: "/etc/nats/tls/server.key"
  ca_file: "/etc/nats/tls/ca.pem"
  timeout: 2
  # verify: true                # require client certificates (mTLS)
}

websocket {                     # delete this block if no browser or WS client needs it
  listen: 0.0.0.0:8443
  tls {
    cert_file: "/etc/nats/tls/server.pem"
    key_file: "/etc/nats/tls/server.key"
  }
  same_origin: false
  allowed_origins: ["https://app.example.com"]
  compression: true
}

accounts {
  SYS: { users: [ { user: sys, password: $SYS_PASSWORD } ] }
  APP: {
    jetstream: { max_memory: 128MB, max_file: 1GB, max_streams: 10, max_consumers: 100 }
    users: [
      # provisioning only (CI / migration job): full access inside APP
      { user: admin, password: $ADMIN_PASSWORD }

      { user: orders_pub, password: $PUB_PASSWORD, permissions: {
          publish:   { allow: ["orders.*.created"] }
          subscribe: { allow: ["_INBOX_orders_pub.>"] }
      } }

      { user: orders_worker, password: $WORKER_PASSWORD, permissions: {
          publish: { allow: [
            "$JS.API.CONSUMER.INFO.ORDERS.workers"
            "$JS.API.CONSUMER.MSG.NEXT.ORDERS.workers"
            "$JS.ACK.ORDERS.workers.>"
            "$JS.ACK.*.*.ORDERS.workers.>"
          ] }
          subscribe: { allow: ["_INBOX_orders_worker.>"] }
      } }

      { user: price_svc, password: $SVC_PASSWORD, permissions: {
          subscribe: { allow: ["price.get.*", "$SRV.>"] }
          publish:   { deny: [">"] }
          allow_responses: { max: 1, expires: "1m" }
      } }

      { user: price_client, password: $CLIENT_PASSWORD, permissions: {
          publish:   { allow: ["price.get.*"] }
          subscribe: { allow: ["_INBOX_price_client.>"] }
      } }

      { user: cfg_reader, password: $KV_PASSWORD, permissions: {
          publish: { allow: [
            "$JS.API.STREAM.INFO.KV_cfg"
            "$JS.API.DIRECT.GET.KV_cfg.>"
            "$JS.API.STREAM.MSG.GET.KV_cfg"
            "$JS.API.CONSUMER.CREATE.KV_cfg"
            "$JS.API.CONSUMER.CREATE.KV_cfg.>"
            "$JS.API.CONSUMER.INFO.KV_cfg.*"
            "$JS.API.CONSUMER.DELETE.KV_cfg.>"
            "$JS.FC.>"
          ] }
          subscribe: { allow: ["_INBOX_cfg_reader.>"] }
      } }
    ]
  }
}
system_account: SYS
```

Config facts:
- `$VAR` expands only when it is a whole value. `nats-route://route:$PW@host` is NOT expanded; `-t` still passes and auth fails at runtime. Put the whole URL in the variable.
- Plaintext passwords log a warning. Prefer NKeys (below) or bcrypt hashes (generation tooling not verified here). Inject secrets from a secret manager, never commit them.
- Once `accounts` exist, every account that uses JetStream needs its own `jetstream` setting, else `err_code=10039`. Exceeding `max_streams` gives `err_code=10027`.
- `websocket` without `tls` needs `no_tls: true`.

## JetStream limits

| Level | Keys | Note |
|---|---|---|
| Server | `max_memory_store`, `max_file_store` | Defaults: 75% of memory; file store up to 1 TB. Pin to the real volume |
| Account | `max_memory`, `max_file`, `max_streams`, `max_consumers` (also `max_ack_pending`, `max_bytes_required`) | |
| Stream | `max_bytes`, `max_age`, `max_msgs`, `discard`, `max_consumers` | MUST set `max_bytes` or `max_age` |
| Server default | `jetstream { limits { default_max_consumers: 1000 } }` | 2.15: 1000 consumers per stream by default (observed on 2.15.3: the next one fails with 10026; a stream's own `max_consumers` raises it), KV watchers count. `-1` = unlimited |
| Server | `jetstream { sync_interval: 2m }` (default) | File data is force-synced every 2 min; `always` syncs every write (slower) |

For data that must survive a node or power loss use 3 nodes and replicas 3 (stream design: [05](05-jetstream-streams-and-publishing.md)).

## Accounts, users, least privilege

Accounts are isolated subject spaces. One account per application or tenant; `system_account` only for monitoring/admin.

Permission traps:
- `publish: []` or `publish: {allow: []}` **allows everything**. Deny all with `{ deny: [">"] }`.
- A user `permissions` block replaces `default_permissions` entirely. Setting only `subscribe` leaves publish unrestricted.
- Responders need `allow_responses`. With `{max: 1}` and two overlapping subscriptions on one connection receiving the same request, both replies are denied.
- Every client MUST set an inbox prefix matching its subscribe permission: Python `inbox_prefix=`, TypeScript `inboxPrefix`. Do not grant `_INBOX.>` to everyone: any holder could read others' replies.
- Python never raises from `publish`/`subscribe` on denial (only `error_cb`), and a denied request is a plain timeout. TypeScript rejects a denied request at once.
- `allow_direct` differs by client: nats-py `create_key_value` defaults to `False` (reads use `STREAM.MSG.GET`), JS-created buckets use `DIRECT.GET`. Allow both.
- Keep both `$JS.ACK` patterns: the second is the v2 subject format that becomes default in 2.16.
- The `orders_worker` user can only consume. A worker that publishes results or dead letters also needs publish permission on those subjects, and an advisory forwarder ([07](07-jetstream-patterns.md), pattern 2) needs its own consumer permissions plus the stream message get and delete API subjects (not tested here).

Test permissions in CI by connecting as each role. Provision with the admin user (also runs against a local `nats-server -js`):

```python
# file: provision_security.py
"""Provision what the permissions above refer to. Run from CI/deploy as admin."""
import asyncio
import os
import ssl

import nats
from nats.js.api import ConsumerConfig, KeyValueConfig, StreamConfig


async def main() -> None:
    opts: dict = {"name": "provision", "connect_timeout": 2}
    if user := os.environ.get("NATS_USER"):
        opts.update(user=user, password=os.environ["NATS_PASSWORD"])
    if ca := os.environ.get("NATS_CA"):
        opts["tls"] = ssl.create_default_context(cafile=ca)
    url = os.environ.get("NATS_URL", "nats://localhost:4222")
    nc = await asyncio.wait_for(nats.connect(url, **opts), 10)
    try:
        js = nc.jetstream()
        replicas = int(os.environ.get("REPLICAS", "1"))
        # add_stream is a no-op for an identical config; use update_stream to change one
        await js.add_stream(StreamConfig(
            name="ORDERS", subjects=["orders.>"], num_replicas=replicas,
            max_bytes=256 * 1024 * 1024, max_age=7 * 24 * 3600, duplicate_window=120))  # seconds
        await js.add_consumer("ORDERS", ConsumerConfig(
            durable_name="workers", ack_wait=30, max_deliver=5, max_ack_pending=1000))
        await js.create_key_value(KeyValueConfig(
            bucket="cfg", history=5, max_bytes=16 * 1024 * 1024, replicas=replicas))
        print("provisioned ORDERS, ORDERS/workers, KV cfg")
    finally:
        await nc.drain()


if __name__ == "__main__":
    asyncio.run(main())
```

Service connection under these permissions (fragment):

```python
nc = await asyncio.wait_for(nats.connect(
    "tls://nats.internal:4222", tls=ssl.create_default_context(cafile="ca.pem"),
    user="orders_worker", password=os.environ["WORKER_PASSWORD"],
    inbox_prefix="_INBOX_orders_worker", name="orders-worker",
    max_reconnect_attempts=-1, error_cb=on_error), 15)   # full recipe: 03
sub = await nc.jetstream().pull_subscribe_bind(consumer="workers", stream="ORDERS")
```

## TLS

Development CA. Python 3.13 rejects a CA without `keyUsage`. Use your real PKI in production.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout ca.key -out ca.pem \
  -subj "/CN=dev-ca" -addext "keyUsage=critical,keyCertSign,cRLSign"
# server certificate: SAN must contain every name or IP clients use
openssl req -newkey rsa:2048 -nodes -keyout server.key -out server.csr -subj "/CN=localhost"
printf 'subjectAltName=DNS:localhost,IP:127.0.0.1\nextendedKeyUsage=serverAuth\n' > server.ext
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 365 \
  -extfile server.ext -out server.pem
# client certificate (mTLS only)
openssl req -newkey rsa:2048 -nodes -keyout client.key -out client.csr -subj "/CN=client"
printf 'extendedKeyUsage=clientAuth\n' > client.ext
openssl x509 -req -in client.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 365 \
  -extfile client.ext -out client.pem
```

- MUST verify the server certificate. MUST NOT disable hostname checks. nats-py may log `returning true from eof_received() has no effect when using ssl`; it was harmless in local runs.
- mTLS: set `verify: true` in `tls`; clients then need a cert and key. Mapping certificates to users (`verify_and_map`) and `handshake_first` are not covered (unverified).

## NKeys

The server stores only the public key (`U...`); the client signs a server nonce with the seed (`SU...`). The seed is a secret.

```conf
tls { cert_file: "server.pem", key_file: "server.key", ca_file: "ca.pem", verify: true }
authorization { users: [ { nkey: UBNW7LQA4ZWZEJZQJ4SNDSQCB6W2BNJFKSTGI4K3NYULDXKR5OGMXQHA } ] }
```

Replace the sample public key. Inside `accounts`, use `{ nkey: U..., permissions: {...} }` in place of user/password. Generate a pair with `createUser()` from `@nats-io/nkeys` (`getPublicKey()` for the server config, `getSeed()` for the secret store).

Clients (`pip install "nats-py[nkeys]"`):

```python
ctx = ssl.create_default_context(cafile="ca.pem")
ctx.load_cert_chain("client.pem", "client.key")           # only for mTLS
nc = await nats.connect("tls://localhost:4222", tls=ctx, nkeys_seed="user.nk")  # or nkeys_seed_str=
```
```ts
import { connect, nkeyAuthenticator } from "@nats-io/transport-node";
const nc = await connect({ servers: "localhost:4222",
  authenticator: nkeyAuthenticator(new TextEncoder().encode(seed)),
  tls: { caFile: "ca.pem", certFile: "client.pem", keyFile: "client.key" } });
```

JWT/operator mode and auth callout exist for decentralised or external auth; they are not covered or verified here.

## WebSocket

- TLS is required unless `no_tls: true` (local only).
- `allowed_origins` rejects other browser origins with 403 but **accepts requests with no Origin header**. It is not authentication.
- Browser credentials are visible to the user: issue a per-user, narrowly permitted identity.
- Python needs `nats-py[aiohttp]`; without it the ImportError only reaches `error_cb` and connect keeps retrying.

```conf
# file: ws-dev.conf
listen: 127.0.0.1:4222
jetstream { store_dir: "./nats-ws-dev" }
websocket { listen: "127.0.0.1:8080", no_tls: true }
```

## Three-node cluster

One file for all nodes; set `SERVER_NAME`, `ROUTE_1..3` (whole `nats-route://route:PASSWORD@host:6222` URLs) and passwords per node.

```conf
# file: cluster.conf
server_name: $SERVER_NAME            # unique per node
listen: 0.0.0.0:4222
http: 127.0.0.1:8222
jetstream { store_dir: "/data/js", max_memory_store: 256MB, max_file_store: 1GB }
cluster {
  name: C1                           # same on all nodes
  listen: 0.0.0.0:6222
  routes: [ $ROUTE_1, $ROUTE_2, $ROUTE_3 ]
  authorization { user: route, password: $ROUTE_PASSWORD }
}
accounts {
  SYS: { users: [ { user: sys, password: $SYS_PASSWORD } ] }
  APP: { jetstream: enabled, users: [ { user: app, password: $APP_PASSWORD } ] }
}
system_account: SYS
```

Add the client `tls` block and the permissions above for production. Encrypt routes when the network is not private (every node cert needs `extendedKeyUsage=serverAuth,clientAuth`):

```conf
cluster { tls { cert_file: "node.pem", key_file: "node.key", ca_file: "ca.pem" } }
```

(Merge `tls` into the existing `cluster` block; run locally with `no_advertise`.) Behind a load balancer or NAT, clients learn node addresses from the server: set `cluster { no_advertise: true }` or a per-node `client_advertise: "host:port"`.

| Quorum behaviour | 1 of 3 down | 2 of 3 down (survivor) |
|---|---|---|
| JetStream publish (R3) | works | `NoStreamResponseError` |
| `/healthz` and `?js-meta-only=true` | 200 | 503 |
| `/healthz?js-enabled-only=true`, `?js-server-only=true` | 200 | **200** |

- MUST use an odd number of JetStream nodes (3 or 5) on separate failure domains, and R3 for important streams.
- MUST give clients all node URLs.

## Monitoring

Enabled only with `http`/`-m`. Endpoints: `/healthz /varz /connz /subsz /routez /gatewayz /leafz /accountz /accstatz /jsz /ipqueuesz /stacksz`. Watch `slow_consumers` and `slow_consumer_stats` in `/varz`. Use `/healthz?js-server-only=true` for "process is up" probes and plain `/healthz` for readiness; the `js-enabled-only` variant hides quorum loss. Details: [10](10-testing-and-operations.md).

Limits: `max_payload` 1 MiB (above 8 MB warns; must be <= `max_pending`, 64 MiB), `write_deadline` 10 s, ping every 2 min with `ping_max` 2, `max_connections` 65536. A client that cannot keep up is disconnected as a slow consumer.

## Upgrades

- To 2.15: upgrade from 2.14.7 or later. Finish all nodes before scaling or moving streams (these stall in a mixed cluster).
- 2.15 default of 1000 consumers per stream: existing consumers stay, new ones above it fail.
- Downgrade from 2.15 only to 2.14.7 or later, and remove `default_max_consumers` first.
- 2.16 makes the v2 `$JS.ACK` / `$JS.FC` subjects default: update permissions and imports/exports that name the v1 form beforehand.
- Coming from 2.11 or earlier: 2.12 made JetStream API validation strict (`jetstream { strict: false }` is a temporary escape). Do not jump 2.12 or earlier straight to 2.15 without reading the upgrade guide.
- Rolling restart (documented, not executed here): non-leaders first, meta leader last; `kill -SIGUSR2 <pid>` (or `nats-server --signal ldm=<pid|pidfile>`) for lame duck, restart, wait until its replicas are current, then the next node. Lame duck defaults: grace 10 s, duration 2 min.
- Check a config reload with `nats-server -c new.conf -t`; `--test_reload` (2.15.3, exit 3 = restart needed) is documented, not run here.

## Docker / Compose

The image's default config opens 4222 and 8222, has **no JetStream**, and contains a cluster block with the **public route password `ruser`/`T0pS3cr3t`**. MUST supply your own config (passing flags or `-c` replaces the default). The Compose file below passes `docker compose config`; containers were not run.

```yaml
# file: compose.yaml
services:
  nats:
    image: nats:2.15.3-alpine
    command: ["-c", "/etc/nats/server.conf"]
    restart: unless-stopped
    stop_signal: SIGUSR2          # lame duck mode
    stop_grace_period: 60s
    ports:
      - "4222:4222"
      - "8443:8443"               # 8222 and 6222 are deliberately not published
    env_file: nats.env            # the seven *_PASSWORD variables; never commit it
    volumes:
      - ./server.conf:/etc/nats/server.conf:ro
      - ./tls:/etc/nats/tls:ro
      - nats-data:/data
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1:8222/healthz"]
      interval: 10s
      timeout: 3s
      retries: 5
volumes:
  nats-data:
```

## Sources

- https://github.com/nats-io/nats-server/releases/tag/v2.15.3
- https://github.com/nats-io/nats-server/releases/tag/v2.15.0
- https://nats.io/download/
- https://advisories.nats.io/
- https://advisories.nats.io/CVE/secnote-2026-16.txt (and -17, -18, -19, -22, -23, -24, -28)
- https://docs.nats.io/release-notes/upgrade-to-2.15
- https://docs.nats.io/release-notes/whats_new/whats_new_212
- https://docs.nats.io/reference/config/jetstream/
- https://docs.nats.io/running-a-nats-service/configuration/securing_nats/auth_intro/nkey_auth
- https://docs.nats.io/running-a-nats-service/configuration/websocket/websocket_conf
- https://docs.nats.io/running-a-nats-service/nats_admin/upgrading_cluster
- https://github.com/nats-io/nats-server (source: server/const.go, server/opts.go)
- https://github.com/nats-io/k8s
- https://github.com/nats-io/nats-docker
- https://github.com/docker-library/official-images/blob/master/library/nats
