# ehgraph (HGraph)

EHGraph, also called HGraph. Event Horizon Graph Database.

- Repository: <https://github.com/noetl/ehgraph>
- Results folder: <https://github.com/noetl/benchmarks/tree/main/components/ehgraph>
- Rows go in `components/ehgraph/<version>/results.csv`. The `component` column is `ehgraph`.

ehgraph had no git tags on 2026-12-04. The first measurement of commit `f200516d2f321082e5d6152d1a607f4b96d65718` is [`unreleased-f200516d2f32`](https://github.com/noetl/benchmarks/blob/main/components/ehgraph/unreleased-f200516d2f32/results.csv).

## 2026-12-04 on MS-A2

56 success rows from the later toolchain reinstall (rustc 1.99.1). The same machine columns as ehdb: `ms-a2`, `amd64`, `AMD Ryzen 9 9955HX 16-Core Processor`, 32 logical CPUs, RAM `64.950525952` GB.

`cargo bench -p ehgraph --bench perf --no-run` is `cargo_bench_compile_s` **14.95** seconds. The 50,000-element run wall time is `bench_wall_s` **1.91** seconds (49998 elements reported). The 1,000,000-element run wall time is `bench_wall_s` **39.72** seconds (999999 elements reported). Process peak RSS for that 1,000,000-element run is `rss_peak_bytes` **5912780800**, from `source_kib=5774200` times 1024. The collection notes describe that peak as 5.51 GiB; the CSV keeps the byte conversion.

The harness reports only p50 and p95. There is no p99, no index-build time, and no on-disk storage size. `graph.neighbors right after a write` at `--elements 1000000` is p50 `1658.625816` ms and p95 **`1792.4430679999998` ms** against the harness target `2000.0` ms. `1792.4430679999998 / 2000` = `0.8962215339999999`, about 90% of that target. `regressed=false` in the source notes.

The resident-graph figure at 1,000,000 elements is `1037.4852764852765` B/element for both p50 and p95. That number is the harness estimate, not the process RSS.

The earlier missing-toolchain failure (exit 101) and the exit-127 path error are written in [`NOTES.md`](https://github.com/noetl/benchmarks/blob/main/components/ehgraph/unreleased-f200516d2f32/NOTES.md). They are not rows.

## What is tracked

Build, test, and image metrics from the [glossary](Metrics-Glossary) apply when measured. The graph names are `insert_eps` for element load, `query_latency_*` for point reads, `traversal_latency_*` for neighborhood and subgraph walks, `replay_s`, `startup_s`, `index_build_s`, and `concurrent_query_*`.

The [bench survey](https://github.com/noetl/benchmarks/blob/main/docs/bench-survey.md) of 2026-12-01 (default branch `f200516d2f321082e5d6152d1a607f4b96d65718`) found one bench, `crates/ehgraph/benches/perf.rs`, a custom wall-clock harness rather than criterion. The survey's reading of CI: the bench job runs `cargo bench -p ehgraph --bench perf` with `--elements 50000` and `--check`, `continue-on-error: true`. The survey names the missing index-build case, and says the documented targets assume 10^6 elements while CI runs 50,000. Those are statements about the harness and the workflow, not rows in this repository.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 20 runs, 2 failures (10.00%), median 114 seconds, maximum 126 seconds. No documented caveat rows. Not a bench result.
