# CI baseline 2026-12-01

Per-repository median duration, maximum duration, and fail rate for the first Actions snapshot. Every figure below was computed from [`ci/ci_runs.csv`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/ci_runs.csv). There are 955 data rows. Every row has `recorded_at` `2026-12-01`. These are workflow-run records, not `build_clean_s` or bench results.

Source notes: [`ci/README.md`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/README.md) and [`ci/NOTES.md`](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/ci/NOTES.md). The snapshot stored at most 20 completed runs per workflow, so a busy workflow is a recent window, not a full history. Repositories with no workflows are absent here; they are listed in NOTES. Among tracked components, `homebrew-tap` is the one with no rows.

## How the numbers were computed

- **Duration** is the CSV column `duration_seconds`, which is `updated_at - run_started_at` in whole seconds.
- **Fail rate** is `failures / runs` on every captured row. A failure is `conclusion` `failure`. Cancelled and `action_required` are not failures. The percentage is `100 * failures / runs`, shown to two decimal places.
- **Median** is the middle duration when the count is odd, and the mean of the two central durations when the count is even. A value ending in `.5` is that mean, not a rounded guess.
- **Max** is the largest `duration_seconds` in the set.

Fail rate, run count, failure count, cancelled count, and `action_required` count use all rows. Median and max are shown twice: on all rows, and again after dropping the 69 caveat rows defined in the next section.

Conclusions in the whole file: success 852, failure 66, cancelled 19, `action_required` 18. Overall fail rate 66/955 = 6.91%. Median of all 955 durations: 65 seconds. Maximum of all 955: 24057214 seconds. After dropping the 69 caveat rows, 886 rows remain, median 58 seconds, maximum 21261306 seconds. That remaining maximum is one run called out below; it is not one of the 69.

Of the 955 runs, 540 have `run_started_at` on or after `2026-11-01T00:00:00Z` and 415 are older. That matches the count in NOTES.

## Duration caveats

The formula overstates wall-clock work when GitHub later updates a completed run record. Median and max in the "excluding caveats" columns drop only the following rows. Nothing else was removed.

**Copilot record-update spans: 44 rows.** `workflow_path` starts with `dynamic/copilot-` and `duration_seconds` is greater than 86400. Those 44 values run from 18642067 to 21993833 seconds. One Copilot row is kept, because it is not that pattern: `noetl` run [25452599861](https://github.com/noetl/noetl/actions/runs/25452599861), workflow `Copilot code review`, 199 seconds, `run_started_at` and `updated_at` both on 2026-05-06, conclusion success.

**Dependabot Updates: 20 rows, all in `noetl`.** `workflow_path` is `dynamic/dependabot/dependabot-updates`. NOTES says not to summarize this workflow with this duration formula. Conclusions: 17 failure, 3 success. In the file, 8 of the 20 last 39 to 51 seconds (median 43.5) and 12 last 18253436 to 24057214 seconds. All 20 are excluded from median and max. The 17 failures remain in `noetl`'s fail rate. The separate workflow `Dependency Graph` (`dynamic/dependabot/update-graph`, 20 rows, durations 36 to 174 seconds) is not this workflow and is included.

**Five `gui` `Build image on Release` rows.** `run_started_at` on 2026-05-01 or 2026-05-04 and `updated_at` on 2026-12-01, all conclusion success. Durations 18496144, 18494115, 18259814, 18259337, and 18258111. Run ids [25200862777](https://github.com/noetl/gui/actions/runs/25200862777), [25201650605](https://github.com/noetl/gui/actions/runs/25201650605), [25303204015](https://github.com/noetl/gui/actions/runs/25303204015), [25303436846](https://github.com/noetl/gui/actions/runs/25303436846), [25304336309](https://github.com/noetl/gui/actions/runs/25304336309). Other successful runs of that workflow in the file last 249 to 352 seconds. Cancelled runs of the same workflow were not in those five and are still in the `gui` figures (the excluded-caveat maximum for `gui`, 3630 seconds, is a cancelled run).

**Included anyway, because NOTES does not name it.** `noetl` run [23616063850](https://github.com/noetl/noetl/actions/runs/23616063850), workflow `forbid-bhs-term`, conclusion failure, `run_started_at` `2026-03-26T20:19:07Z`, `updated_at` `2026-11-27T22:14:13Z`, `duration_seconds` 21261306. It is the maximum of the 886 rows that remain after the exclusions above, and the maximum for `noetl` in that column. The next-highest kept `noetl` duration is 817 seconds (`pypi`, run [37243022649](https://github.com/noetl/noetl/actions/runs/37243022649)). The median of the 102 kept `noetl` rows is 38 seconds; leaving this one run out (101 rows) leaves the median at 38. It is reported here so the maximum is not read as a build time.

Eighteen rows have `duration_seconds` 0. All 18 are `docs` workflow `pr-build`, conclusion `action_required`. NOTES describes that pattern (`run_started_at` equal to `updated_at`). They stay in the `docs` median. They are not failures, so they do not change the fail rate except as part of the denominator.

Three skipped jobs in `ci/ci_jobs.csv` have `duration_seconds` `-1` (`completed_at` one second before `started_at`): ehdb run `46751934112` job `bench`, ehgraph run `46092450972` job `bench`, and server run `46546400895` job `publish-ar-cloudbuild`. Job rows are not in the table below.

`noetl.ai` run [43091428355](https://github.com/noetl/noetl.ai/actions/runs/43091428355), workflow `sync-dsl`, 8390 seconds, is the same-day `workflow_dispatch` NOTES describes as real work. It is the maximum for `noetl.ai` and the largest kept duration in the file other than `forbid-bhs-term`.

## Per repository

| Repo | Runs | Failures | Fail rate | Cancelled | action_required | Median s (all) | Max s (all) | Caveat rows | Median s (excluding) | Max s (excluding) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ai-meta | 42 | 0 | 0.00% | 0 | 0 | 30 | 18827426 | 2 | 27 | 74 |
| apt | 40 | 1 | 2.50% | 0 | 0 | 200 | 899 | 0 | 200 | 899 |
| book | 28 | 4 | 14.29% | 1 | 0 | 20.5 | 1112 | 0 | 20.5 | 1112 |
| catalog | 21 | 2 | 9.52% | 0 | 0 | 63 | 194 | 0 | 63 | 194 |
| cli | 60 | 4 | 6.67% | 0 | 0 | 133 | 1349 | 0 | 133 | 1349 |
| docs | 66 | 10 | 15.15% | 1 | 18 | 18.5 | 21993807 | 6 | 17 | 125 |
| doctor | 12 | 2 | 16.67% | 2 | 0 | 56.5 | 1222 | 0 | 56.5 | 1222 |
| e2e | 13 | 1 | 7.69% | 0 | 0 | 29 | 58 | 0 | 29 | 58 |
| ehdb | 60 | 3 | 5.00% | 0 | 0 | 249 | 342 | 0 | 249 | 342 |
| ehgraph | 20 | 2 | 10.00% | 0 | 0 | 114 | 126 | 0 | 114 | 126 |
| gateway | 61 | 3 | 4.92% | 0 | 0 | 143 | 18763239 | 1 | 136 | 422 |
| gui | 68 | 0 | 0.00% | 4 | 0 | 79 | 18827424 | 13 | 78 | 3630 |
| noetl | 143 | 18 | 12.59% | 0 | 0 | 47 | 24057214 | 41 | 38 | 21261306 |
| noetl.ai | 20 | 0 | 0.00% | 0 | 0 | 11 | 8390 | 0 | 11 | 8390 |
| ops | 26 | 0 | 0.00% | 1 | 0 | 17 | 21993833 | 6 | 16 | 30 |
| quantum | 20 | 2 | 10.00% | 0 | 0 | 69 | 73 | 0 | 69 | 73 |
| server | 63 | 2 | 3.17% | 0 | 0 | 222 | 4498 | 0 | 222 | 4498 |
| signal-mesh | 20 | 0 | 0.00% | 0 | 0 | 28.5 | 63 | 0 | 28.5 | 63 |
| tools | 60 | 1 | 1.67% | 1 | 0 | 78.5 | 226 | 0 | 78.5 | 226 |
| travel | 51 | 5 | 9.80% | 9 | 0 | 51 | 370 | 0 | 51 | 370 |
| worker | 61 | 6 | 9.84% | 0 | 0 | 283 | 4239 | 0 | 283 | 4239 |
| **all** | **955** | **66** | **6.91%** | **19** | **18** | **65** | **24057214** | **69** | **58** | **21261306** |

Where the caveat column is 0, the two median columns match and the two max columns match. `ai-meta` is in this file and is not one of the component directories; the [inventory](https://github.com/noetl/benchmarks/blob/cursor/benchmarks-layout-fc9e/docs/inventory.md) classifies it as packaging/infra.
