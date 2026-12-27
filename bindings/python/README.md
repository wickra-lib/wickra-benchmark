<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Benchmark — a reproducible, golden-verified benchmark suite for quant backtests, recomputable byte-for-byte in ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/ci.svg)](https://github.com/wickra-lib/wickra-benchmark/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-benchmark)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/pypi.svg)](https://pypi.org/project/wickra-benchmark/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-benchmark/license.svg)](https://github.com/wickra-lib/wickra-benchmark#license)

# Wickra Benchmark — Python

---

**Part of the [Wickra ecosystem](https://github.com/wickra-lib) — for Python. `pip install wickra-benchmark` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Publish a backtest so that others can check it: strategy, candles, report and hash
in one JSON file, recomputed on the reader's machine in a single call. Fifteen such
cases come with the repository.

## Install

```bash
pip install wickra-benchmark     # CPython 3.9 or newer, no dependencies
```

## Quick start

`json.load` a file of `cases/` for `case`, and turn the rows of its CSV into dicts for
`candles`; `run.py` in the examples does both:

```python
import json
from wickra_benchmark import Benchmark

bench = Benchmark()  # stateless: the case, suite and data arrive with each command

case = {
    "id": "sma-crossover-01",
    "description": "SMA crossover on a deterministic uptrend",
    "strategy": {...},                       # a wickra-backtest StrategySpec
    "dataset_ref": "sma-uptrend.csv",
    "expected": {...},                       # the frozen BacktestReport
    "expected_hash": "b3aa...",              # blake3 of its canonical form
}
candles = [{"time": ..., "open": ..., "high": ..., "low": ..., "close": ..., "volume": ...}, ...]

result = json.loads(bench.command(json.dumps({"cmd": "run_case", "case": case, "data": candles})))
print("passed" if result["passed"] and result["hash_match"] else "failed")
```

### Commands

What `run_case`, `run_suite`, `list_cases` and `version` take is listed in
[REPRODUCING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/REPRODUCING.md#the-command-envelope).
A string that is not a command raises `ValueError`. Everything past that point,
also a strategy the engine rejects, is in the dict you get back.

## Benchmark

About 38 µs per case when a thousand run together on a 16-core desktop, 78 µs in a
suite of ten. Parsing your JSON in Python is not part of these figures. Method:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/BENCHMARKS.md).

## Documentation

- **Python API page:** <https://benchmark.wickra.org/api/python>
- **Example:** [`examples/python/run.py`](https://github.com/wickra-lib/wickra-benchmark/blob/main/examples/python/run.py)
- **Why hashes match across languages:** [HASHING.md](https://github.com/wickra-lib/wickra-benchmark/blob/main/docs/HASHING.md)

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
