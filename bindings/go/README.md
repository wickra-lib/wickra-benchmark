<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-benchmark-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — Go

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Go. `go get github.com/wickra-lib/wickra-benchmark-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

`go test` a trading engine against fifteen frozen backtests: load a case, recompute
it, and fail if the report or its hash is not the published one.

## Install

```bash
go get github.com/wickra-lib/wickra-benchmark-go
# The runner is compiled into the module; Go only needs cgo and a C compiler.
# On Windows wickra_benchmark.dll goes next to the test binary or on PATH.
```

### Building from this repository (contributors)

```bash
cargo build -p wickra-benchmark-c --release
mkdir -p bindings/go/lib/linux_amd64                 # match your GOOS_GOARCH
cp target/release/libwickra_benchmark.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...                      # replays golden/commands/
```

## Quick start

`strategySpec`, `expectedReport` and `candles` are whatever `encoding/json` can
marshal, a `json.RawMessage` straight from the case file included:

```go
package main

import (
    "encoding/json"
    "fmt"

    wickra "github.com/wickra-lib/wickra-benchmark-go"
)

func main() {
    b := wickra.New()
    defer b.Close()

    runCase := map[string]any{
        "cmd": "run_case",
        "case": map[string]any{
            "id":            "sma-crossover-01",
            "strategy":      strategySpec, // a wickra-backtest StrategySpec
            "dataset_ref":   "sma-uptrend.csv",
            "expected":      expectedReport,
            "expected_hash": expectedHash,
        },
        "data": candles,
    }
    cmd, _ := json.Marshal(runCase)
    out, err := b.Command(string(cmd))
    if err != nil {
        panic(err)
    }
    fmt.Println(out) // the full CaseResult as JSON
}
```

### Commands

The fields of `run_case`, `run_suite`, `list_cases` and `version` are in
[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope).
A drifted report leaves `err` nil: test `passed` and `hash_match` in the answer.

## Benchmark

Looping over ten cases in Go costs more than sending them together. As one suite
they take 0.78 ms, and a hundred take 4.3 ms, because the core works on them in
parallel ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://benchmark.wickra.org/api/go>
- **Example:** [`examples/go/run.go`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/go/run.go)
- **The price series and their checksums:** [DATASETS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/DATASETS.md)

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
