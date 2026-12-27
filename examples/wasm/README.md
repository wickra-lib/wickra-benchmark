# Wickra Benchmark WASM examples

`run.cjs` recomputes `sma-crossover-01` with the
[WebAssembly build](../../bindings/wasm) under Node. The hash it checks is the one the
native runner froze, so this is also the proof that a browser would find the same.

## Build

```bash
wasm-pack build bindings/wasm --target nodejs
```

## Run

```bash
node examples/wasm/run.cjs
```

In a page, `fetch` the two files instead of reading them from disk; the command
stays the same.

## See also

- [`examples/node/run.js`](../node/run.js) — the same steps with the native addon.
- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — which build for which bundler.
