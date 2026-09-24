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

## An entity-type panel is empty

`mc_world_entities_by_type` emits only types currently loaded. A missing series is not the same as a zero-valued series.

```promql
mc_world_entities_by_type{type="zombie"} or vector(0)
```

A server with no loaded entity-containing chunks may emit no by-type series at all. The stable per-world count metrics remain available.

## Metrics look empty immediately after startup

TickScope publishes a main snapshot when it enables, but the entity-by-type collector runs on its separate cadence. Allow at least one `entity-types.interval-ticks` period before comparing the full set of dynamic series.

## TPS is 20 but the server still feels slow

TPS is capped at 20 and cannot show headroom. Inspect `mc_tick_duration_seconds`, especially p95 and p99. A 0.05-second tick consumes the entire tick budget.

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

- port outside 1–65535
- path missing its leading slash
- path ending in a slash or containing a query/fragment
- empty bind address or server ID
- port already occupied
- bind address unavailable on the host

The previous runtime configuration remains active unless both the new bind and rollback fail. A rollback failure disables the plugin rather than leaving a partially configured endpoint.

## Reporting a bug

Use the [bug report form](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml) and include:

- TickScope version
- Paper/Purpur/Folia/Canvas version
- Java version
- whether the server runs in Docker
- relevant TickScope log lines
- the output of `/tickscope status`, excluding any unrelated sensitive information
