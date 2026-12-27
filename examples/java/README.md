# Wickra Benchmark examples — Java

One class, `Run.java`, which recomputes `sma-crossover-01` from
[`../data/`](../data) through the [Java binding](../../bindings/java):

```bash
cargo build -p wickra-benchmark-c
mvn -f bindings/java/pom.xml -q package -DskipTests
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Run.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir=target/debug \
     -cp "bindings/java/target/classes:examples/java/out" Run
```

On Windows the class path separator is `;`. CI runs these lines on three systems.

## The examples

| Example | What it does |
|---------|--------------|
| `Run.java` | Builds the command as a string, since the JDK has no JSON writer, and looks for both booleans in the answer. |
