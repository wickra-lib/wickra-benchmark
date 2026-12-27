# Wickra Benchmark examples — C#

`Run/Program.cs` reads `sma-crossover-01.json` and its CSV from
[`../data/`](../data), sends one `run_case` through the
[C# binding](../../bindings/csharp) and checks both booleans. The runner it loads is
the one you build here:

```bash
cargo build -p wickra-benchmark-c
```

## Run

```bash
dotnet run --project examples/csharp/Run/Run.csproj -c Release
```

## The examples

| Example | What it does |
|---------|--------------|
| `Run/Program.cs` | Ends with `REPRODUCED (passed + hash_match)`. CI runs it on every change. |
