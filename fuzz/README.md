# Fuzzing Wickra Benchmark

Cases are meant to be passed around, so the runner has to survive any file that calls
itself one. Four [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html)
targets: two parse, one runs, one goes through the door the bindings use.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # what the fuzz job of ci.yml uses
```

## Targets

| Target | What it exercises |
| --- | --- |
| `case_parse` | The case parsing surface: arbitrary bytes are parsed as a `BenchmarkCase` from both JSON and TOML. |
| `suite_parse` | The suite parsing surface: arbitrary bytes are parsed as a `Suite` from both JSON and TOML. |
| `run_case` | The run contract with genuine inputs. |
| `command_json` | The FFI command boundary — the surface every language binding forwards verbatim. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu case_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu suite_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu run_case
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu command_json
```

For a quick look, and in CI, 30 seconds per target are enough:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu case_parse -- -max_total_time=30
```

A nonsensical case has to be turned down with a message. It must neither crash the
runner nor, worse for a benchmark, come out as reproduced.
