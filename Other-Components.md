# Other components

Tracked components that share this page. Each folder is empty of result rows. The [glossary](Metrics-Glossary) is the metric list. The CI figures are the [2026-12-01 baseline](CI-Baseline-2026-12-01): workflow `duration_seconds`, not bench results. "Excl." is the median and maximum after the documented caveat rows are dropped. When the caveat count is 0, those match the all-rows median and maximum.

| Component | Folder | Runs | Failures | Fail rate | Median s (excl.) | Max s (excl.) | Caveat rows |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| [noetl](https://github.com/noetl/noetl) | [components/noetl](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/noetl) | 143 | 18 | 12.59% | 38 | 21261306 | 41 |
| [gui](https://github.com/noetl/gui) | [components/gui](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/gui) | 68 | 0 | 0.00% | 78 | 3630 | 13 |
| [signal-mesh](https://github.com/noetl/signal-mesh) | [components/signal-mesh](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/signal-mesh) | 20 | 0 | 0.00% | 28.5 | 63 | 0 |
| [doctor](https://github.com/noetl/doctor) | [components/doctor](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/doctor) | 12 | 2 | 16.67% | 56.5 | 1222 | 0 |
| [travel](https://github.com/noetl/travel) | [components/travel](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/travel) | 51 | 5 | 9.80% | 51 | 370 | 0 |
| [e2e](https://github.com/noetl/e2e) | [components/e2e](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/e2e) | 13 | 1 | 7.69% | 29 | 58 | 0 |
| [noetl.ai](https://github.com/noetl/noetl.ai) | [components/noetl.ai](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/noetl.ai) | 20 | 0 | 0.00% | 11 | 8390 | 0 |
| [quantum](https://github.com/noetl/quantum) | [components/quantum](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/quantum) | 20 | 2 | 10.00% | 69 | 73 | 0 |
| [ops](https://github.com/noetl/ops) | [components/ops](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/ops) | 26 | 0 | 0.00% | 16 | 30 | 6 |
| [apt](https://github.com/noetl/apt) | [components/apt](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/apt) | 40 | 1 | 2.50% | 200 | 899 | 0 |
| [homebrew-tap](https://github.com/noetl/homebrew-tap) | [components/homebrew-tap](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/homebrew-tap) | 0 |  |  |  |  |  |
| [docs](https://github.com/noetl/docs) | [components/docs](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/docs) | 66 | 10 | 15.15% | 17 | 125 | 6 |
| [book](https://github.com/noetl/book) | [components/book](https://github.com/noetl/benchmarks/tree/cursor/benchmarks-layout-fc9e/components/book) | 28 | 4 | 14.29% | 20.5 | 1112 | 0 |

`homebrew-tap` has no rows in `ci_runs.csv`. NOTES records the repository as having no Actions workflows in this snapshot. `ci_jobs.csv` contains 3 jobs named `update-homebrew-tap`, all on `cli`.

`docs` also has 18 `action_required` rows (workflow `pr-build`, duration 0 seconds) and 1 cancelled row. The all-rows median is 18.5 seconds and the all-rows maximum is 21993807 seconds (6 Copilot caveat rows). `noetl` all-rows median is 47 seconds and all-rows maximum is 24057214 seconds (41 caveat rows). The excluding-caveats maximum of 21261306 seconds is the `forbid-bhs-term` run described on the baseline page. `gui` all-rows median is 79 seconds and all-rows maximum is 18827424 seconds (13 caveat rows: 8 Copilot, 5 inflated release runs). `ops` all-rows median is 17 seconds and all-rows maximum is 21993833 seconds.

`signal-mesh` 28.5, `doctor` 56.5, and `book` 20.5 are means of the two central durations.

## What the bench survey found

The [bench survey](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/bench-survey.md) of 2026-12-01, for these repos:

- `noetl`: Python package, no Cargo benches, no bench job in the workflows it listed.
- `gui`: Vite/TypeScript. CI validates and containerizes. No perf harness in the root listing.
- `signal-mesh`: single Rust package, no `[[bench]]`. CI is fmt, test, clippy, and a demo binary.
- `doctor`: single Rust package, no `[[bench]]`. CI is `cargo test` and `cargo clippy`.
- `travel`: no root Cargo package. CI has playbook tests and an Adiona PostgreSQL integration job, not a microbench.
- `e2e`: shell and docs fixtures. Kind scale and regression scripts exist. They are system tests, not crate benches, and no numbers from them are stored here.
- `noetl.ai`: Cloudflare Worker layout. CI is `sync-dsl`. Private repository as of the 2026-12-01 inventory.
- `quantum`: Python. `scripts/score.py` is competition scoring, not a runtime bench suite.
- `ops`, `apt`, `homebrew-tap`: packaging and infra. Not runtime benches.
- `docs`, `book`: documentation. `docs` is the site on <https://noetl.dev>.

The [inventory](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/inventory.md) lists the rest of the GitHub organization, including legacy repositories that do not have a directory under `components/`.
