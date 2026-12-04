# cli

NoETL command line interface. The Rust crate name is `noetl`.

- Repository: <https://github.com/noetl/cli>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/cli>
- Rows go in `components/cli/<version>/results.csv`. The component name is `cli`, not `noetl`. The `noetl` directory is the historical monorepo.

No result rows are recorded yet. `v6.4.5` was a tag on 2026-12-04.

## What is tracked

Build, Cargo, test, image, and `binary_size_bytes` from the [glossary](Metrics-Glossary), when measured. The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 found no `[[bench]]` targets. The test workflow it read is `cargo build`, `cargo test`, and `cargo clippy` for the workspace.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 60 runs, 4 failures (6.67%), median 133 seconds, maximum 1349 seconds. No documented caveat rows. The maximum row is workflow `release-cli`, run [46455443145](https://github.com/noetl/cli/actions/runs/46455443145), conclusion success. Not a bench result.
