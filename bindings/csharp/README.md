<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/nuget.svg)](https://www.nuget.org/packages/Wickra.Benchmark)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — C#

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for C#. `dotnet add package Wickra.Benchmark` — prebuilt native library, no system dependencies.**

Check from .NET that fifteen published backtests still give the reports they were
published with, or pin backtests of your own the same way.

It calls the ABI through P/Invoke and returns the core's canonical JSON string
verbatim, so its responses are byte-identical to the Rust, Python, Node.js,
WASM, C/C++, Go, Java and R bindings: one runner behind every language.

## Install

```bash
dotnet add package Wickra.Benchmark     # .NET 8 or later
```

### Building from this repository (contributors)

Requires the .NET 8 SDK and the native library, built from the C-ABI crate:

```bash
cargo build -p wickra-benchmark-c --release  # -> target/release
dotnet test bindings/csharp/WickraBenchmark.Tests/WickraBenchmark.Tests.csproj
```

The test project copies the native library next to the test assembly; for your
own app, ensure `wickra_benchmark.dll` / `.so` / `.dylib` is on the load path.

The golden test replays every envelope in
[`golden/commands/`](https://github.com/wickra-lib/wickra-benchmark/tree/main/golden/commands)
and asserts the response equals
[`golden/expected/`](https://github.com/wickra-lib/wickra-benchmark/tree/main/golden/expected)
byte for byte. That is the cross-language parity check — the same assertion runs
in all ten languages.

## Quick start

A case carries its own expectation, so one call answers the question. Anonymous
objects serialise to the right JSON; note the `@case`:

```csharp
using System.Text.Json;
using Wickra.Benchmark;

using var bench = new Benchmark();

var runCase = new
{
    cmd = "run_case",
    @case = new
    {
        id = "sma-crossover-01",
        strategy = strategySpec,      // a wickra-backtest StrategySpec
        dataset_ref = "sma-uptrend.csv",
        expected = expectedReport,
        expected_hash = expectedHash,
    },
    data = candles,
};
string outJson = bench.Command(JsonSerializer.Serialize(runCase));
Console.WriteLine(outJson); // the full CaseResult as JSON
```

`Benchmark` owns a native handle, so dispose it — `using` or `Dispose()`.

### Commands

`run_case`, `run_suite`, `list_cases` and `version` are laid out in
[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope);
a ready-made request of each kind to copy is in
[`golden/commands/`](https://github.com/wickra-lib/wickra-benchmark/tree/main/golden/commands).
`Command` throws only if the call itself failed. Read `passed` and `hash_match`,
and `ok` for a case it could not run.

## Benchmark

A suite of a thousand cases, 128 bars each, runs in 38 ms on sixteen cores, 26 300
cases a second. Hand them over as one `run_suite`; the core spreads them over the
threads ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://benchmark.wickra.org/api/csharp>
- **Example:** [`examples/csharp/Run/Program.cs`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/csharp/Run/Program.cs)
- **What a case is:** [CASES.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/CASES.md)
- **The engine behind it:** [wickra-backtest](https://github.com/wickra-lib/wickra-backtest), at the version `engine_version` names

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
