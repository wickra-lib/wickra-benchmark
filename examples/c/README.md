# Wickra Benchmark — C / C++ examples

Recompute `sma-crossover-01` without a JSON library: `run.c` pastes the case file
into the command, builds the candle array from the CSV with `sscanf`, and searches
the answer for its two `true`s. `run.cpp` does it with
[`wickra_benchmark.hpp`](../../bindings/c/include/wickra_benchmark.hpp).

## Build the library

From the workspace root:

```sh
cargo build -p wickra-benchmark-c --release
```

CMake hands the path of `examples/data/` to the programs as `DATA_DIR`; with a
compiler of your own, add `-DDATA_DIR='"examples/data"'`.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/run.c -DDATA_DIR=\"examples/data\" -I bindings/c/include -L target/release -lwickra_benchmark -lm -o run
LD_LIBRARY_PATH=target/release ./run        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/run.c -DDATA_DIR=\"examples/data\" -I bindings/c/include target/release/wickra_benchmark.dll -lm -o run.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.c` | A minimal C example: load a curated benchmark case and its dataset, recompute |
| `run.cpp` | A minimal C++ example: load a curated benchmark case and its dataset, recompute the report with the wickra-benchmark C ABI, and assert it reproduces — both `passed` (the report matches the frozen expe |

## Usage shape

The exit code is the verdict: 0 if the case reproduced, 1 if not, so either program
can stand in a build script as it is. `ctest` adds `golden_test.c`, which compares
every kind of answer with `golden/expected/`. The functions are explained in
[`bindings/c/README.md`](../../bindings/c/README.md).
