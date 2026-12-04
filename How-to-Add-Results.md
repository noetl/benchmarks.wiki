# How to add results

Results are append-only. Never edit a row and never delete a row in `components/<component>/<version>/results.csv`, `ci/ci_runs.csv`, or `ci/ci_jobs.csv`. A later run, a wider snapshot, or a correction is new rows at the end of the file. The header stays as it is.

Never invent or estimate a figure. Record a number a tool printed, on a stated command, commit, and machine. If you divide two measured numbers, write the formula and both inputs in `notes`. Do not fill a gap with a typical value, a number from another version, or a guess at hardware you did not read.

The same idea applies to prose snapshots (`docs/inventory.md`, `docs/bench-survey.md`, `ci/NOTES.md`, and this wiki's [Changelog](Changelog)): add a dated section. Do not rewrite an earlier one.

## A component result

1. Measure. Keep the tool output long enough to copy the value, the command, and the commit SHA.
2. Set `version` to the release tag when the commit is tagged (`v0.15.1`). Set it to `unreleased-` plus the first 12 lowercase hex digits of `commit_sha` when it is not. See [Layout and schema](Layout-and-Schema).
3. Append one row per metric to `components/<component>/<version>/results.csv`. If the file does not exist, start with the header in [`schema/result.csv`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/schema/result.csv), then the data rows. Do not add a header-only file.
4. Use a metric name from [Metrics glossary](Metrics-Glossary) and the unit listed there. Architecture is `machine_arch`, not a suffix on the metric.
5. `recorded_at` is the date you measured. `commit_sha` is the full 40-character lowercase SHA. `command` is the command you ran.
6. Read the machine columns from that machine: `machine_name` (`ms-a2` or `mac-studio`, or another short lowercase label you will reuse), `machine_arch` (`amd64` or `arm64`), `machine_cpu`, `machine_cores`, and `machine_ram_gb`.
7. `run_url` is the Actions run URL when CI produced the number, and empty when you ran it locally.
8. Put workload facts in `notes`, separated by semicolons: `workload=event_append; batch=1000; path=in-process`. Any `concurrent_query_*` row includes `concurrency=<n>`. `storage_bytes_per_million` notes say `events` or `elements`.
9. Run `python3 scripts/validate.py` and open a pull request.

Pull requests run the validator with `--append-only-base` set to the base commit. An edited or deleted CSV row fails the check. The workflow does not build or bench anything.

A new metric is a new row in `schema/metrics.csv` and a matching line in `schema/metrics.md`, in the same pull request as the first measurement, plus a dated note on [Metrics glossary](Metrics-Glossary).

## Corrections

When a recorded number is wrong and you have the corrected measurement, append a new row. Do not change the old one. Start `notes` with `correction:` and name the earlier row by `recorded_at`, `metric`, and `command`. The new row carries the corrected measured value.

If you cannot remeasure and you do not have the original number, do not invent a replacement. Describe the problem in a dated paragraph of `components/<component>/README.md` and leave the CSV row in place.

## A later CI snapshot

Append rows to [`ci/ci_runs.csv`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/ci_runs.csv) and [`ci/ci_jobs.csv`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/ci_jobs.csv) with a new `recorded_at`. Do not change a cell because a duration looks too large. Add a dated section to `ci/NOTES.md` if the new snapshot has a new caveat, and add a section to [CI baseline 2026-12-01](CI-Baseline-2026-12-01) or a new baseline page rather than rewriting the 2026-12-01 table.

The repository rules, with the same meaning, are in [`CONTRIBUTING.md`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/CONTRIBUTING.md).
