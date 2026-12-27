# Wickra Benchmark examples — R

`run.R` reads one case and one CSV from [`../data/`](../data) and recomputes the
backtest with `wkbench_command`. Any installed `wickrabenchmark` will do. To use the
[binding](../../bindings/r) and the runner of this checkout:

```bash
cargo build -p wickra-benchmark-c --release
export WKBENCH_INC="$PWD/bindings/c/include" WKBENCH_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKBENCH_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/run.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.R` | Stops with an error unless the case reproduces, which is what you want from `R CMD check` as well. |
