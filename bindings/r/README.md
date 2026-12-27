<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — R

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for R. `install.packages("wickrabenchmark", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

For a paper or a package whose backtests should still come out next year: recompute
a frozen case in R and compare report and hash.

## Install

From r-universe:

```r
install.packages("wickrabenchmark", repos = "https://wickra-lib.r-universe.dev")
```

That needs a C compiler (Rtools on Windows) and fetches the runner by itself. A
runner from your own checkout is used when these two variables are set:

```sh
cargo build -p wickra-benchmark-c            # build the native C ABI library
export WKBENCH_INC=/path/to/bindings/c/include
export WKBENCH_LIB=/path/to/target/release
R CMD INSTALL bindings/r
```

At run time the loader must find the shared library
(`LD_LIBRARY_PATH` / `DYLD_LIBRARY_PATH`, or `PATH` on Windows).

## Quick start

Everything goes through a benchmark handle driven by JSON commands — the same
command protocol every Wickra binding shares.

```r
library(wickrabenchmark)

bench <- wkbench_new()

run_case <- paste0(
  '{"cmd":"run_case","case":{',
  '"id":"sma-crossover-01",',
  '"strategy":', strategy_spec, ',',              # a wickra-backtest StrategySpec
  '"dataset_ref":"sma-uptrend.csv",',
  '"expected":', expected_report, ',',
  '"expected_hash":"', expected_hash, '"},',
  '"data":', candles, '}'
)
result <- wkbench_command(bench, run_case)
cat(result)  # the full CaseResult as JSON
```

### Commands

[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope)
has the other commands, `run_suite` among them. Do not wait for an R error when a
report has drifted: look for `"passed":true` and `"hash_match":true` in the string.

## Benchmark

Per case the core needs about 78 µs in a suite of ten and 38 µs in one of a
thousand, on sixteen cores. R contributes one `.Call`
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://benchmark.wickra.org/api/r>
- **Example:** [`examples/r/run.R`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/r/run.R)
- **The strategies in words:** [`cases/README.md`](https://github.com/wickra-lib/wickra-benchmark/blob/main/cases/README.md)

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
