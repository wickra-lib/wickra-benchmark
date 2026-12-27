<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/npm.svg)](https://www.npmjs.com/package/wickra-benchmark)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — Node.js

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Node.js. `npm install wickra-benchmark` — prebuilt native binary, no system dependencies.**

Is a backtest reproducible? Fifteen cases, each a strategy, a price series and the
report that has to come out, say so for the Wickra engine; `run_case` says it for
one of yours.

## Install

```bash
npm install wickra-benchmark     # Node.js 22 or newer
```

## Quick start

`require("./cases/sma-crossover-01.json")` gives the `case` object below as it
stands; the candles come from its CSV:

```js
const { Benchmark } = require("wickra-benchmark");

const bench = new Benchmark(); // stateless: case, suite and data arrive per command

const runCase = {
  cmd: "run_case",
  case: {
    id: "sma-crossover-01",
    description: "SMA crossover on a deterministic uptrend",
    strategy: {/* a wickra-backtest StrategySpec */},
    dataset_ref: "sma-uptrend.csv",
    expected: {/* the frozen BacktestReport */},
    expected_hash: "b3aa...",
  },
  data: [/* candles */],
};

const result = JSON.parse(bench.command(JSON.stringify(runCase)));
console.log(result.passed && result.hash_match ? "passed" : "failed");
```

### Commands

[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope)
describes the four of them. The addon reads no files, so `run_suite` wants every
price series inline, as `datasets: { "sma-uptrend.csv": [...] }`. JSON that does not
parse makes `command` throw; a case that cannot run answers `"ok":false`.

## Benchmark

One case is a backtest over 128 bars and a blake3 hash, and a hundred of them take
4.26 ms together in the core
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md)).
What `JSON.stringify` needs for the candles comes on top and is not measured.

## Documentation

- **API page:** <https://benchmark.wickra.org/api/node>
- **Example:** [`examples/node/run.js`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/node/run.js)
- **All fifteen cases:** [`cases/`](https://github.com/wickra-lib/wickra-benchmark/tree/main/cases), explained in [CASES.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/CASES.md)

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
