# Wickra Benchmark examples — Go

`run.go` puts the case file unparsed into the command, turns the 80 rows of the CSV
into candles, and asks the [Go binding](../../bindings/go) whether the report comes out as
frozen. The binding of this checkout wants its library first:

```bash
cargo build -p wickra-benchmark-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_benchmark.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.go` | Fails the process unless `passed` and `hash_match` are both true. |
