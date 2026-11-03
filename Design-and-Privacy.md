# Design and privacy

## Why TickScope exists

Many Minecraft monitoring plugins embed a full application or metrics framework in the game process. TickScope instead reads counters Paper already maintains and writes Prometheus text directly.

The jar has no runtime dependencies, shaded libraries, telemetry client, database, or embedded web framework. It serves the endpoint from a small HTTP/1.1 responder written on a `ServerSocket` rather than the JDK's `com.sun.net.httpserver`, so every connection gets a read timeout and an overall deadline.

## Threading model

Bukkit APIs are not generally thread-safe. On Paper, TickScope performs Bukkit reads in scheduler tasks on the main thread. On Folia, global reads run through the global-region scheduler and player-owned reads run through each player's entity scheduler. Regional TPS and MSPT are sampled only while executing in the player's owning region.

The HTTP thread serializes only the latest snapshot. A scrape never calls Bukkit, waits for the next tick, or blocks the game thread.

## Collection cost

Paper maintains loaded-chunk and player counts per world as counters. TickScope reads them, together with each world's view and simulation distance, every collection interval.

Per-world entity totals, tile-entity totals, and the entity-type breakdown are not counters on every supported version, so they come from a bounded scan of loaded chunks on its own slower cadence: `entity-types.interval-ticks` idle ticks between scans, `entity-types.chunks-per-tick` chunks per tick. The by-type breakdown can be switched off on its own; the totals go with `per-world`.

Both collection paths report their own duration:

- `mc_collection_duration_seconds`
- `mc_entity_collection_duration_seconds`

## Tick timing semantics

Paper exposes its raw per-tick duration array in nanoseconds. TickScope removes unfilled zero slots, sorts the populated values, and calculates avg, min, max, p50, p95, and p99 directly.

These are exact nearest-rank percentiles over Paper's current tick window, not bucket estimates.

Paper servers also get `mc_tick_time_seconds`, a cumulative histogram fed by the end-of-tick event. Every tick lands in one bucket and in the sum, so `histogram_quantile` works over any range and across servers, and the histogram's count is the uncapped tick rate. The window percentiles are exact for one window; the histogram trades that exactness for aggregation.

Folia has multiple independent tick regions, so publishing the global-region scheduler as if it represented the whole server would be misleading. TickScope omits the Paper-only global series and instead summarizes TPS at online-player regions. When the server API provides regional average tick times, TickScope publishes those as regional MSPT. These are explicitly averages rather than percentiles.

## Stable entity labels

TickScope labels entities with the Minecraft registry key instead of the Bukkit enum name. Bukkit renamed several enum constants in 1.20.5, while the registry names remained stable. Using registry keys keeps dashboards compatible across every supported Paper version.

## Event counters and reloads

Login, join, quit, chat, death, command, and kick events, and chunk loads, unloads, and generations per world, are counters rather than sampled gauges, so brief events between collection intervals are not lost. Listeners run at `MONITOR` priority and do not change gameplay. Chat is counted even when another plugin cancelled the event, because chat-formatting plugins cancel and re-send every message; commands and kicks are counted only when they were not cancelled.

Reloading reuses the original event-counter listener, and disabling and re-enabling the plugin keeps the counters too. They therefore remain monotonic for the life of the server process.

## HTTP behavior

- `GET` returns Prometheus exposition.
- `HEAD` returns the same headers without a body.
- Unsupported methods return `405`.
- Paths below the configured metrics path return `404`.
- Failed authentication returns `401` with an empty body, before the path or method is looked at.
- An over-long request line or header line returns `414` or `431`.
- A failure while rendering the exposition returns `500` and is logged at most once a minute.

One acceptor thread hands connections to four daemon worker threads with a queue of eight. Each connection has a 3-second read timeout and a 15-second deadline from the moment it is accepted, and at most `max-connections-per-address` connections per client address (2 by default) are served at once; further ones are closed without a response and counted in `mc_http_connections_rejected_total`. All of it is stopped, and every accepted socket closed, on disable or endpoint reconfiguration. A token change applies in place without restarting the listener. Open file descriptors are counted on the HTTP worker when the body is rendered, never on a tick thread.

## Privacy

TickScope makes no outbound network connections. There is no telemetry, bStats, update check, or automatic upload.

The exported data does not contain player names. Ping is exposed only as mean and maximum values. Metrics do reveal player activity, world-level entity/chunk information, and server settings such as online mode and whether the whitelist is on, so do not expose the endpoint casually.

The endpoint is open by default but bound to loopback. A configured bearer token prevents anonymous reads; it does not encrypt plain HTTP. Use a reverse proxy for TLS.

Potential vulnerabilities should be reported through the project's [private security reporting form](https://github.com/gzimbric/TickScope/security/advisories/new), not a public issue. See the repository [security policy](https://github.com/gzimbric/TickScope/security/policy) for the supported-version and disclosure policy.

## Deliberate omissions

TickScope does not attribute CPU usage to individual plugins. Doing this accurately requires a sampling profiler. Paper already bundles [spark](https://spark.lucko.me/), which is better suited to on-demand profiling.

TickScope does not implement TLS. Certificate formats, trust configuration, and renewal belong at a reverse proxy rather than inside the game process.

TickScope does not perform world-wide entity or tile-entity scans on Folia. Such a scan would cross region ownership boundaries; per-world chunk and player counts, the per-world chunk event counters, and the configuration gauges remain available.
