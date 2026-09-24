# Configuration

TickScope creates `plugins/TickScope/config.yml` on first start.

```yaml
server-id: "paper"
bind-address: "127.0.0.1"
port: 9101
path: "/metrics"

auth-token: ""

collection-interval-ticks: 100
per-world: true

entity-types:
  enabled: true
  interval-ticks: 600
  chunks-per-tick: 32

exclude-worlds: []
```

## Settings

| Setting | Default | Description |
|---|---:|---|
| `server-id` | `paper` | Value of the `server` label on every metric. Use a unique value for each server. |
| `bind-address` | `127.0.0.1` | Network address on which the HTTP endpoint listens. |
| `port` | `9101` | HTTP port, from 1 through 65535. |
| `path` | `/metrics` | Absolute endpoint path without a trailing slash, query, or fragment. |
| `auth-token` | empty | Bearer token required on every request. Empty disables authentication. |
| `collection-interval-ticks` | `100` | Main collection interval. Values below 20 are clamped to 20. |
| `per-world` | `true` | Emit per-world entity, tile entity, chunk, and player metrics. |
| `entity-types.enabled` | `true` | Emit entity counts broken down by registry type on Paper. This collector is always disabled on Folia. |
| `entity-types.interval-ticks` | `600` | Entity scan interval. Values below 100 are clamped to 100. |
| `entity-types.chunks-per-tick` | `32` | Maximum loaded chunks inspected per Paper tick during a world scan; valid range 1–1,000. |
| `entity-types.allowlist` | empty | Registry names exported in the entity-type breakdown; empty includes all types. |
| `exclude-worlds` | empty | Exact world names omitted from per-world metrics and scans. |

Minecraft normally runs at 20 ticks per second, so 100 ticks is approximately 5 seconds and 600 ticks is approximately 30 seconds.

If logs also go to Loki, making `server-id` equal to the Loki `host` label makes cross-navigation in Grafana straightforward.

## Bearer authentication

Set a non-empty token:

```yaml
auth-token: "replace-with-a-long-random-token"
```

Prometheus configuration:

```yaml
scrape_configs:
  - job_name: minecraft
    authorization:
      credentials: "replace-with-a-long-random-token"
    static_configs:
      - targets: ["10.0.0.5:9101"]
```

Requests without the correct `Authorization: Bearer <token>` header receive `401` with an empty body. TickScope compares the token in constant time.

Authentication is not encryption. The endpoint uses plain HTTP, so place a TLS-terminating reverse proxy in front when the token crosses an untrusted network.

## Commands

| Command | Permission | Description |
|---|---|---|
| `/tickscope status` | `tickscope.admin` | Show version, platform, endpoint, intervals, auth state, tick metrics, players, worlds, and collection cost. |
| `/tickscope reload` | `tickscope.admin` | Validate and apply the current configuration. |

The command alias is `/ts`. Commands work from the console and over RCON. The permission defaults to server operators.

Reloads preserve the process-lifetime event counters and do not register duplicate listeners. Invalid configuration is rejected. If a new address or port cannot be bound, TickScope restores the previous working endpoint and reports the failure.

World totals now update when a bounded scan finishes. A large scan can span multiple ticks, and
chunks that change during it make the totals approximate. The previous complete sample remains
visible until then. The HTTP endpoint limits simultaneous connections per address; keep network
listeners behind a firewall or rate-limiting proxy.
