# Design and privacy

## Why TickScope exists

Many Minecraft monitoring plugins embed a full application or metrics framework in the game process. TickScope instead reads counters Paper already maintains and writes Prometheus text directly.

The jar has no runtime dependencies, shaded libraries, telemetry client, database, or embedded web framework. It uses the JDK's built-in HTTP server.

## Threading model

Bukkit APIs are not generally thread-safe. On Paper, TickScope performs Bukkit reads in scheduler tasks on the main thread. On Folia, global reads run through the global-region scheduler and player-owned reads run through each player's entity scheduler. Regional TPS and MSPT are sampled only while executing in the player's owning region.

The HTTP thread serializes only the latest snapshot. A scrape never calls Bukkit, waits for the next tick, or blocks the game thread.

## Collection cost

Paper maintains the per-world entity, tile-entity, loaded-chunk, and player counts as counters. Reading them does not require a world scan.

Entity counts broken down by type are the deliberate exception. TickScope walks the loaded entity list on its own slower cadence. It can be disabled independently.

Both collection paths report their own duration:

- `mc_collection_duration_seconds`
- `mc_entity_collection_duration_seconds`

## Tick timing semantics

Paper exposes its raw per-tick duration array in nanoseconds. TickScope removes unfilled zero slots, sorts the populated values, and calculates avg, min, max, p50, p95, and p99 directly.

These are exact nearest-rank percentiles over Paper's current tick window, not bucket estimates.

Folia has multiple independent tick regions, so publishing the global-region scheduler as if it represented the whole server would be misleading. TickScope omits the Paper-only global series and instead summarizes TPS at online-player regions. When the server API provides regional average tick times, TickScope publishes those as regional MSPT. These are explicitly averages rather than percentiles.

## Stable entity labels

TickScope labels entities with the Minecraft registry key instead of the Bukkit enum name. Bukkit renamed several enum constants in 1.20.5, while the registry names remained stable. Using registry keys keeps dashboards compatible across every supported Paper version.

## Event counters and reloads

Login, join, quit, chat, and death events are counters rather than sampled gauges, so brief events between collection intervals are not lost. Listeners run at `MONITOR` priority and do not change gameplay.

Reloading reuses the original event-counter listener. Counters therefore remain monotonic for the life of the server process.

## HTTP behavior

- `GET` returns Prometheus exposition.
- `HEAD` returns the same headers without a body.
- Unsupported methods return `405`.
- Paths below the configured metrics path return `404`.
- Failed authentication returns `401` with an empty body.

One daemon executor services requests. It is explicitly shut down during plugin disable or endpoint reconfiguration.

## Privacy

TickScope makes no outbound network connections. There is no telemetry, bStats, update check, or automatic upload.

The exported data does not contain player names. Ping is exposed only as mean and maximum values. Metrics do reveal player activity and world-level entity/chunk information, so do not expose the endpoint casually.

The endpoint is open by default but bound to loopback. A configured bearer token prevents anonymous reads; it does not encrypt plain HTTP. Use a reverse proxy for TLS.

Potential vulnerabilities should be reported through the project's [private security reporting form](https://github.com/gzimbric/TickScope/security/advisories/new), not a public issue. See the repository [security policy](https://github.com/gzimbric/TickScope/security/policy) for the supported-version and disclosure policy.

## Deliberate omissions

TickScope does not attribute CPU usage to individual plugins. Doing this accurately requires a sampling profiler. Paper already bundles [spark](https://spark.lucko.me/), which is better suited to on-demand profiling.

TickScope does not implement TLS. Certificate formats, trust configuration, and renewal belong at a reverse proxy rather than inside the game process.

TickScope does not perform world-wide entity-by-type scans on Folia. Such a scan would cross region ownership boundaries; stable per-world counters remain available.
