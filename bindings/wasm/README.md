<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/npm.svg)](https://www.npmjs.com/package/wickra-benchmark-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — WASM

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for WASM. `npm install wickra-benchmark-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

A published backtest that the reader's own browser recomputes: put a case and its
candles on a page, call `run_case`, and show whether report and hash agree.

The suite runs sequentially under WASM (no thread pool in a browser sandbox),
which is byte-identical to the native parallel run — the exact cross-language
golden check.

## Install

```bash
npm install wickra-benchmark-wasm   # the bundler build; Vite needs vite-plugin-wasm for it
```

### Building from this repository (contributors)

```sh
wasm-pack build --target web      # for browsers / bundlers
wasm-pack build --target nodejs   # for Node.js
```

The `pkg/` output (the `.wasm` binary plus the JS glue and TypeScript types) is
generated, not committed.

## Quick start

With the npm package; a page without a bundler uses the `web` build and awaits its
default export first.

```js
import { Benchmark } from "wickra-benchmark-wasm";

const bench = new Benchmark(); // stateless: case, suite and data arrive per command

const runCase = {
  cmd: "run_case",
  case: {
    id: "sma-crossover-01",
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

They are the Node addon's: `run_case`, `run_suite`, `list_cases`, `version`, as
[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope)
describes them. Wrap `command` in a `try` only against text that is no JSON; a
visitor's broken strategy arrives as `"ok":false` with its reason.

## Benchmark

There is none for WebAssembly. The figures in
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md)
are native, and the ones above ten cases gain from threads a page does not have.

## Documentation

- **WebAssembly API page:** <https://benchmark.wickra.org/api/wasm>
- **Example:** [`examples/wasm/run.cjs`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/wasm/run.cjs), for Node
- **Cases to embed:** [`cases/`](https://github.com/wickra-lib/wickra-benchmark/tree/main/cases) with [`datasets/`](https://github.com/wickra-lib/wickra-benchmark/tree/main/datasets)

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
