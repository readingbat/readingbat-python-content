# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-31

Moves to `readingbat-core` 3.10.0, a security release, and drops the direct
`common-utils` dependency. No challenge content or `Content.kt` registration has
changed.

### Changed
- Bumped `readingbat-core` / `readingbat-kotest` 3.8.0 → 3.10.0. 3.10.0 fixes a hole that let a crafted class-summary link run script in a teacher's account, which affects readingbat-core 1.3.0 through 3.9.0, and moves three libraries past known vulnerabilities. 3.9.0 adds stored content, which this repo's `application.conf` leaves off.

### Removed
- The direct `common-utils` (`core-utils`) dependency and its `utils` version key. `readingbat-core` exposes `core-utils` to the projects that use it, so `Content.kt` still gets `GitHubRepo`, `FileSystemSource`, and `OwnerType`, now always at the version readingbat-core is built on (6.2.0 for 3.10.0).

### Upgrade notes
- If you serve this content with `dbmsEnabled` on, follow the upgrade steps in the [readingbat-core 3.9.0 notes](https://github.com/readingbat/readingbat-core/releases/tag/3.9.0) before deploying: it adds a database migration. The `application.conf` here has the database off, so `make run` needs no migration.

## [1.4.0] - 2026-12-20

Dependency and toolchain refresh, driven by a security release of
prometheus-proxy that arrives through `readingbat-core`, plus test stderr in the
console. No runtime behavior, challenge content, or public DSL has changed.

### Changed
- Bumped `readingbat-core` / `readingbat-kotest` 3.7.0 → 3.8.0, whose prometheus-proxy 4.11.0 is a security release, and `common-utils` (`core-utils`) 5.5.0 → 6.1.0, the common-utils version readingbat-core 3.8.0 is built on: 6.x isn't binary compatible with 5.x, so the two move together. Kotest 6.2.7 → 6.3.0 and Ktor 3.6.2 → 3.6.3 match what readingbat-core 3.8.0 brings.
- Upgraded the Gradle wrapper from 9.9.3 to 9.9.4. The wrapper jar and scripts didn't change.
- Bumped build plugins: kotlinter 5.7.0 → 6.0.0, detekt 2.0.0-alpha.7 → 2.0.0-alpha.8.

### Fixed
- Test stderr now shows in the console. `testLogging` listed `STANDARD_ERROR` and then set `showStandardStreams = false`, which removes both stream events, so anything a test wrote to stderr reached only the JUnit XML report.

### Upgrade notes
- `common-utils` crossed a major version (5.5.0 → 6.1.0), and 6.x isn't binary compatible with 5.x. If you pin `readingbat-core` or `common-utils` yourself, move them together. The project's Kotlin sources compile and pass the full test suite against 6.1.0 unchanged.
- kotlinter moved up a major version (5.7.0 → 6.0.0). `make lint` passes with the existing `.editorconfig` and `build.gradle.kts` settings.

## [1.3.0] - 2026-12-02

Dependency and toolchain refresh. No runtime behavior, challenge content, or
public DSL has changed.

### Changed
- Upgraded the Gradle wrapper from 9.8.1 to 9.9.3.
- Bumped dependencies: Kotlin → 2.5.0, Ktor → 3.6.2, Kotest → 6.2.7, `readingbat-core` → 3.7.0, `common-utils` → 5.5.0, `kotlin-logging` → 8.0.7.
- Bumped build plugins: detekt → 2.0.0-alpha.7, versions plugin → 0.67.0.
- The Gradle wrapper jar was regenerated as part of the wrapper upgrade.

### Upgrade notes
- Kotlin moved up a minor version (2.4.21 → 2.5.0). The project's Kotlin sources compile, lint, and pass the full test suite unchanged.

## [1.2.0] - 2026-10-13

Dependency and toolchain refresh, a quieter dependency-update report, and the
Gradle configuration cache turned on. No runtime behavior, challenge content,
or public DSL has changed.

### Added
- Makefile `versions-all` target: the dependency-updates plugin's full plain report, up-to-date dependencies included.
- `org.gradle.jvmargs` in `gradle.properties`: a 4 GB heap for the Gradle and Kotlin daemons, a heap dump on out-of-memory, and UTF-8 file encoding.

### Changed
- `make versions` now prints only the dependencies with newer versions, those that could not be checked, and any Gradle update, via a custom `outputFormatter` in `build.gradle.kts`. Its help text no longer calls it the default target (`help` is).
- Turned on the Gradle configuration cache (`org.gradle.configuration-cache=true`). `dependencyUpdates` stays marked incompatible, and `make versions` / `make versions-all` skip the cache for that one task.
- Upgraded the Gradle wrapper from 9.7.1 to 9.8.1.
- Bumped dependencies: Kotlin → 2.4.21, `readingbat-core` → 3.5.0, `common-utils` → 5.1.1.
- Bumped build plugins: versions plugin → 0.66.0.
- The Gradle wrapper jar and `gradlew.bat` were regenerated as part of the wrapper upgrade.

### Documentation
- Listed `make versions` and `make versions-all` in `README.md` and `llms.txt`.

### Upgrade notes
- `common-utils` crossed two major versions (3.2.2 → 5.1.1) during this cycle. The project uses only `GitHubRepo`, `FileSystemSource`, and `OwnerType` from it; the build and full test suite pass against the new version, but treat it as the highest-risk item if you pin transitively.

## [1.1.0] - 2026-09-21

Dependency and toolchain refresh, plus line-ending normalization. No runtime
behavior, challenge content, or public DSL has changed.

### Added
- `.gitattributes` normalizing line endings on commit: `text=auto` by default, LF enforced for `gradlew`, `*.sh`, and `*.py`, CRLF for `*.bat`, and `*.jar` marked binary.

### Changed
- Upgraded the Gradle wrapper from 9.6.1 to 9.7.1.
- Bumped dependencies: Ktor → 3.6.0, Kotest → 6.2.5, `readingbat-core` → 3.4.0.
- Bumped build plugins: kotlinter → 5.7.0, detekt → 2.0.0-alpha.6, versions plugin → 0.64.0.
- `gradlew.bat` was renormalized to CRLF and the Gradle wrapper jar refreshed as part of the wrapper upgrade.

### Documentation
- Reconstructed a `[1.0.0]` section in this changelog from Git history, replacing the former catch-all "Pre-1.0.1 history" heading, and added Keep a Changelog compare links for every release.
- Documented the `.gitattributes` line-ending policy in `README.md`, `CLAUDE.md`, and `llms.txt`.
- Added the CI workflow to the `llms.txt` development section.

## [1.0.1] - 2026-08-01

Tooling, CI, and toolchain upgrades. No runtime behavior, challenge content,
or public DSL has changed.

### Added
- Kotlinter Gradle plugin (`org.jmailen.kotlinter`) wired into the build for Kotlin lint and formatting.
- Detekt Gradle plugin (`dev.detekt` 2.0.0-alpha.5) with a `detekt { ... }` configuration block.
- `.editorconfig` pinning charset, end-of-line, indent style, and ktlint rule overrides so kotlinter aligns with the project's existing Kotlin style.
- GitHub Actions CI (`.github/workflows/ci.yml`) running `make lint` and `make tests` as parallel jobs on every push and pull request to `master`, with Gradle caching, concurrency cancellation, and uploaded lint/test reports.
- Makefile targets: `help` (self-documenting target list), `lint`, `format`, `detekt`, `detekt-baseline`, `versions`, `upgrade-wrapper`.
- Makefile guard `_require-gradle-version` that fails fast if the Gradle version cannot be read from `gradle/libs.versions.toml`.

### Changed
- Raised the JVM toolchain from Java 17 to Java 25 (`jvm` in `gradle/libs.versions.toml`).
- Upgraded the Gradle wrapper from 9.5.0 to 9.6.1.
- Bumped dependencies to their current versions: Kotlin → 2.4.10, Ktor → 3.5.1, Kotest → 6.2.3, `readingbat-core` → 3.3.1, `common-utils` → 3.2.2, `kotlin-logging` → 8.0.4, kotlinter → 5.6.0, detekt → 2.0.0-alpha.5, versions plugin → 0.57.0.
- Moved the dependency-updates plugin from the retired `com.github.ben-manes.versions` id to `io.github.ben-manes.versions`.
- Refactored `build.gradle.kts` into per-concern helper functions (`configureKotlin`, `configureDetekt`, `configureKotlinter`, `configureKtor`, `configureShadowJar`, `configureTest`, `configureVersions`).
- Enabled the Kotlin unused-return-value checker (`-Xreturn-value-checker=check`) on production code only (the test source set is excluded to avoid false positives from Kotest's fluent assertions).
- Build the fat jar via Ktor's `fatJar` task; the `dependencyUpdates` check now rejects pre-release candidates for dependencies currently on a stable version.
- Renamed the `gradle` version key to `gradle-wrapper` in `gradle/libs.versions.toml`.
- Renamed the Makefile `versioncheck` target to `versions`, made `help` the default target, and added `--no-configuration-cache --no-parallel` to the dependency-update check.
- `Content.kt` now imports `ReturnType` directly instead of `ReturnType.*`; all challenge registrations qualify return types (e.g., `ReturnType.IntType`).
- Makefile `build` and `cc` targets use the canonical `-x test` flag instead of `-xtest`.
- Reordered `.PHONY` to match the in-file target definition order.
- Trimmed `CLAUDE.md` to the guidance the codebase cannot teach on its own, removing the source-file layout, the Python file-pattern code block, the Test Structure paragraph, the `make` target table, the toolchain/lint stack line, and the CI section — all of which are derivable from the repository itself.
- Corrected the topic-group list in `llms.txt`, which named 6 of the 14 groups under `python/`.

### Removed
- Makefile `heroku` and `logs` targets.

### Fixed
- `ContentTests` now calls `correctAnswers()` as a function, matching the upgraded `readingbat-kotest` API (previously a property).

### Upgrade notes
- `common-utils` crossed a major version (2.9.3 → 3.2.2) during this cycle. The build and full test suite pass against it, but treat it as the highest-risk item if you pin transitively.

## [1.0.0] - 2026-05-08

Tagged retroactively on 2026-08-01. The repository carried `version=1.0.0`
from PR #11 onward but was never tagged at the time, and no changelog was kept
during this period — the entries below are reconstructed from Git history and
are less complete than later ones. Structured changelog tracking begins with
1.0.1.

### Added
- 80 new challenges across 8 new topic groups, bringing the repository to 14 topic groups under `python/`: `warmup1`, `math_ops`, `boolean_exprs`, `type_conv`, `if_stmts`, `string_ops`, `string_methods`, `for_loops`, `while_loops`, `lists`, `nested_loops`, `tuples`, `dictionaries`, `list_comps`.
- Student hints across all Python challenge files, with a consistent `@desc` format.
- `readingbat-kotest` test dependency.

### Changed
- Migrated dependency resolution from JitPack to Maven Central.
- Consolidated string literals and centralized versions in `gradle/libs.versions.toml` (#12).
- Fixed the Gradle 9.5 build, refreshed dependencies, and aligned make targets (#11).
- Bumped the Gradle wrapper to 9.5.0; JVM toolchain on Java 17.
- Dependency versions as of this tag: Kotlin 2.3.21, Ktor 3.4.3, Kotest 6.1.11, `readingbat-core` 3.1.5, `common-utils` 2.8.2, `kotlin-logging` 8.0.02.
- Rewrote tests in Kotest's `StringSpec()` `init` style.
- Reordered challenge groups by difficulty — warmups first, list comprehensions last.

### Removed
- `list_comp10` challenge.

### Fixed
- `andor7` function name mismatch, and the unregistered `front_back` challenge.
- Several incorrect challenge return types.

[Unreleased]: https://github.com/readingbat/readingbat-python-content/compare/1.5.0...master
[1.5.0]: https://github.com/readingbat/readingbat-python-content/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/readingbat/readingbat-python-content/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/readingbat/readingbat-python-content/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/readingbat/readingbat-python-content/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/readingbat/readingbat-python-content/compare/1.0.1...1.1.0
[1.0.1]: https://github.com/readingbat/readingbat-python-content/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/readingbat/readingbat-python-content/commits/1.0.0
