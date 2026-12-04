# ehdb (HDB)

EHDB, also called HDB. Arrow-native distributed database and catalog platform.

- Repository: <https://github.com/noetl/ehdb>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/ehdb>
- Rows go in `components/ehdb/<version>/results.csv`. The `component` column is `ehdb`. HDB is the alias, not the directory name.

No result rows are recorded yet. A version directory is added with the first measured row. Release tags use the `v<major>.<minor>.<patch>` form; `v0.15.1` was a tag on 2026-12-04.

## What is tracked

Build, test, image, and cluster metrics from the [glossary](Metrics-Glossary) apply when they are measured. The HDB-specific names are `ingest_eps`, `insert_eps`, the `query_latency_p50_ms` / `p95` / `p99` trio, `catalog_lookup_latency_*`, `storage_bytes_per_million`, `startup_s`, `replay_s`, `index_build_s`, and the `concurrent_query_*` names.

The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 (default branch `d9a22561383a24c8ae8648c33a0794d5de40f439`) is a presence survey, not a result table. It recorded criterion benches: 10 `[[bench]]` targets across 7 crates. CI compiles workspace benches and executes `ehdb-feed` `drain` only. Gaps it names: no catalog point-lookup bench, no index-build bench, multi-node ingest not measured, and the other cargo benches not executed in CI.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01), which is workflow duration, not a bench: 60 runs, 3 failures (5.00%), median 249 seconds, maximum 342 seconds. No documented caveat rows are in this repo, so the all-rows and excluding-caveats figures match. Do not copy these into `results.csv` as `build_clean_s`.
