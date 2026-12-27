# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.3
  -> =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden corpus is re-blessed: only the engine version it
  records moves.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The root README still said the
  packages were not on the registries, and `docs/README.md` that the site did not
  resolve; the WebAssembly example is a Node script, not a page; the npm WebAssembly
  package is wasm-pack's bundler build.
- **Dependency updates from Dependabot (#116-#118):** `@napi-rs/cli` 3.11.1 in the
  Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and twelve GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.2
  -> =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden corpus is re-blessed: only the engine version it
  records moves.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and Go 1.27, and
ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.1
  -> =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden corpus is re-blessed: only the engine version it
  records moves.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 66 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.

## [0.2.1] - 2026-10-28

A maintenance release: the suite, its scenarios and its scores are unchanged.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.0
  -> =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden corpus is re-blessed: only the engine version it
  records moves.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, rather than the core's 514.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family: the suite, its scenarios and its
scores are unchanged -- none of them uses an indicator the formula audit
corrected.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` moves from 1.0
  to 2.0, the formula-audit release of the indicator core, and the exact pin on
  `wickra-backtest-core` from =0.1.9 to =0.2.0 (root and `fuzz/`); every tracked
  lockfile follows. The golden `version.json` records the new engine and suite
  versions; every other golden response is byte-identical.

## [0.1.5] - 2026-09-27

A follow-up release: the suite, its scenarios and its scores are unchanged. It
pins wickra-backtest 0.1.9, whose strategy-spec schema is now generated by
schemars 1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest-core`
  moves from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the
  family crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27
  (new), `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0. The golden corpus is re-blessed:
  only the engine version it records moves.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

### Fixed

- **A release finished by a re-run keeps its sources and javadoc jars.** When
  Maven Central already has the version, the Java job skips the deploy and
  builds the jars for the release page itself. That build ran without the
  release profile, which is what attaches the sources and javadoc jars, so such
  a page would have lacked the two that a normal release carries. It now builds
  with the profile; signing and upload lie past the package phase and do not
  run.
- **A release can be finished by a re-run once Maven Central has the bundle.**
  The Java job looks the version up on repo1.maven.org before deploying and
  skips the deploy when it is there, building the jar instead. Central can take
  longer to publish than the plugin polls for; the deploy then fails after the
  bundle was accepted, the jobs behind it -- build provenance and the GitHub
  Release -- are skipped, and a re-run used to fail on the duplicate.

## [0.1.4] - 2026-09-23

A maintenance release: the suite, its scenarios and its scores are unchanged --
the golden corpus re-blesses byte-identical apart from the version it records.
It publishes the refreshed dependency tree and toolchain pins.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it. The engine stays
  wickra-backtest 0.1.7, pinned exactly.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.1.7
  -> =0.1.8 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows. The golden corpus is re-blessed: only the engine version it
  records moves.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 63 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `wasip2`, `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

## [0.1.3] - 2026-09-17

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Family pins follow the owners' releases:** wickra-backtest-core =0.1.6 -> =0.1.7. No code of this repository changes; the engine it links is the one those releases ship.
- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest-core 0.1.6, pinned exactly.** The caret `0.1.4` that
  `cargo update` could have moved and nobody did now names the release the
  family is on with the `=` every sibling uses; the lock follows and the corpus
  is re-blessed (`golden/expected/version.json` carries `engine_version`
  0.1.6; every report is byte-identical, the engine's numbers did not change).
  The comment that pointed at a `golden/bless.py` names the real command. A
  cross-repo scan lined the 24 wickra-lib repositories up, and the rest is what
  this one spelled differently: `wickra-core = "1.0"` as the family writes it,
  `LangVersion latest` in the C# projects (was 12.0), the Maven compiler and
  surefire plugins one line behind (3.16.0 / 3.6.0), `@napi-rs/cli` ^3.9.0
  (was ^3.8.6), the C example's `CMAKE_CXX_STANDARD` 17, a `go 1.23` /
  `release 22` floor row on ubuntu beside the stable / 25 binding jobs, the
  family's pinned `nightly-2026-07-01` for the fuzz job, and `dotnet-version:
  "8.0.x"`.

## [0.1.2] - 2026-09-13

### Fixed

- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, so the `wasm-release` job was red on every
  build. The r-universe wasm image ships cargo and emscripten, so `configure`
  now builds the C ABI staticlib from the release tag's source for
  `wasm32-unknown-emscripten` right there and links it into the package
  object, the way wickra and wickra-verify already did.

## [0.1.1] - 2026-09-06

A release-process fix. 0.1.0 reached every registry but never produced a GitHub
release, because the step that attaches the assets waits on every publish job and
one of them failed after the packages were already live.

### Fixed

- The SBOM step copied `crates/wickra-benchmark-cli/wickra-benchmark-cli.cdx.json`,
  a directory that has never existed: `cargo-cyclonedx` writes
  `<package>.cdx.json` inside the crate's own directory, and here the directories
  are short (`benchmark-cli`) while the packages are prefixed
  (`wickra-benchmark-cli`). The line had been wrong since it was written and
  could not show, because the publish above it failed first on every attempt this
  repository ever made — first on a token that did not cover `benchmark-core`,
  and only once that was resolved did control reach this line. The step now
  locates each SBOM by the file name `cargo-cyclonedx` gives it rather than by a
  directory spelled out in the workflow, fails with a named error instead of a
  bare `cp: cannot stat` when a package produces none, and asserts both published
  crates are represented rather than shipping a release that attests less than it
  claims.
- The GitHub Release body opened with `github.ref_name`, which is the tag only on
  a tag push. The job resolves the tag itself precisely so a manual dispatch still
  finds one, and the body now reads that resolved tag — on a dispatch the old
  reference printed the branch name into a published release.
- The example output in `examples/README.md` still showed `wickra-benchmark
  0.1.0`, a version the examples no longer print.

## [0.1.0] - 2026-09-06

### Added

- The repository points at [benchmark.wickra.org](https://benchmark.wickra.org),
  which now resolves: the Docs badge, a first entry under `Documentation`, the
  `docs/` signpost, and `docs_url` in `repo-metadata.toml`, which had none. Until
  the host existed, naming it would have been a link to nothing.

- The case registry grows from five cases to **fifteen**, over ten deterministic
  datasets instead of five, closing the roadmap item that said five cases of
  60-80 bars was enough to prove the machinery reproduces and not enough to call
  a benchmark suite. The three gaps it named are what the new cases fill:
  - *Regime variety.* `downtrend.csv` (a falling trend with rallies),
    `volatility-shock.csv` (quiet drift, then the same drift under a large
    oscillation) and `choppy.csv` (two fast cycles beating against each other,
    no trend at all).
  - *Long series.* `long-trend.csv` at 600 bars and `long-range.csv` at 750,
    where warmup is a small part of the run rather than most of it.
  - *Strategy families.* MACD, Bollinger bands, ATR, rate of change and a
    weighted moving average join the crossovers and the breakout — and with them
    the parts of the spec DSL the corpus had never exercised: `short_entry` /
    `short_exit`, an `all` of two conditions, `rising`, and an exit driven by
    `bars_since_entry` rather than by a signal.
  Every case trades: 1 to 15 trades each, winners and losers, drawdowns from
  0.05% to 35%. The five existing cases are byte-identical — their hashes are
  unchanged, and only `suite.json` grew.
- `indicator_conformance` pins the five families the new cases introduce, one
  test each, on inputs whose values are exact rather than approximate: a
  weighted mean of 0, 0, 6 over weights 1, 2, 3 is exactly 3; a constant true
  range averages to itself; a flat series has no rate of change and no
  deviation; and two averages of one constant cannot differ. `PINNED` goes from
  four families to nine, and the guard that fails when a case names an unpinned
  family is what forced them to be written.

- `scripts/check_test_counts.py`, wired into the `binding-surface` job and both
  pull-request templates: it counts the tests each surface declares and holds the
  numbers in the README's `Testing` section to them. Counting is static, a grep
  for each language's declaration form, because the alternative is running ten
  toolchains to check a sentence — which nothing would then run on a pull
  request. Sixteen counts are checked, from the `wickra-benchmark-core` units to the
  golden envelopes.

- `wickra-benchmark-core`: `BenchmarkCase`, `Suite`, `CaseResult`, `SuiteReport`, the
  `run_case` / `run_suite` / `run_suite_inline` runner, blake3 canonical hashing
  (shared with `wickra-proof`), and the `command_json` boundary.
- Reference CLI (`wickra-benchmark`): `run-case`, `run-suite`, `list-cases`,
  text or JSON output.
- Curated registry: deterministic candle datasets under `datasets/` and
  golden-verified cases under `cases/`, with a hash-pinned dataset manifest.
- Ten-language bindings (native Python/Node/WASM + a C ABI hub for
  C/C++/C#/Go/Java/R), each returning the core's canonical JSON verbatim.
- Byte-exact golden corpus, conformance / determinism / property tests, fuzz
  targets, per-language examples, and the full cross-OS CI matrix.
- `scripts/check_corpus_sync.py`, wired into CI: holds the four committed copies
  of a case — `cases/`, `cases/suite.json`, the `golden/` mirror and the runnable
  copy under `examples/data/` — plus every dataset copy, to the same bytes.
- The five missing issue templates (detailed bug report, detailed feature
  request, performance regression, documentation, question) and the long-form
  pull-request template, referenced from the short one so it is reachable —
  GitHub offers no picker.
- `LICENSES/MIT.txt`, `LICENSES/Apache-2.0.txt`, `docs/README.md` and
  `bindings/csharp/README.md`.
- README: a runnable quickstart above the fold, `Building everything from
  source` with the per-binding commands, `Testing` with what each layer actually
  covers, and `Ecosystem`.
- Dependabot entries for `fuzz/`, `examples/node/` and `examples/go/`, whose
  manifests had no watcher.
- `actionlint` workflow (with shellcheck over every `run:` block) and a CodSpeed
  workflow that measures the Criterion benches under instruction counting and
  attributes a regression to the pull request that caused it.
- `.github/codeql/codeql-config.yml`, and C#, Java, Go and C/C++ in the CodeQL
  matrix — the four compiled surfaces, each built for real, since `build-mode:
  none` resolves no dependencies and GitHub then reports the analysis as low
  quality.
- `bindings/python/tests/run_without_pytest.py`, which runs the whole Python
  suite without a framework.
- Four check scripts and the `binding-surface` job that runs them:
  `check_binding_surface.py` holds all ten language surfaces to the C ABI header,
  `check_version_sync.py` holds 22 version declarations across six package
  managers to each other, `check_readme_links.py` catches a repository-relative
  link in a README that ships as a package long description, and
  `check_license_copies.py` catches a published package that would ship without
  its licence texts. Plus `scripts/update-lockfiles.sh` to regenerate every
  committed lockfile.
- CI jobs `links` (non-blocking lychee on pull requests), `semver`
  (cargo-semver-checks against the last release) and
  `python-wheel-container-smoke`, which builds the manylinux and musllinux
  wheels and imports each one — the musl one inside an alpine container, since
  the runner is glibc and would otherwise prove nothing about the artefact the
  release publishes.
- Licence texts beside every published package (`wickra-benchmark-core`,
  `benchmark-cli`, `bindings/python`).
- The R binding can be installed. `bindings/r/configure` and `configure.win`
  resolve the C ABI — downloading the prebuilt release asset for the version
  `DESCRIPTION` names, or using `WKBENCH_INC`/`WKBENCH_LIB` as a dev override —
  and `src/install.libs.R` bundles the library into the installed package, found
  through an rpath (`$ORIGIN` / `@loader_path`). Plus `.Rbuildignore`,
  `src/Makevars.in`, and the three `man/*.Rd` pages R was asking for.
- `scripts/check_r_abi_skew.py`, the fifth check script: R is the one binding
  whose native half comes from a published release rather than from this tree, so
  the wrapper and the ABI can disagree in a way no other binding can. CI builds
  against the header in the tree and never sees that pairing; r-universe does.
- `bindings/c/include/wickra_benchmark.hpp`, an optional C++ layer that owns the
  handle and folds the size-then-write dance of `wickra_benchmark_command` into
  one call returning a `std::string`. The C++ example now uses it; `run.c` still
  drives the plain C ABI, so the pair shows both surfaces.
- A `gate` job in `release.yml`, between building and publishing. Everything
  above it is repeatable; everything below reaches a registry and cannot be taken
  back. It refuses anything that is not a pushed `refs/tags/v*` — a
  `workflow_dispatch` from `main` would previously have published — and waits for
  `ci.yml` to be green on the tagged commit rather than reading an unfinished run
  as a failure.
- An npm tarball check: `files` decides what npm ships, and a name dropped from
  it is not an error — it is a package that installs and cannot load.
- `crates/benchmark-core/tests/indicator_conformance.rs`, which pins the four
  indicator families the committed cases actually name — `Sma`, `Ema`, `Rsi`,
  `Donchian` — straight from `wickra-core`. Every frozen `expected_hash` is
  downstream of that arithmetic, so when a hash moves after a dependency bump
  there are two candidates and the report cannot tell them apart: the engine
  changed how signals become trades, or an indicator changed the numbers the
  signals are made of. This answers that. A companion test reads `cases/` and
  fails if a case names a family the file does not pin, so the coverage cannot
  quietly fall behind the corpus.
- A batch-equivalence test in every binding: a suite must produce exactly what
  its cases produce run one at a time. `run_suite` is the batch form of
  `run_case` — it fans the cases out over rayon and re-sorts by `id` before
  tallying, so the two paths share an engine but not a control flow, and nothing
  held them to the same answer. Three things could break independently and fail
  no other test: a case picking up state from the one before it, results
  returning in scheduling order rather than sorted, and a tally disagreeing with
  the results it counted.
- `examples/c/golden_test.c`. C had neither a golden nor an equivalence check
  from the consuming side: its only coverage was Rust unit tests inside
  `bindings/c/src/lib.rs`, which exercise the ABI from the language that defines
  it rather than the one that calls it.
- A WebAssembly example (`examples/wasm/run.cjs`).
- `docs/README.md` names the site the quickstarts are aggregated on, and says
  plainly that `benchmark.wickra.org` does not resolve until its DNS record and
  Cloudflare Pages project exist — so nothing links to that host yet. WASM was the only binding
  with no example at all.
- Every one of the nine examples now runs in CI, in the language job that
  already has the toolchain. Seven of them — Rust, Python, Node, Go, C#, Java
  and R — were committed and linked from `examples/README.md` but neither built
  nor run by anything. Only the C and C++ pair was covered, which is how a stale
  `examples/data/` copy was eventually caught, three jobs away from where it
  broke. The C# job also packs the NuGet package now, so its packaging metadata
  is exercised before the tag rather than by the publish job after it.

### Changed

- The core crate is published as `wickra-benchmark-core`, not `benchmark-core`.
  Every other product in the family names its core after the family —
  `wickra-core`, `wickra-backtest-core`, `wickra-terminal-core` — and the
  organisation's crates.io token is scoped to `wickra` and `wickra-*`, so the old
  name was rejected with a 403 on the first release attempt. The token was right:
  `benchmark-core` is both off-convention and, on a public registry, a very
  general name to occupy. The directory stays `crates/benchmark-core`, matching
  `crates/benchmark-cli`, whose package is likewise the prefixed
  `wickra-benchmark-cli`. Nothing was published under the old name, so nothing is
  left behind.
- Deploying to Maven Central and tagging the Go mirror are idempotent, as
  crates.io, PyPI and both npm publishes already were. They were the two steps
  that would fail a re-run on work already done — and a re-run is the normal case
  after a partial release, because `Attach assets` waits on every publish job, so
  one failure leaves the rest published and the GitHub release unmade.

- The six open dependency updates are taken, each checked on its version rather
  than on its check mark. Nine pinned actions (`codeql-action` 4.37.9,
  `setup-java` 6.0.0, `attest-build-provenance` 4.2.2, `action-gh-release` 3.0.3,
  `install-action` 2.87.1, `setup-r` 2.13.0, `zizmor-action` 0.6.2); `pyo3`
  0.29.2, `napi` 3.12.2, `serde` 1.0.229, `blake3` 1.8.7, `clap` 4.6.6,
  `thiserror` 2.0.20, `toml` 1.1.5, `wasm-bindgen` 0.2.128 in the lock;
  `junit-jupiter` 6.1.3; `Microsoft.NET.Test.Sdk` 18.9.0 and
  `xunit.runner.visualstudio` 4.0.0; `@napi-rs/cli` 3.8.6. Two needed more than a
  lock refresh: the xunit runner is a major, and the napi CLI regenerates
  `bindings/node/index.js`, which is committed — the loader it emits now chains
  load errors by `cause` and keeps a lazy native fallback under
  `NAPI_RS_FORCE_WASI=true` instead of forcing WASI outright. `setup-java` was on
  6.0.0 in `ci.yml` and 5.6.0 in `release.yml`; both now name the same pin.

- The backtest engine is consumed from crates.io (`wickra-backtest-core 0.1.4`)
  instead of git. A git dependency makes the whole workspace unpublishable, and
  the engine has been on crates.io since 0.1.2. The bump re-shapes every report
  (`symbol` and `timeframe` are new fields), so the corpus is re-blessed with it.
  `fuzz/` detaches from the workspace and resolves the engine on its own, so it
  names the same source — otherwise the graph carries two `wickra-backtest-core`
  crates whose types do not interoperate and the targets stop compiling.
- Every workflow job declares `timeout-minutes` (20 of them did not), and every
  action pin carries a patch-level comment. `Swatinem/rust-cache` was pinned to a
  commit that is not any v2.x release tag, which is why its comment could only
  say `v2`; it now points at the tagged 2.9.2.
- `ci.yml` filters `pull_request` to `main`, so a pull request against another
  branch no longer builds the whole matrix twice.
- Blessing is one step and writes every copy of the corpus from the same value:
  `WICKRA_BLESS=1 cargo test -p wickra-benchmark-core --test golden`. Objects land with
  their keys sorted, so an authored `strategy` is normalised on the way in.

### Fixed

- `bindings/java/pom.xml` keeps the `<scm>`, `<developers>`, `release` profile and
  `waitUntil=published` that the previous entry added. Taking the junit bump as
  dependabot's whole file reverted them: that branch was cut before those landed,
  so a stale copy carried the old pom back in. Only the `junit.version` property
  moves now, and the rest is unchanged from before the dependency batch.

- The WASM job runs `node --test bindings/wasm/tests/*.test.js`, a glob, not the
  bare directory. Node 22 resolves a `--test` path argument as a file and fails
  with `Cannot find module '.../bindings/wasm/tests'`; Node 20 searched it. The
  repository requires Node 22+ and CI runs 22 and 24, so the directory form was
  wrong for every supported version — as was the same form in the README's
  build-from-source block. Explicit file paths are what the job passed before,
  and a glob still picks up a new test file, which was the point of taking the
  directory in the first place.

- `nupkg/` is ignored. `dotnet pack -o nupkg` runs in `ci.yml` on every Linux
  run and is the command a maintainer repeats locally to check the packaging
  metadata, so it belonged in the same sweep as the other generated output.

- `csharp-publish` sets up its toolchain. It was the one release job that ran a
  toolchain the runner image happened to carry: `ci.yml` names .NET 8.0 for the
  same project, but the job that packs and pushes the NuGet package named
  nothing. The image retiring the net8.0 targeting pack would have failed it at
  tag time, after the other registries had already published — and `Attach assets
  to the GitHub Release` needs every publish job, so the release would have been
  lost with it. Same pinned action and version as the other two workflows.

- The blessing recipe, in all three places that carry it (`cases/README.md`,
  `docs/CASES.md`, `docs/Cookbook.md`), produced a case with a null strategy. It
  piped `run-case --format json` into a jq filter that reads `description`,
  `strategy` and `dataset_ref` from the response — which returns only `id`,
  `passed`, `hash_match`, `hash` and `recomputed`, so all three came out `null`
  and the case it wrote could not be loaded. The filter now reads the draft it
  was given as a second input and overwrites just the two values the engine
  produced, which also keeps the draft's field order. Checked by blessing a draft
  of `sma-crossover-01` and comparing: identical keys, identical content,
  identical hash.

- The README's `Testing` counts match the sources again. Adding a test does not
  touch the README and nothing compared the two, so eight of the sixteen stated
  numbers had gone stale: the batch-equivalence tests raised Python to 10, Node
  to 12, WASM to 7, and C#, Java and Go to 7 each while the README still said
  8/10/5/5/5/5, R went from one script suite to three, and `wickra-benchmark-core` grew
  a fifth integration suite — the six indicator-conformance tests — while the
  text went on saying four.

- `.gitignore` covers the files the repository's own documented build commands
  produce. `configure` stages the C ABI into `bindings/r/src/` and writes
  `Makevars` from `Makevars.in`; six of those generated paths were untracked and
  unignored, so `R CMD INSTALL bindings/r` left them for the next `git add -A` to
  pick up. `.Rbuildignore` already listed every one of them, for the same reason
  in a different tree, and this block now mirrors it. The `.Rcheck` entry had a
  second dot and so named a directory nothing creates. The WASM entries listed
  `pkg-node`, which no invocation writes, and omitted `pkg-web`, which CI writes
  on every run.

- Three of the eight batch-equivalence tests were never executed. The Python
  3.9 row runs `run_without_pytest.py`, whose module list was not extended when
  `test_batch_equivalence` was added, so the floor interpreter covered 8 of the
  10 tests while the step describing it said it ran the same suite. The R job
  named `run_tests.R` and `golden.R` and left `batch_equivalence.R` beside them,
  referenced from nowhere in the repository. The WASM job ran
  `node --test bindings/wasm/tests/golden.test.js`, one file out of the two in
  that directory. The R and WASM steps now take the directory rather than a list
  of names, and the Python runner keeps its explicit list but fails when a
  `test_*.py` beside it is missing from that list, which is the omission that
  happened here.

- The two C# projects pin `LangVersion` to `12.0`, the version that pairs with
  their `net8.0` target, instead of `latest`. `setup-dotnet` installs the 8.0 SDK
  but does not remove the newer ones the runner image ships, and MSBuild picks
  the highest, so `latest` meant the language version tracked the image. When
  C# 14 reached it, its span-based overload resolution bound `Order.Reverse()` in
  `BatchEquivalenceTests` to `MemoryExtensions.Reverse`, which sorts in place and
  returns `void` — the C# job went red on all three operating systems, and the
  CodeQL C# analysis with it, on a commit that touched no C#. The call now names
  `Enumerable.Reverse`, so it reads the same under any language version.

- Every publish job now hangs off that gate. `cargo-publish` had no `needs` at
  all, so it started the moment the tag landed; the rest hung only off their own
  build, meaning a workspace that failed to build for one language still
  published to the other five registries.
- `bindings/java/pom.xml` had no `<scm>` and no `<developers>`, both of which
  Maven Central validates for and rejects without. It also had no `release`
  profile, so the `mvn -Prelease` in `release.yml` matched nothing — Maven only
  warns about a missing profile, so the job would have stayed green while
  deploying a bare jar: no sources, no javadoc, no signatures, no publishing
  plugin.
- `github-release` did not wait for `csharp-publish`, `java-publish` or
  `go-mirror`, and the jar was never uploaded as an artifact, so it was the one
  published artefact with no copy on the release page.
- `go-mirror` pushed the module without building it, and copied `*_test.go` into
  it — those search upwards for `golden/`, which exists here and not in the
  consumer's module, so the mirror shipped tests that could not pass.
- Provenance covered only the crates and wheels, leaving the nupkg, the jar and
  the C ABI archives — three of five ecosystems — with none.
- The R package could not be installed. `src/Makevars` took the C ABI from
  `WKBENCH_INC`/`WKBENCH_LIB`, described as "set by CI / the installer" — but
  there was no installer, nothing bundled the library, and `R CMD INSTALL` ended
  in `LoadLibrary failure: the specified module could not be found`, with
  `No man pages found in package` above it. r-universe could not have built it,
  which is why the package was never published.
- The shipped R test reached above the package for the golden corpus and, not
  finding it in the tarball, skipped that section silently — so a test that
  looked as though it had checked cross-language parity had not. Split: the
  self-contained half stays in the tarball, `tests/golden.R` is excluded from it
  and runs in CI from the repository root, where it fails loudly instead.
- `bindings/node/package.json` listed `npm` in `files`, packing the per-platform
  stub directory into the main tarball, and none of the seven npm packages named
  the licence texts `release.yml` stages beside them — so npm packed the binary
  alone.
- `examples/data/cases/sma-crossover-01.json` kept a stale `expected_hash` after
  an earlier engine bump re-blessed `cases/` and `golden/` but not the runnable
  copy. The C and C++ examples were the only jobs that noticed, failing with
  `the case did not reproduce`.
- The NuGet Dependabot entry pointed at `bindings/csharp/WickraVerify.Tests`, a
  path from a sibling repository that does not exist here, so it silently
  matched nothing — the repository has never received a NuGet update PR. It now
  points at `WickraBenchmark.Tests`.
- `.github/requirements/ci-dev.txt` was hash-locked, committed, and read by
  nothing: the Python job installed `maturin pytest` unpinned instead. It could
  not have been wired as it stood — it pinned pytest 9.1.1, which requires
  Python 3.10, while the matrix includes 3.9. It is now split into
  `ci-dev-py39.txt` (no pytest at all) and `ci-dev-py3.txt`, both installed with
  `--require-hashes`. No module in `bindings/python/tests` imports pytest, so
  the 3.9 row runs the same eight tests through `run_without_pytest.py` rather
  than pinning a pytest 8.x below the fix for GHSA-6w46-j5rx-g56g.
- `js-yaml` 4.3.0 (GHSA-5p4m-2wfm-xmqj, CVSS 7.5), a transitive dev dependency
  of `@napi-rs/cli` in the Node binding's lockfile. Found by osv-scanner on the
  first run after it was wired in — `cargo deny` cannot see an npm lockfile at
  all, which is the gap that wiring closed.
- `deny.toml` allowed crate sources from the `wickra-lib` GitHub org, explaining
  it as "the exchange facade is consumed as a git dependency". That is
  `wickra-exchange`'s rationale, and since the engine moved to crates.io there is
  no git source left at all — cargo-deny reported "no crate source fell under
  this organization".
- `osv-scanner.toml` was committed configuration that no workflow ever loaded.
  `cargo deny` only sees the Rust graph; osv-scanner reads every other lockfile
  in the tree — npm, pip, maven, nuget, go — which is where the other nine
  language surfaces get their dependencies.
- C# was the only binding with two READMEs: a developer-facing one and a nested
  package one, with the csproj packing the nested copy. Every other binding has
  exactly one at `bindings/<lang>/README.md` that serves both. Consolidated to
  match, and verified with `dotnet pack` that the surviving file is what lands
  in the `.nupkg`.
- `examples/node/package-lock.json` recorded `@napi-rs/cli ^3.7.2` while the
  binding it links declares `^3.7.4`: a Dependabot bump reached the binding and
  not the example's lockfile, and nothing watched it.
- The dataset-manifest job installed `blake3` unpinned. That job is what stands
  between an edited dataset and a silently changed case hash, so its checker now
  comes from a hash-locked `manifest.txt`.
- Four documents and two config files described a different product: the bug
  report, pull request, `GOVERNANCE` and `SUPPORT` templates asked for a
  `ScanSpec` and a sample universe (`wickra-screener` concepts), `clippy.toml`
  allowed `ScanSpec` as a doc identifier, and `deny.toml` excepted
  `webpki-roots` for a TLS stack this crate does not have — it is not in the
  dependency graph at all.

[Unreleased]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.1.5...v0.2.0
[0.1.5]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-benchmark/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-benchmark/releases/tag/v0.1.0
