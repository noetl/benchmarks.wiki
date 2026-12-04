# Layout and schema

The repository stores two different kinds of CSV. They are not interchangeable.

```text
components/<component>/<version>/results.csv   one measured metric per row
ci/ci_runs.csv                                 one GitHub Actions workflow run per row
ci/ci_jobs.csv                                 one job from a sampled run per row
schema/                                        result schema and the metric catalog
docs/                                          org inventory and bench survey
```

`<component>` is the GitHub repository name (`ehdb`, not `HDB`). A version directory is created with the first measured row. An empty component directory means nothing has been recorded yet.

CI timing stays in [`ci/`](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/ci). A workflow duration is not a `build_clean_s` row unless someone measured that metric and filled the machine columns from a machine they can describe.

## Versions

`version` is the component's git release tag, or a synthetic name when the commit is not tagged. The directory name and the `version` cell are the same string.

- Tagged commit: the tag, exactly, including the `v`. Tags read on 2026-12-04 use `v<major>.<minor>.<patch>` (ehdb `v0.15.1`, server `v3.165.5`, worker `v6.19.2`, cli `v6.4.5`). A pre-release tag such as `v1.2.3-rc.1` is allowed. `commit_sha` is the commit the tag points at.
- Untagged commit: `unreleased-` plus the first 12 lowercase hex digits of the full SHA. Commit `d9a22561383a24c8ae8648c33a0794d5de40f439` is version `unreleased-d9a22561383a`. ehgraph had no tags on 2026-12-04.
- A branch name is not a version.

## Result row

Canonical header ([`schema/result.csv`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/schema/result.csv)):

```text
recorded_at,component,version,commit_sha,machine_name,machine_arch,machine_cpu,machine_cores,machine_ram_gb,command,metric,value,unit,run_url,notes
```

JSON Schema, with `machine` as one object: [`schema/result.schema.json`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/schema/result.schema.json). Field notes: [`schema/README.md`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/schema/README.md).

| Column | Required | Meaning |
| --- | --- | --- |
| `recorded_at` | yes | Date of the measurement, `YYYY-MM-DD`. |
| `component` | yes | A name in [`schema/components.csv`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/schema/components.csv). |
| `version` | yes | Release tag, or `unreleased-` plus 12 hex digits. |
| `commit_sha` | yes | Full 40-character lowercase SHA that was built and measured. |
| `machine_name` | yes | Short lowercase label. `ms-a2` is the amd64 MS-A2 AMD box. `mac-studio` is the arm64 Mac Studio. |
| `machine_arch` | yes | `amd64` or `arm64`. Record `x86_64` as `amd64` and `aarch64` as `arm64`. |
| `machine_cpu` | yes | CPU model string copied from that machine. |
| `machine_cores` | yes | Logical CPU count, read from that machine. |
| `machine_ram_gb` | yes | Installed memory in decimal gigabytes, read from that machine. |
| `command` | yes | The command that produced the number. |
| `metric` | yes | A name from the [metrics glossary](Metrics-Glossary). |
| `value` | yes | The number the tool printed. Non-negative. No thousands separators. |
| `unit` | yes | The unit paired with that metric: `s`, `ms`, `bytes`, `eps`, or `qps`. |
| `run_url` | when CI produced the number | Actions run URL. Empty for a local run. |
| `notes` | when the row needs context | Workload, statistic, concurrency, or a correction. |

A series you can plot is one component, one metric, one machine name, one architecture, and one command. CPU, cores, and RAM are still recorded on the row. This wiki does not publish those hardware figures ahead of a measurement.

No IP addresses, private DNS names, serial numbers, or secrets. In `command`, write `localhost` instead of a numeric loopback address.

## CI files

`ci/ci_runs.csv` and `ci/ci_jobs.csv` keep the column names from the 2026-12-01 export. Run duration is `updated_at - run_started_at` in whole seconds. Job duration is `completed_at - started_at`. The schema and the sampling rule are in [`ci/README.md`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/README.md). Caveats are in [`ci/NOTES.md`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/NOTES.md) and on the [baseline page](CI-Baseline-2026-12-01).
