# Configuration

TickScope creates `plugins/TickScope/config.yml` on first start.

```yaml
server-id: "paper"
bind-address: "127.0.0.1"
port: 9101
path: "/metrics"

auth-token: ""
auth-tokens: []
max-connections-per-address: 2

collection-interval-ticks: 100
per-world: true

entity-types:
  enabled: true
  interval-ticks: 600
  chunks-per-tick: 32
  allowlist: []

exclude-worlds: []
```

## Settings

| Setting | Default | Description |
|---|---:|---|
| `server-id` | `paper` | Value of the `server` label on every metric. Use a unique value for each server. |
| `bind-address` | `127.0.0.1` | Network address on which the HTTP endpoint listens. An IPv6 literal may be written with or without brackets. |
| `port` | `9101` | HTTP port, from 1 through 65535. |
| `path` | `/metrics` | Absolute endpoint path without a trailing slash, query, or fragment. Must not start with `//` or contain `%`. |
| `auth-token` | empty | Bearer token required on every request. Empty disables authentication; a token of only spaces is rejected. |
| `auth-tokens` | empty | Further tokens accepted beside `auth-token`, up to 8 in total, so a token can be rotated without a failed scrape in between. Token changes apply in place without restarting the listener. |
| `max-connections-per-address` | `2` | Connections served at the same time per client address, from 1 through 12; further ones are closed without a response. Raise it when several scrapers share a reverse proxy or NAT address. |
| `collection-interval-ticks` | `100` | Main collection interval. Values below 20 are raised to 20 and values above 72,000 (one hour) are lowered to it, with a warning in the log. |
| `per-world` | `true` | Emit the per-world series: entities, tile entities, loaded chunks, players, view and simulation distance, and the chunk load, unload and generation counters. The entity-type breakdown has its own switch, `entity-types.enabled`. |
| `entity-types.enabled` | `true` | Emit entity counts broken down by registry type on Paper. This collector is always disabled on Folia. |
| `entity-types.interval-ticks` | `600` | Idle ticks between the end of one world scan and the start of the next. A scan takes about one tick per `chunks-per-tick` loaded chunks, so the time between two samples is the sum. Values below 100 are raised to 100 and values above 1,728,000 (one day) are lowered to it. |
| `entity-types.chunks-per-tick` | `32` | Maximum loaded chunks inspected per Paper tick during a world scan; valid range 1–1,000. |
| `entity-types.allowlist` | empty | Registry names exported in the entity-type breakdown, such as `zombie` or `item_frame`; `Zombie` and `minecraft:zombie` are accepted and mean the same. Empty includes all types. |
| `exclude-worlds` | empty | Exact world names omitted from per-world metrics and scans. |

Minecraft normally runs at 20 ticks per second, so 100 ticks is approximately 5 seconds and 600 ticks is approximately 30 seconds.

The file has to mean what it says. A value of the wrong type, `entity-types` written as anything but a section, or a top-level key set twice (YAML would silently keep the last one) rejects the file, and `/tickscope reload` then keeps the running configuration. A key TickScope does not know, such as a misspelt `auth_token` or a setting indented under the wrong section, is ignored with a warning in the log that names it. Messages about a rejected file never repeat a token.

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

### Rotating a token

Add the new token to `auth-tokens`, run `/tickscope reload`, switch the scraper to the new token, then remove the old one from `auth-token` and reload again. Every token in `auth-token` and `auth-tokens` is accepted while both are listed, so no scrape fails in between, and a reload that changes only tokens keeps the listener open. `/tickscope status` reports how many tokens are accepted, never their values.

```yaml
auth-token: "old-token"
auth-tokens: ["new-token"]
```

Authentication is not encryption. The endpoint uses plain HTTP, so place a TLS-terminating reverse proxy in front when the token crosses an untrusted network.

## Commands

| Command | Permission | Description |
|---|---|---|
| `/tickscope status` | `tickscope.admin` | Show version, platform, endpoint, intervals, auth state with the number of accepted tokens, tick metrics, players, worlds, and collection cost. |
| `/tickscope reload` | `tickscope.admin` | Validate and apply the current configuration. |

The command alias is `/ts`. Commands work from the console and over RCON. The permission defaults to server operators.

Reloads preserve the process-lifetime event counters and do not register duplicate listeners. The configuration file is read and validated before any runtime state is touched, and invalid configuration is rejected. If a new address or port cannot be bound, TickScope restores the previous working endpoint and reports the failure. A reload that changes only tokens keeps the listener open. The published snapshot stays in place until the first collection under the new configuration, unless `server-id` changed. A reload replaces the collection-health readings: `mc_collection_last_success_timestamp_seconds` returns to 0 for each stage until it next succeeds, and `mc_collection_failures_total` restarts at 0.

World totals update when a bounded scan finishes. A large scan can span multiple ticks, and
chunks that change during it make the totals approximate. The previous complete sample remains
visible until then. The HTTP endpoint serves at most `max-connections-per-address` connections per
client address at once, 2 by default, and several scrapers behind one reverse proxy or NAT share
an address; keep network listeners behind a firewall or rate-limiting proxy.
