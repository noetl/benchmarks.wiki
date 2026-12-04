# catalog

Event-sourced catalog of NoETL internal resources, persisted through EHDB.

- Repository: <https://github.com/noetl/catalog>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/catalog>
- Rows go in `components/catalog/<version>/results.csv`.

No result rows are recorded yet. Catalog lookup latency is a metric name (`catalog_lookup_latency_p50_ms` and the p95 and p99 names) even though this repository has no measured lookup row yet. The bench survey did not find a point-lookup bench in ehdb's `ehdb-catalog` crate either; `snapshots` there measures snapshot commit.

## What is tracked

Build, Cargo, test, and the `catalog_lookup_latency_*` names from the [glossary](Metrics-Glossary), when measured. The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 found no `[[bench]]` targets in this repo. Its CI workflow lints with `cargo clippy --all-targets`. NOTES records `release-catalog` with zero completed runs in the snapshot, and one completed `Semantic Release` run whose conclusion was failure. Those facts are about the Actions export, not a performance result.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 21 runs, 2 failures (9.52%), median 63 seconds, maximum 194 seconds. No documented caveat rows. Not a bench result.
