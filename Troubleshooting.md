# Troubleshooting

## The endpoint is unreachable

1. Run `/tickscope status` and confirm the active address, port, and path.
2. Check the startup log for `Serving /metrics on ...`.
3. Test locally on the Minecraft host:

   ```bash
   curl -v http://127.0.0.1:9101/metrics
   ```

4. If Minecraft runs in Docker, set the plugin bind address to `0.0.0.0` and restrict the host-side published port:

   ```yaml
   ports:
     - "127.0.0.1:9101:9101"
   ```

5. If authentication is enabled, send `Authorization: Bearer <token>`.
6. Check that another process is not already using the configured port.

Invalid configuration is rejected on reload. If a new endpoint cannot bind, TickScope restores the previous endpoint and writes the reason to the server log.

## Docker publishes the port but returns no data

Binding to `127.0.0.1` inside a container is the usual cause. Docker's port forward connects to the container's network address, not its loopback interface. Use `0.0.0.0` inside the container and restrict the publish address on the host.

## Scrapes fail intermittently behind a reverse proxy

Several scrapers that reach TickScope through one reverse proxy or NAT share one client address, and TickScope serves at most `max-connections-per-address` connections per address at once, 2 by default. A connection over the limit is closed without a response, and `mc_http_connections_rejected_total{reason="per_address"}` counts the refusals. Raise the limit, up to 12, or give each scraper its own address. A rising `reason="saturated"` count means stalled clients held every worker and queue slot; the per-connection deadline frees them within 15 seconds.

## An entity-type panel is empty

`mc_world_entities_by_type` emits only types currently loaded. A missing series is not the same as a zero-valued series.

```promql
mc_world_entities_by_type{type="zombie"} or vector(0)
```

A server with no loaded entity-containing chunks may emit no by-type series at all. The stable per-world count metrics remain available.

## An entity-type allowlist exports nothing

Allowlist entries are matched as lowercase registry keys without a namespace. `Zombie`, `minecraft:zombie`, and `zombie` all mean the same entity, and an entry that cannot be a registry name, such as one containing a space, rejects the reload with a warning naming the entry. Releases before 2.1.0 accepted the first two forms silently and matched nothing; upgrade, or write the lowercase key.

## Metrics look empty immediately after startup

TickScope publishes a main snapshot when it enables, but the entity-by-type collector runs on its separate cadence. The first world scan starts two seconds after the plugin enables and later ones follow `entity-types.interval-ticks`, so allow a few seconds plus the scan itself before comparing the full set of dynamic series. `mc_tick_duration_seconds` is absent until Paper's five-second tick window holds samples, and `mc_tick_time_seconds` until the first tick has ended; `mc_tick_samples` says how many ticks the window holds.

## TPS is 20 but the server still feels slow

The server does not tick faster than its target rate, so TPS sits at about 20 on a healthy server and cannot show headroom. Inspect `mc_tick_duration_seconds`, especially p95 and p99. A 0.05-second tick consumes the entire tick budget.

On Folia/Canvas, inspect `mc_folia_region_tick_duration_seconds` for the affected player-active region instead. It is an average regional tick time, not a global percentile.

Use the server's bundled spark profiler when metrics show lag but do not reveal the responsible plugin or code path.

## Compatibility

| Platform | Supported | Notes |
|---|---|---|
| Paper 1.18.2+ | Yes | Primary supported platform. |
| Purpur | Yes | Paper-compatible. |
| Spigot/Bukkit | No | Missing Paper tick times and O(1) world counters. |
| Folia | Yes | Uses regional schedulers; global Paper tick series are replaced by player-active regional TPS. |
| Canvas | Yes | Folia-compatible; regional average MSPT is available on supported releases. |
| Velocity/BungeeCord | No | TickScope is a backend game-server plugin. |

For a proxy network, install TickScope on each backend and give each instance a unique `server-id`.

## Folia regional metrics are missing

Regional metrics are sampled at online-player locations. They are absent when nobody is online. `mc_folia_region_tick_duration_seconds` is also absent on Folia-compatible builds that do not expose the regional average-tick-time API; regional TPS and the other platform-safe metrics remain available.

## A reload failed

Check the warning immediately following the command. Common causes are:

- malformed YAML or a missing `config.yml`
- a value of the wrong type, such as a quoted number (`port: "9101"`) or a quoted boolean
- port outside 1–65535
- path missing its leading slash, starting with `//`, or containing `%`
- path ending in a slash or containing a query/fragment
- empty bind address or server ID
- an `auth-token` of only spaces, an empty entry in `auth-tokens`, or more than 8 tokens in total
- `entity-types.chunks-per-tick` outside 1–1,000 or `max-connections-per-address` outside 1–12
- `exclude-worlds`, `entity-types.allowlist`, or `auth-tokens` not written as a YAML list of strings
- an allowlist entry that cannot be a registry name
- port already occupied
- bind address unavailable on the host

The warning names the offending key.

The previous runtime configuration remains active unless both the new bind and rollback fail. A rollback failure disables the plugin rather than leaving a partially configured endpoint.

## Reporting a bug

Use the [bug report form](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml) and include:

- TickScope version
- Paper/Purpur/Folia/Canvas version
- Java version
- whether the server runs in Docker
- relevant TickScope log lines
- the output of `/tickscope status`, excluding any unrelated sensitive information
