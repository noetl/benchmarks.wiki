# gateway

NoETL gateway.

- Repository: <https://github.com/noetl/gateway>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/gateway>
- Rows go in `components/gateway/<version>/results.csv`.

No result rows are recorded yet.

## What is tracked

Build, test, and image metrics from the [glossary](Metrics-Glossary), when measured. The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 found no benches and no perf docs in the tree it walked. CI there is `cargo build`, `cargo test`, and `cargo clippy`.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 61 runs, 3 failures (4.92%). Median of all rows 143 seconds, maximum 18763239 seconds. One Copilot caveat row is excluded from the second pair: median 136 seconds, maximum 422 seconds. Not a bench result.
