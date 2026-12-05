# Metrics glossary

A metric name is lowercase `snake_case`. The same name means the same quantity on every component. The name does not include the version, the machine, or the architecture. Those are separate columns. See [Layout and schema](Layout-and-Schema).

The catalog in git is [`schema/metrics.csv`](https://github.com/noetl/benchmarks/blob/main/schema/metrics.csv). The longer naming note is [`schema/metrics.md`](https://github.com/noetl/benchmarks/blob/main/schema/metrics.md). The validator rejects a row whose metric is not in the catalog or whose unit does not match. This page lists the same 37 names. Adding a name is a pull request that updates the catalog and this page together; do not invent a number so a name has a value.

## Units

The name ends with the unit token, and the `unit` column repeats it.

| Name ends with | `unit` | Quantity |
| --- | --- | --- |
| `_s` | `s` | seconds |
| `_ms` | `ms` | milliseconds |
| `_bytes` | `bytes` | bytes |
| `_eps` | `eps` | events per second, or elements per second when the name is `insert_eps` |
| `_qps` | `qps` | queries per second |

`storage_bytes_per_million` is the exception: the denominator is in the name, and `unit` is still `bytes`.

Percentiles are part of the name (`query_latency_p50_ms`, `query_latency_p95_ms`, `query_latency_p99_ms`). Copy the percentile the tool printed. When the tool also names the statistic, copy that word into `notes` as `statistic=mean` or `statistic=median`.

Compare rows that share `component`, `metric`, `machine_name`, `machine_arch`, and `command`.

| `machine_name` | `machine_arch` | Machine |
| --- | --- | --- |
| `ms-a2` | `amd64` | MS-A2 AMD box |
| `mac-studio` | `arm64` | Mac Studio |

## Build times

| Metric | Unit | What it is |
| --- | --- | --- |
| `build_clean_s` | s | Wall-clock seconds of a clean build with no reused compilation cache. |
| `build_incremental_s` | s | Wall-clock seconds of an incremental rebuild. The command or notes name the file that was touched. |

## Rust and Cargo

Use `build_clean_s` or `build_incremental_s` for the build itself.

| Metric | Unit | What it is |
| --- | --- | --- |
| `cargo_check_s` | s | Wall-clock seconds of `cargo check`. |
| `cargo_clippy_s` | s | Wall-clock seconds of `cargo clippy`. |
| `cargo_bench_compile_s` | s | Wall-clock seconds to compile benches without executing them (`cargo bench --no-run`). |
| `binary_size_bytes` | bytes | Size in bytes of one built binary. Notes give the binary path. |

## Test durations

| Metric | Unit | What it is |
| --- | --- | --- |
| `test_unit_s` | s | Wall-clock seconds of the unit-test suite. |
| `test_integration_s` | s | Wall-clock seconds of the integration-test suite. |
| `test_e2e_s` | s | Wall-clock seconds of the end-to-end suite. |
| `test_all_s` | s | Wall-clock seconds of the full test command when the suites are not split. |

## Container images

| Metric | Unit | What it is |
| --- | --- | --- |
| `image_build_s` | s | Wall-clock seconds to build one container image. |
| `image_size_bytes` | bytes | Size in bytes of one container image. Notes name the image. |

## Podman and kind

`image_build_s` covers `podman build` and `docker build`.

| Metric | Unit | What it is |
| --- | --- | --- |
| `kind_cluster_create_s` | s | Wall-clock seconds for `kind create cluster` until the API server accepts requests. |
| `kind_load_image_s` | s | Wall-clock seconds to load one image into a kind node. |
| `pod_ready_s` | s | Wall-clock seconds from pod creation until the pod is Ready. Notes name the workload. |

## Resource usage

| Metric | Unit | What it is |
| --- | --- | --- |
| `rss_peak_bytes` | bytes | Peak resident set size in bytes during the measured command. |
| `cpu_time_s` | s | Total CPU time in seconds (user plus system) consumed by the measured command. |
| `storage_bytes` | bytes | Bytes on disk for the artifact or dataset named in notes. |

## HDB, HGraph, and catalog

`ehdb` is also called HDB. `ehgraph` is also called HGraph. Ingest and insert are split so an event-log append is not graphed as a graph-element load. Query, traversal, and catalog lookup are split the same way. Which of these already have a harness, and which are still gaps, is in the [bench survey](https://github.com/noetl/benchmarks/blob/main/docs/bench-survey.md). That survey is not a result table.

| Metric | Unit | What it is |
| --- | --- | --- |
| `ingest_eps` | eps | Sustained event-log ingest throughput in events per second. |
| `insert_eps` | eps | Sustained insert throughput in elements per second (rows or graph elements or other non-event inserts). |
| `query_latency_p50_ms` | ms | Query latency in milliseconds. 50th percentile. |
| `query_latency_p95_ms` | ms | Query latency in milliseconds. 95th percentile. |
| `query_latency_p99_ms` | ms | Query latency in milliseconds. 99th percentile. |
| `traversal_latency_p50_ms` | ms | Graph traversal latency in milliseconds. 50th percentile. |
| `traversal_latency_p95_ms` | ms | Graph traversal latency in milliseconds. 95th percentile. |
| `traversal_latency_p99_ms` | ms | Graph traversal latency in milliseconds. 99th percentile. |
| `catalog_lookup_latency_p50_ms` | ms | Catalog point-lookup latency in milliseconds. 50th percentile. |
| `catalog_lookup_latency_p95_ms` | ms | Catalog point-lookup latency in milliseconds. 95th percentile. |
| `catalog_lookup_latency_p99_ms` | ms | Catalog point-lookup latency in milliseconds. 99th percentile. |
| `storage_bytes_per_million` | bytes | Bytes of storage per one million events or elements. Notes say which and whether indexes are included. |
| `startup_s` | s | Wall-clock seconds from process start until ready to serve. |
| `replay_s` | s | Wall-clock seconds to replay or catch up. Notes state how much was replayed. |
| `index_build_s` | s | Wall-clock seconds to build one index. Notes name the index. |
| `concurrent_query_qps` | qps | Completed queries per second at the concurrency given in notes. |
| `concurrent_query_latency_p50_ms` | ms | Query latency in milliseconds at the concurrency given in notes. 50th percentile. |
| `concurrent_query_latency_p95_ms` | ms | Query latency in milliseconds at the concurrency given in notes. 95th percentile. |
| `concurrent_query_latency_p99_ms` | ms | Query latency in milliseconds at the concurrency given in notes. 99th percentile. |

A scaling curve is several `concurrent_query_*` rows, each with its own `concurrency=<n>` note. One row does not hold a list of concurrencies in `value`.

## Added 2026-12-05 for the MS-A2 runs

| Metric | Unit | What it is |
| --- | --- | --- |
| `bench_wall_s` | s | Wall-clock seconds of a bench command from /usr/bin/time -v, including cargo overhead. |
| `cpu_user_s` | s | User CPU seconds from /usr/bin/time -v. System time was not reported. |
| `criterion_time_mean_s` | s | Criterion mean time, copied in seconds. |
| `criterion_time_mean_ms` | ms | Criterion mean time, copied in milliseconds. |
| `criterion_time_mean_us` | us | Criterion mean time, copied in microseconds. |
| `criterion_time_mean_ns` | ns | Criterion mean time, copied in nanoseconds. |
| `criterion_thrpt_kelem` | Kelem/s | Criterion throughput, copied in thousands of elements per second. |
| `criterion_thrpt_melem` | Melem/s | Criterion throughput, copied in millions of elements per second. |
| `criterion_thrpt_mib` | MiB/s | Criterion throughput, copied in MiB per second. |
| `bench_element_count` | count | Element count the ehgraph harness reported. |
| `insert_throughput_p50_eps` | eps | Load or insert throughput, 50th percentile, elements per second. |
| `insert_throughput_p95_eps` | eps | Load or insert throughput, 95th percentile, elements per second. |
| `write_latency_p50_ms` | ms | Small write latency, 50th percentile. |
| `write_latency_p95_ms` | ms | Small write latency, 95th percentile. |
| `session_open_p50_ms` | ms | Session open latency, 50th percentile. |
| `session_open_p95_ms` | ms | Session open latency, 95th percentile. |
| `replay_latency_p50_ms` | ms | Replay or open latency, 50th percentile, milliseconds as printed. |
| `replay_latency_p95_ms` | ms | Replay or open latency, 95th percentile, milliseconds as printed. |
| `resident_graph_b_per_element` | B/element | Harness bytes-per-element figure. On ehgraph this is the harness estimate, not process RSS. |
