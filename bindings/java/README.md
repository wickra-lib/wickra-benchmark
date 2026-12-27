<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-benchmark)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — Java

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Java. `org.wickra:wickra-benchmark` — prebuilt native library inside the jar, no JNI, no system dependencies.**

For a JUnit test that an engine upgrade changed no result: fifteen strategies with
their price series, the reports they must give, and the hash of each report.

## Requirements

- **Java 22 or later.** The runner is native code called through `java.lang.foreign`,
  hence the flag shown below.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-benchmark</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-benchmark:0.2.3")
```

## Quick start

The parts of a case are JSON already when you read them from its file, so they can
be concatenated as they are:

```java
import org.wickra.benchmark.Benchmark;

try (Benchmark bench = new Benchmark()) {
    String runCase = "{"
        + "\"cmd\":\"run_case\",\"case\":{"
        + "\"id\":\"sma-crossover-01\","
        + "\"strategy\":" + strategySpec + ","          // a wickra-backtest StrategySpec
        + "\"dataset_ref\":\"sma-uptrend.csv\","
        + "\"expected\":" + expectedReport + ","
        + "\"expected_hash\":\"" + expectedHash + "\"},"
        + "\"data\":" + candles
        + "}";
    String result = bench.command(runCase);
    System.out.println(result); // the full CaseResult as JSON
}
```

FFM needs native access enabled at runtime:

```sh
java --enable-native-access=ALL-UNNAMED ...
```

To test a runner you built with `cargo build -p wickra-benchmark-c` rather than the
one in the jar, add `-Dnative.lib.dir=target/debug`.

### Commands

Besides `run_case` there are `run_suite`, `list_cases` and `version`, see
[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope).
An unknown command or a broken case is no exception but an answer with
`"ok":false`; assert on the text you get.

## Benchmark

The runner does 12 900 cases a second in a suite of ten and 26 300 in one of a
thousand, 128 bars per case, on a Ryzen 9 9950X. Why it levels off there is
explained in [BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md).

## Documentation

- **Java API page:** <https://benchmark.wickra.org/api/java>
- **Example:** [`examples/java/Run.java`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/java/Run.java)
- **Adding a case of your own:** [Cookbook.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/Cookbook.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-benchmark/blob/main/SECURITY.md>.

## Disclaimer

`wickra-benchmark` is research and engineering tooling, not financial advice. A
passing case attests only that a report is the deterministic result of a given
strategy over given data — it makes no claim about the quality, profitability or
future performance of any strategy, nor about whether the data is representative
of any market. Trading carries risk; you are responsible for your own decisions.
`wickra-benchmark` is free software you run yourself: no hosted service, no data
collection, no warranty.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-benchmark/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-benchmark/blob/main/LICENSE-MIT) at your option.
