# Release Notes

## 1.5.0 — readingbat-core security release

Moves to `readingbat-core` 3.10.0, a security release, and drops the direct
`common-utils` dependency. No challenge content or `Content.kt` registration has
changed.

### Highlights

- **`readingbat-core` → 3.10.0.** Up from 3.8.0. It fixes a hole that let a
  crafted class-summary link run script in the account of the teacher who opened
  it, which affects readingbat-core 1.3.0 through 3.9.0. It also moves three
  libraries past known vulnerabilities. `readingbat-kotest` moves with it.
- **`common-utils` is no longer declared here.** `readingbat-core` exposes
  `core-utils` to the projects that use it, so `Content.kt` still gets
  `GitHubRepo`, `FileSystemSource`, and `OwnerType`. The version now always
  matches the one readingbat-core is built on (6.2.0 for 3.10.0), so the two no
  longer have to be moved together by hand.
- **Everything else is unchanged from 1.4.0.** Kotlin (2.5.0), Ktor (3.6.3),
  Kotest (6.3.0), `kotlin-logging` (8.0.7), the build plugins, and the Gradle
  wrapper (9.9.4) stay where they were.

### Upgrade notes

- If you serve this content with `dbmsEnabled` on, follow the upgrade steps in
  the [readingbat-core 3.9.0
  notes](https://github.com/readingbat/readingbat-core/releases/tag/3.9.0)
  before deploying: it adds a database migration. The `application.conf` here
  has the database off, so `make run` needs no migration.
- Run `./gradlew --refresh-dependencies` (or `make build`) once after pulling so
  the new dependency versions resolve.
- The Java 25 toolchain requirement is unchanged.

### Full diff

See the [compare view on
GitHub](https://github.com/readingbat/readingbat-python-content/compare/1.4.0...1.5.0)
for the complete set of changes in this release.

## 1.4.0 — security-driven dependency refresh

A maintenance release: `readingbat-core` 3.8.0, which carries a security
release of prometheus-proxy, the `common-utils` major version it needs,
current build plugins, and test stderr in the console. No runtime behavior,
challenge content, or public DSL has changed.

### Highlights

- **`readingbat-core` → 3.8.0.** Up from 3.7.0. It brings prometheus-proxy
  4.11.0, a security release. `readingbat-kotest` moves with it.
- **`common-utils` → 6.1.0.** Up a major version from 5.5.0. readingbat-core
  3.8.0 is built on it, and 6.x isn't binary compatible with 5.x, so the two
  move together.
- **Dependency upgrades.** Kotest → 6.3.0, Ktor → 3.6.3, matching what
  readingbat-core 3.8.0 brings. Kotlin (2.5.0) and `kotlin-logging` (8.0.7)
  are unchanged.
- **Build plugin upgrades.** kotlinter → 6.0.0, detekt → 2.0.0-alpha.8. The
  versions plugin (0.67.0) is unchanged.
- **Gradle wrapper → 9.9.4.** Up from 9.9.3. The wrapper jar and scripts
  didn't change.

### Fixed

- **Test stderr shows in the console.** `testLogging` listed `STANDARD_ERROR`
  and then set `showStandardStreams = false`, a setter that removes both stream
  events, so anything a test wrote to stderr reached only the JUnit XML report.
  Stdout stays hidden, because it isn't listed.

### Upgrade notes

- `common-utils` 6.x isn't binary compatible with 5.x. If you pin
  `readingbat-core` or `common-utils` yourself, move them together. The
  project's Kotlin sources compile and pass the full test suite against 6.1.0
  without changes.
- kotlinter moved up a major version (5.7.0 → 6.0.0). `make lint` passes with
  the existing `.editorconfig` and `build.gradle.kts` settings.
- Run `./gradlew --refresh-dependencies` (or `make build`) once after pulling so
  the new plugin and dependency versions resolve.
- The Java 25 toolchain requirement is unchanged.

### Full diff

See the [compare view on
GitHub](https://github.com/readingbat/readingbat-python-content/compare/1.3.0...1.4.0)
for the complete set of changes in this release.

## 1.3.0 — dependency refresh

A maintenance release: current versions of the build toolchain and runtime
dependencies. No runtime behavior, challenge content, or public DSL has
changed.

### Highlights

- **Gradle wrapper → 9.9.3.** Up from 9.8.1.
- **Kotlin → 2.5.0.** Up a minor version from 2.4.21.
- **Dependency upgrades.** Ktor → 3.6.2, Kotest → 6.2.7, `readingbat-core` →
  3.7.0, `common-utils` → 5.5.0, `kotlin-logging` → 8.0.7.
- **Build plugin upgrades.** detekt → 2.0.0-alpha.7, versions plugin → 0.67.0.
  kotlinter (5.7.0) is unchanged.

### Upgrade notes

- The Kotlin sources compile, lint, and pass the full test suite on Kotlin
  2.5.0 without changes.
- Run `./gradlew --refresh-dependencies` (or `make build`) once after pulling so
  the new plugin and dependency versions resolve.
- The Java 25 toolchain requirement is unchanged.

### Full diff

See the [compare view on
GitHub](https://github.com/readingbat/readingbat-python-content/compare/1.2.0...1.3.0)
for the complete set of changes in this release.

## 1.2.0 — dependency refresh and a quieter update report

A maintenance release: current versions of the build toolchain and runtime
dependencies, a dependency-update report that lists only what is behind, and
the Gradle configuration cache turned on. No runtime behavior, challenge
content, or public DSL has changed.

### Highlights

- **`make versions` lists only what is behind.** A custom `outputFormatter` in
  `build.gradle.kts` prints one line per dependency with a newer version, a `?`
  line for any that could not be checked, and a line for a newer Gradle. When
  nothing is behind it prints `All dependencies are up to date`.
- **`make versions-all`.** The plugin's full plain report, which also lists
  every dependency that is already up to date.
- **Gradle configuration cache on.** `gradle.properties` now sets
  `org.gradle.configuration-cache=true`, and adds `org.gradle.jvmargs` with a
  4 GB heap for the Gradle and Kotlin daemons, a heap dump on out-of-memory,
  and UTF-8 file encoding.
- **Gradle wrapper → 9.8.1.** Up from 9.7.1.
- **Dependency upgrades.** Kotlin → 2.4.21, `readingbat-core` → 3.5.0,
  `common-utils` → 5.1.1. Ktor (3.6.0), Kotest (6.2.5), and `kotlin-logging`
  (8.0.4) are unchanged from 1.1.0.
- **Build plugin upgrades.** versions plugin → 0.66.0. kotlinter (5.7.0) and
  detekt (2.0.0-alpha.6) are unchanged.

### Documentation

- `README.md` and `llms.txt` list `make versions` and `make versions-all`.

### Upgrade notes

- `common-utils` crossed two major versions (3.2.2 → 5.1.1). The project uses
  only `GitHubRepo`, `FileSystemSource`, and `OwnerType` from it, and the build
  and full test suite pass against the new version.
- The daemons now ask for a 4 GB heap. On a machine with little memory, lower
  `-Xmx4g` in `gradle.properties`.
- `dependencyUpdates` is not compatible with the configuration cache, and the
  task says so. Run it through `make versions` or `make versions-all`, which
  pass `--no-configuration-cache`.
- Run `./gradlew --refresh-dependencies` (or `make build`) once after pulling so
  the new plugin and dependency versions resolve.
- The Java 25 toolchain requirement is unchanged.

### Full diff

See the [compare view on
GitHub](https://github.com/readingbat/readingbat-python-content/compare/1.1.0...1.2.0)
for the complete set of changes in this release.

## 1.1.0 — dependency refresh and line-ending normalization

A maintenance release: current versions of the build toolchain and runtime
dependencies, plus a `.gitattributes` file that normalizes line endings across
platforms. No runtime behavior, challenge content, or public DSL has changed.

### Highlights

- **Gradle wrapper → 9.7.1.** Up from 9.6.1.
- **Dependency upgrades.** Ktor → 3.6.0, Kotest → 6.2.5, `readingbat-core` →
  3.4.0. Kotlin (2.4.10), `common-utils` (3.2.2), and `kotlin-logging` (8.0.4)
  are unchanged from 1.0.1.
- **Build plugin upgrades.** kotlinter → 5.7.0, detekt → 2.0.0-alpha.6,
  versions plugin → 0.64.0.
- **`.gitattributes`.** Line endings are now normalized on commit: `text=auto`
  by default, LF enforced for `gradlew`, `*.sh`, and `*.py`, CRLF for `*.bat`,
  and `*.jar` treated as binary. This keeps the Python challenge files and the
  Gradle wrapper scripts stable regardless of the contributor's platform.

### Documentation

- The changelog now carries a reconstructed `[1.0.0]` section (built from Git
  history after the tag was created retroactively), replacing the former
  catch-all "Pre-1.0.1 history" heading, plus compare links for every release.
- `README.md`, `CLAUDE.md`, and `llms.txt` document the new line-ending policy.
- `llms.txt` now mentions the GitHub Actions CI workflow alongside the other
  development commands.

### Upgrade notes

- Contributors on Windows may see `gradlew.bat` show as modified the first time
  they pull, as Git renormalizes it to CRLF under the new `.gitattributes`.
  Running `git add --renormalize .` once resolves it.
- Run `./gradlew --refresh-dependencies` (or `make build`) once after pulling so
  the new plugin and dependency versions resolve.
- The Java 25 toolchain requirement from 1.0.1 is unchanged.

### Full diff

See the [compare view on
GitHub](https://github.com/readingbat/readingbat-python-content/compare/1.0.1...1.1.0)
for the complete set of changes in this release.

## 1.0.1 — tooling, CI, and dependency upgrades

This release focuses on developer ergonomics, continuous integration, and
toolchain/dependency upgrades. No runtime behavior, challenge content, or
public DSL has changed.

### Highlights

- **Kotlin linting and formatting.** The build applies the
  [kotlinter](https://github.com/jeremymailen/kotlinter-gradle) Gradle plugin
  (5.6.0). Run `make lint` to check Kotlin sources, and `make format` to apply
  fixes.
- **Detekt static analysis.** Detekt is wired up via the `dev.detekt` plugin
  (2.0.0-alpha.5) and a `detekt { ... }` block in `build.gradle.kts`. Use
  `make detekt` to run it standalone, or `make detekt-baseline` to (re)generate
  the baseline.
- **GitHub Actions CI.** A new `.github/workflows/ci.yml` runs `make lint` and
  `make tests` as parallel jobs on every push and pull request to `master`,
  with Gradle caching, concurrency cancellation, and uploaded reports.
- **Self-documenting Makefile.** Run `make help` for a colorized list of every
  target, generated from `## ` annotations in the Makefile itself.
- **`.editorconfig`.** Pins charset, EOL, indent width, and the set of ktlint
  rules disabled to match the existing Kotlin style.
- **JVM toolchain → Java 25.** The Gradle toolchain now targets Java 25
  (previously Java 17); Gradle can auto-provision it.
- **Dependency upgrades.** Kotlin → 2.4.10, Ktor → 3.5.1, Kotest → 6.2.3,
  `readingbat-core` → 3.3.1, `common-utils` → 3.2.2, `kotlin-logging` → 8.0.4.
  The Gradle wrapper moved from 9.5.0 to 9.6.1.
- **Build script cleanup.** `build.gradle.kts` is reorganized into per-concern
  helper functions, the fat jar is built via Ktor's `fatJar` task, the Kotlin
  unused-return-value checker runs over production code, and `dependencyUpdates`
  now filters out pre-release candidates for stable dependencies.

### Source-level changes

- `Content.kt` no longer wildcard-imports `ReturnType.*`; all return types are
  qualified (e.g., `ReturnType.IntType`). When adding new challenges, use the
  qualified form.
- The dependency-updates plugin moved from the retired
  `com.github.ben-manes.versions` id to `io.github.ben-manes.versions` (0.57.0).
- The `gradle` version key in `gradle/libs.versions.toml` was renamed to
  `gradle-wrapper`.
- The Makefile `versioncheck` target was renamed to `versions`, `help` is now
  the default target, and the dependency-update check runs with
  `--no-configuration-cache --no-parallel`.
- The Makefile uses the canonical `-x test` flag (with a space) in `build` and
  `cc` targets, replacing the deprecated `-xtest` short form.

### Documentation

- `CLAUDE.md` was trimmed to the guidance the codebase cannot teach on its own.
  The source-file layout, Python file-pattern code block, Test Structure
  paragraph, `make` target table, toolchain/lint stack line, and CI section
  were removed — each is derivable from the repository itself. The Content DSL
  section, the `ReturnType` qualification note, the `main()`-prints test-case
  contract, and the Adding a New Challenge checklist remain.
- `llms.txt` listed 6 of the 14 topic groups under `python/`; the list is now
  complete.

### Upgrade notes

- Java 25 is now the toolchain target. Gradle will auto-provision a matching
  JDK; ensure toolchain auto-download is enabled or a Java 25 JDK is installed.
- `common-utils` crossed a major version during this cycle (2.9.3 → 3.2.2). The
  build and full test suite pass against it, but treat it as the highest-risk
  item if you pin it transitively.
- If you referenced the dependency-updates plugin by id anywhere outside
  `libs.versions.toml`, update it to `io.github.ben-manes.versions`.
- After pulling, run `./gradlew --refresh-dependencies` (or `make build`) once
  so the new plugins and dependencies resolve.
- Existing developer workflows are unchanged; the new `lint` / `format`
  targets are optional but recommended before pushing.

### Full diff

See the [compare view on
GitHub](https://github.com/readingbat/readingbat-python-content/compare/1.0.0...1.0.1)
for the complete set of changes in this release.
