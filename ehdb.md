# ehdb (HDB)

EHDB, also called HDB. Arrow-native distributed database and catalog platform.

- Repository: <https://github.com/noetl/ehdb>
- Results folder: <https://github.com/noetl/benchmarks/tree/main/components/ehdb>
- Rows go in `components/ehdb/<version>/results.csv`. The `component` column is `ehdb`. HDB is the alias, not the directory name.

Release tags use the `v<major>.<minor>.<patch>` form. Commit `d9a22561383a24c8ae8648c33a0794d5de40f439` is not one of them (`v0.16.0` and `v0.15.1` point at other commits), so the first measurement is [`unreleased-d9a22561383a`](https://github.com/noetl/benchmarks/blob/main/components/ehdb/unreleased-d9a22561383a/results.csv).

## 2026-12-04 on MS-A2

190 rows, recorded 2026-12-04, toolchain 1.99.0. `machine_name` is `ms-a2` (host `kadyapam-MS-A2`), `machine_arch` `amd64`, `machine_cpu` `AMD Ryzen 9 9955HX 16-Core Processor`, `machine_cores` 32 (lscpu `CPU(s)`: 16 cores, 2 threads), `machine_ram_gb` `64.950525952` (`MemTotal` 63428248 kB times 1024, divided by 1000000000).

`cargo bench --workspace --no-run` is `cargo_bench_compile_s` **24.21** seconds. The file also has 9 `bench_wall_s` rows, 10 `rss_peak_bytes` rows, and 10 `cpu_user_s` rows. Criterion output is 102 `time_mean` rows (76 in ms, 23 in us, 2 in s, 1 in ns) and 58 throughput rows (30 `Kelem/s`, 26 `Melem/s`, 2 `MiB/s`). Values are copied as printed.

15 rows, the `local_store` and `reference_models` commands, carry the source CAUTION: they overlapped unrelated load from two `bdrop.py` jobs using about 27 cores. Treat those rows as contaminated. Details are in [`NOTES.md`](https://github.com/noetl/benchmarks/blob/main/components/ehdb/unreleased-d9a22561383a/NOTES.md).

## What is tracked

Build, test, image, and cluster metrics from the [glossary](Metrics-Glossary) apply when they are measured. The HDB-specific names are `ingest_eps`, `insert_eps`, the `query_latency_p50_ms` / `p95` / `p99` trio, `catalog_lookup_latency_*`, `storage_bytes_per_million`, `startup_s`, `replay_s`, `index_build_s`, and the `concurrent_query_*` names.

The [bench survey](https://github.com/noetl/benchmarks/blob/main/docs/bench-survey.md) of 2026-12-01 (default branch `d9a22561383a24c8ae8648c33a0794d5de40f439`) is a presence survey, not a result table. It recorded criterion benches: 10 `[[bench]]` targets across 7 crates. CI compiles workspace benches and executes `ehdb-feed` `drain` only. Gaps it names: no catalog point-lookup bench, no index-build bench, multi-node ingest not measured, and the other cargo benches not executed in CI.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01), which is workflow duration, not a bench: 60 runs, 3 failures (5.00%), median 249 seconds, maximum 342 seconds. No documented caveat rows are in this repo, so the all-rows and excluding-caveats figures match. Do not copy these into `results.csv` as `build_clean_s`.
