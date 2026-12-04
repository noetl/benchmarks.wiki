# tools

Tool and plugin crate (http, postgres, duckdb, python, and others).

- Repository: <https://github.com/noetl/tools>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/tools>
- Rows go in `components/tools/<version>/results.csv`.

No result rows are recorded yet.

## What is tracked

Build, Cargo, and test metrics from the [glossary](Metrics-Glossary), when measured. The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 found no `benches/` directory and no `[[bench]]` target. It did find a hand-run example, `examples/bench_task_sequence.rs`, which the test workflow does not run. There is no row in this repository from that example.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 60 runs, 1 failure (1.67%), 1 cancelled, median 78.5 seconds, maximum 226 seconds. No documented caveat rows. The `.5` median is the mean of the two central durations (60 is even). Not a bench result.
