# server

Control plane API (HTTP and gRPC), orchestration, scheduling, and dispatch.

- Repository: <https://github.com/noetl/server>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/server>
- Rows go in `components/server/<version>/results.csv`.

No result rows are recorded yet. `v3.165.5` was a tag on 2026-12-04.

## What is tracked

Build, Cargo, test, image, cluster, and resource metrics from the [glossary](Metrics-Glossary), when measured. The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 found no `benches/` directory and no `[[bench]]` targets. The test workflow it read is `cargo build`, `cargo test`, and `cargo clippy`.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 63 runs, 2 failures (3.17%), median 222 seconds, maximum 4498 seconds. No documented caveat rows. The maximum row is workflow `release-server`, run [43060037557](https://github.com/noetl/server/actions/runs/43060037557), conclusion success. Not a bench result.
