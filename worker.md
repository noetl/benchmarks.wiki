# worker

Worker runtime, pool management, task execution, retry, and claim.

- Repository: <https://github.com/noetl/worker>
- Results folder: <https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/worker>
- Rows go in `components/worker/<version>/results.csv`.

No result rows are recorded yet. `v6.19.2` was a tag on 2026-12-04.

## What is tracked

Build, Cargo, test, image, and resource metrics from the [glossary](Metrics-Glossary), when measured. The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01 found no `[[bench]]` targets. It did find integration tests whose names mention load and tail latency; those are tests, not `cargo bench` results, and this repository has no rows from them.

## CI snapshot

From the [2026-12-01 baseline](CI-Baseline-2026-12-01): 61 runs, 6 failures (9.84%), median 283 seconds, maximum 4239 seconds. No documented caveat rows. The maximum row is workflow `release-worker`, run [43710077765](https://github.com/noetl/worker/actions/runs/43710077765), conclusion success. Not a bench result.
