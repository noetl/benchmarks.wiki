# ehgraph (HGraph)

EHGraph, also called HGraph. Event Horizon Graph Database.

- Repository: <https://github.com/noetl/ehgraph>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/ehgraph>
- Rows go in `components/ehgraph/<version>/results.csv`. The `component` column is `ehgraph`.

No result rows are recorded yet. ehgraph had no git tags on 2026-12-04, so a measurement of an untagged commit uses `unreleased-` plus the first 12 hex digits of the commit SHA.

## What is tracked

Build, test, and image metrics from the [glossary](Metrics-Glossary) apply when measured. The graph names are `insert_eps` for element load, `query_latency_*` for point reads, `traversal_latency_*` for neighborhood and subgraph walks, `replay_s`, `startup_s`, `index_build_s`, and `concurrent_query_*`.

The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 (default branch `f200516d2f321082e5d6152d1a607f4b96d65718`) found one bench, `crates/ehgraph/benches/perf.rs`, a custom wall-clock harness rather than criterion. The survey's reading of CI: the bench job runs `cargo bench -p ehgraph --bench perf` with `--elements 50000` and `--check`, `continue-on-error: true`. The survey names the missing index-build case, and says the documented targets assume 10^6 elements while CI runs 50,000. Those are statements about the harness and the workflow, not rows in this repository.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 20 runs, 2 failures (10.00%), median 114 seconds, maximum 126 seconds. No documented caveat rows. Not a bench result.
