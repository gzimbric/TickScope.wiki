# Development and releases

## Building

Clone the source and run:

```bash
mvn clean verify
```

The jar is written to `target/TickScope-<version>.jar`.

Any JDK 17 or newer can build the project. Maven compiles with `--release 17`, and CI builds and tests on Java 17, 21, and 25.

`paper-api` is a `provided` dependency. Paper supplies it at runtime, so it is not bundled in the release jar. JUnit is test-only.

## Test coverage

The unit suite covers:

- tick-window summarization and nearest-rank percentiles
- unfilled tick slots
- Prometheus label escaping and build information
- snapshot defensive copying
- open and bearer-authenticated requests

Releases are also smoke-tested on the oldest and newest supported Paper versions and on supported Folia/Canvas builds.

## Releases

| Version | Paper | Highlights |
|---|---|---|
| [v1.4.0](https://github.com/gzimbric/TickScope/releases/tag/v1.4.0) | 1.18.2+ | Metrics endpoint rewritten onto its own socket with request deadlines, expensive world readings moved to the scan cadence, and unavailable readings omitted rather than reported as zero. |
| [v1.3.0](https://github.com/gzimbric/TickScope/releases/tag/v1.3.0) | 1.18.2+ | Folia and Canvas support with player-located regional TPS and MSPT, plus verifiable release checksums. |
| [v1.2.2](https://github.com/gzimbric/TickScope/releases/tag/v1.2.2) | 1.18.2+ | Modernized login event collection and least-privilege build workflow permissions. |
| [v1.2.1](https://github.com/gzimbric/TickScope/releases/tag/v1.2.1) | 1.18.2+ | Failure-safe reload, safe defaults, HTTP hardening, build info, entity scan timing, tests. |
| [v1.2.0](https://github.com/gzimbric/TickScope/releases/tag/v1.2.0) | 1.18.2+ | Backport to Java 17/Paper 1.18.2 and optional bearer authentication. |
| [v1.1.0](https://github.com/gzimbric/TickScope/releases/tag/v1.1.0) | 26.2+ | First public release. |

Release jars are available from [GitHub](https://github.com/gzimbric/TickScope/releases/latest) and [Modrinth](https://modrinth.com/plugin/tickscope).

## Release automation

Pushing a semantic version tag such as `v1.3.0` starts the release workflow. The tag must exactly match the version in `pom.xml`.

The workflow:

1. checks out release tooling from `main` and the source from the tag, so a tag cut before a script existed can still be published;
2. refuses to continue unless the tagged commit is contained in `origin/main`, which stops a `v` tag pushed on `nextgen` from shipping the 2.0 schema as an ordinary release;
3. builds and runs the test suite on Java 17;
4. creates the GitHub release with the jar and a SHA-256 checksum;
5. publishes the same jar and release notes to Modrinth; and
6. synchronizes the Modrinth project page with the current README and wiki URL.

Release notes come from `CHANGELOG.md` on `main` rather than from the tag, so a note corrected after publication reaches a rerun. The predecessor used for the "full changelog" link and the featured/latest flags both follow tag ancestry and semantic version order, not publication order, so a 1.x maintenance release published after 2.0 does not displace it.

Builds are reproducible: `project.build.outputTimestamp` in `pom.xml` pins archive entry timestamps, so rebuilding a tag reproduces the published jar byte for byte and a download can be checked against its `.sha256`. Reproduce with **Java 17**, the version the release workflow uses — a different JDK compiles to different bytes and will not match the published checksum. Both publishing steps rely on that — a rerun compares digests and stops rather than replacing a published jar with different bytes, or skipping a Modrinth upload whose published file does not match.

The repository secret `RELEASE_TOKEN` authenticates GitHub release creation as Gabe Zimbric, and `MODRINTH_TOKEN` must contain a Modrinth token with permission to publish TickScope. A failed run can be retried from **Actions → release → Run workflow** with the existing tag; both publishing paths are safe to rerun.

Before tagging, update `pom.xml` (including `project.build.outputTimestamp`), user-facing release notes in `CHANGELOG.md`, compatibility data when necessary, and the release table above. Push the main branch and wait for CI before pushing the tag.

## Project support

- [Bug reports](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml)
- [Feature requests](https://github.com/gzimbric/TickScope/issues/new?template=feature_request.yml)
- [Questions and PromQL help](https://github.com/gzimbric/TickScope/discussions)

Feature requests should describe the operational question or problem being investigated, not only the desired metric name.

## License

TickScope is GPL-3.0-or-later. See the [LICENSE](https://github.com/gzimbric/TickScope/blob/main/LICENSE).

Paper API is GPL-3.0. TickScope does not incorporate source from other monitoring plugins. The project acknowledges [UnifiedMetrics](https://github.com/Cubxity/UnifiedMetrics), [mineGrafana](https://github.com/seraphicness/mineGrafana), and Prometheus [client_java](https://github.com/prometheus/client_java) for ecosystem conventions and comparison.

Copyright 2026 Gabe Zimbric.
