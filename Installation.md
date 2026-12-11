# Installation

## Requirements

- Paper 1.18.2 or newer, or a supported modern Folia/Canvas release
- Java 17 or newer

Purpur works because it is Paper-compatible. Spigot, Bukkit, Velocity, and BungeeCord are not supported; see [Compatibility](Troubleshooting#compatibility).

One jar covers every supported version. TickScope is built against the Paper 1.18.2 API and targets Java 17, then is tested on Java 17, 21, and 25.
Minecraft 26.3 and 26.4 are supported; CI compiles and tests against Paper's 26.3 and 26.4 APIs on Java 25, and the plugin has been run on Paper 26.3, Folia 26.3 and Paper's 26.4 builds. Paper 26.4 is still in alpha, so use a stable Paper release for production servers.

## Install the plugin

1. [Download the latest TickScope jar](https://github.com/gzimbric/TickScope/releases/latest).
2. Put `TickScope-*.jar` in the server's `plugins/` directory.
3. Start or restart the server.
4. Confirm the log contains a line similar to:

   ```text
   [TickScope] Serving /metrics on 127.0.0.1:9101 as server="paper" (every 100 ticks, Paper, no auth)
   ```

5. Open `http://127.0.0.1:9101/metrics` from the server host.

A fresh install listens only on loopback and does not require authentication. Configure a token if the endpoint must cross a network you do not fully control.

## Prometheus quick start

```yaml
scrape_configs:
  - job_name: minecraft
    static_configs:
      - targets: ["127.0.0.1:9101"]
```

See [Grafana and Prometheus](Grafana-and-Prometheus) for authenticated scraping and Grafana Alloy remote write.

## Running in Docker

Set `bind-address` to `0.0.0.0` inside the Minecraft container. Docker port publishing connects to the container's network address, not its loopback, so a plugin bound to `127.0.0.1` inside the container cannot be reached through `ports:`.

Restrict exposure on the Docker host instead:

```yaml
services:
  mc:
    ports:
      - "127.0.0.1:9101:9101"
```

Then use this in `plugins/TickScope/config.yml`:

```yaml
bind-address: "0.0.0.0"
```

The combination above makes the endpoint reachable through Docker while publishing it only on the host's loopback interface.

## Upgrading

1. Stop the server.
2. Remove or archive the old TickScope jar.
3. Put the new jar in `plugins/`.
4. Start the server and run `/tickscope status`.

Do not leave two TickScope jars in the plugin directory. Existing configuration files remain compatible across the current releases. The plugin never rewrites an existing `config.yml`, so keys added in later releases (`entity-types.chunks-per-tick`, `entity-types.allowlist`, `exclude-worlds`, `auth-tokens`, `max-connections-per-address`) take their defaults until you add them by hand; the reference file is in the jar and on the [Configuration](Configuration) page.
