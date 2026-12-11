# Development and releases

## Building

Clone the source and run:

```bash
mvn clean verify
```

The jar is written to `target/TickScope-<version>.jar`.

Any JDK 17 or newer can build the project. Maven compiles with `--release 17`, and CI builds and tests on Java 17, 21, and 25.
CI also compiles and tests against Paper's newest stable API and the newest build of the next Minecraft version, currently 26.3 and 26.4, on Java 25.

`paper-api` is a `provided` dependency. Paper supplies it at runtime, so it is not bundled in the release jar. JUnit is test-only.

## Test coverage

The unit suite, 110 tests as of 2.1.1, covers:

- tick-window summarization, nearest-rank percentiles, unfilled tick slots, and the tick histogram
- the exposition format: label escaping, build information, family contiguity, and the pinned set of metric families
- the HTTP server on real sockets: authentication, request limits, deadlines, stalled and dripping clients, the per-address cap, token rotation, and shutdown
- the plugin lifecycle through `JavaPlugin.init`: enable, disable, re-enable, reload, rollback, and `/tickscope status`
- the Folia player sampler, the bounded world scan and its cooldown, settings validation, collection health, and event counting

The unit suite and CI build do not start a Minecraft server. Paper, Folia, and Canvas runtime
compatibility should be verified separately when changing platform API calls.

## Branches

- `main` contains the current release line.
- `dev` and `nextgen` retain historical development work; 2.0 was merged from `nextgen` into `main`.

New release work should branch from current `main`, which includes the 2.0 schema and 1.5 fixes.

## Releases

| Version | Paper | Highlights |
|---|---|---|
| [v2.1.1](https://github.com/gzimbric/TickScope/releases/tag/v2.1.1) | 1.18.2–26.4 | Fixes a same-port reload failure on Linux, unbounded per-world chunk counters, silently ignored configuration keys and token values in log messages; adds Minecraft 26.4. |
| [v2.1.0](https://github.com/gzimbric/TickScope/releases/tag/v2.1.0) | 1.18.2–26.3 | Tick-time histogram, chunk event counters, memory and buffer pools, file descriptors, server configuration gauges, command and kick counters, token rotation, a configurable connection cap, and fixes for re-enable, Folia reload, startup placeholders, cancelled chat, and the HTTP server. |
| [v2.0.1](https://github.com/gzimbric/TickScope/releases/tag/v2.0.1) | 1.18.2–26.3 | Adds 26.3 compatibility listings and a Paper 26.3 API job; Paper 26.3 server builds are alpha and have not had a live runtime smoke test. |
| [v2.0.0](https://github.com/gzimbric/TickScope/releases/tag/v2.0.0) | 1.18.2+ | Base-unit metrics, bounded world scans, cached scrapes, and Hangar publishing. |
| [v1.5.0](https://github.com/gzimbric/TickScope/releases/tag/v1.5.0) | 1.18.2+ | Collection health, alert rules, filters, and Folia sampling fixes. |
| [v1.4.0](https://github.com/gzimbric/TickScope/releases/tag/v1.4.0) | 1.18.2+ | Metrics endpoint rewritten onto its own socket with request deadlines, expensive world readings moved to the scan cadence, and unavailable readings omitted rather than reported as zero. |
| [v1.3.0](https://github.com/gzimbric/TickScope/releases/tag/v1.3.0) | 1.18.2+ | Folia and Canvas support with player-located regional TPS and MSPT, plus verifiable release checksums. |
| [v1.2.2](https://github.com/gzimbric/TickScope/releases/tag/v1.2.2) | 1.18.2+ | Modernized login event collection and least-privilege build workflow permissions. |
| [v1.2.1](https://github.com/gzimbric/TickScope/releases/tag/v1.2.1) | 1.18.2+ | Failure-safe reload, safe defaults, HTTP hardening, build info, entity scan timing, tests. |
| [v1.2.0](https://github.com/gzimbric/TickScope/releases/tag/v1.2.0) | 1.18.2+ | Backport to Java 17/Paper 1.18.2 and optional bearer authentication. |
| [v1.1.0](https://github.com/gzimbric/TickScope/releases/tag/v1.1.0) | 26.2+ | First public release. |

Release jars are available from [GitHub](https://github.com/gzimbric/TickScope/releases/latest), [Modrinth](https://modrinth.com/plugin/tickscope), and [Hangar](https://hangar.papermc.io/gzimbric/TickScope).

## Release automation

Pushing a semantic version tag such as `v2.0.1` starts the release workflow. The tag must exactly match the version in `pom.xml`.

The workflow:

1. checks out release tooling from `main` and the source from the tag, so a tag cut before a script existed can still be published (tags older than v1.4.0 pin no archive timestamp and are refused by the build step);
2. refuses to continue unless the tagged commit is contained in `origin/main`;
3. builds and runs the test suite on Java 17;
4. creates the GitHub release with the jar and a SHA-256 checksum;
5. publishes the same jar and release notes to Modrinth and Hangar;
6. verifies existing published jar hashes on retries; and
7. synchronizes the Modrinth and Hangar project pages.

Release notes come from `CHANGELOG.md` on `main` rather than from the tag. A note corrected after publication reaches the GitHub release and Modrinth on a rerun; Hangar's version description is written once, when the version is created. The predecessor used for the "full changelog" link and the featured/latest flags both follow tag ancestry and semantic version order, not publication order, so a 1.x maintenance release published after 2.0 does not displace it.

Builds are reproducible: `project.build.outputTimestamp` in `pom.xml` pins archive entry timestamps, so rebuilding a tag reproduces the published jar byte for byte and a download can be checked against its `.sha256`. Reproduce with **Java 17**, the version the release workflow uses — a different JDK compiles to different bytes and will not match the published checksum. Publishing retries compare digests and stop rather than replacing a published jar with different bytes.

The repository secrets `RELEASE_TOKEN`, `MODRINTH_TOKEN`, and `HANGAR_API_TOKEN` authenticate the three publishing destinations. The Hangar key needs `create_version` and `edit_page` permissions. A failed run can be retried from **Actions → release → Run workflow** with the existing tag; each destination verifies or reuses an existing version, and a GitHub asset that is already published is left in place rather than replaced. Push one release tag at a time: the release and Modrinth-sync workflows share a queue that keeps only the newest waiting run.

Before tagging, update `pom.xml` (including `project.build.outputTimestamp`), user-facing release notes in `CHANGELOG.md`, compatibility data when necessary, the pinned release links in `.github/hangar-description.md` (the release workflow checks them when publishing the newest release), the Paper API versions in the `paper-api` job of `build.yml` when Paper moves them, the promtool version and its checksum in the same file, and the release table above. Push the main branch and wait for CI before pushing the tag.

## Project support

- [Bug reports](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml)
- [Feature requests](https://github.com/gzimbric/TickScope/issues/new?template=feature_request.yml)
- [Questions and PromQL help](https://github.com/gzimbric/TickScope/discussions)

Feature requests should describe the operational question or problem being investigated, not only the desired metric name.

## License

TickScope is GPL-3.0-or-later. See the [LICENSE](https://github.com/gzimbric/TickScope/blob/main/LICENSE).

Paper API is GPL-3.0. TickScope does not incorporate source from other monitoring plugins. The project acknowledges [UnifiedMetrics](https://github.com/Cubxity/UnifiedMetrics), [mineGrafana](https://github.com/seraphicness/mineGrafana), and Prometheus [client_java](https://github.com/prometheus/client_java) for ecosystem conventions and comparison.

Copyright 2026 Gabe Zimbric.
