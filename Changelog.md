# Changelog

Add a dated section at the top. Do not rewrite an earlier section.

## 2026-12-05 local MS-A2 results

First measured rows, from the MS-A2 run on 2026-12-04. Numbers below are the CSV values.

- ehdb `unreleased-d9a22561383a`: 190 rows. Compile wall `24.21` s. 102 criterion `time_mean` rows and 58 throughput rows. 15 rows flagged contaminated (`local_store`, `reference_models`).
- ehgraph `unreleased-f200516d2f32`: 56 success rows. Compile wall `14.95` s. 1,000,000-element `graph.neighbors right after a write` p95 is `1792.4430679999998` ms against harness target `2000.0` ms (`1792.4430679999998 / 2000` = `0.8962215339999999`, about 90%). The failed toolchain attempt is a note, not rows.
- New metric names are in [Metrics glossary](Metrics-Glossary).

## 2026-12-05

Pull request [1](https://github.com/noetl/benchmarks/pull/1) merged to `main`. File links on the other wiki pages now point at `main` instead of `cursor/benchmarks-layout-fc9e`. The 2026-12-04 section below is unchanged. No result numbers were added.

## 2026-12-04

Initial wiki, written against pull request [1](https://github.com/noetl/benchmarks/pull/1) on branch `cursor/benchmarks-layout-fc9e`.

- [Home](Home), [Layout and schema](Layout-and-Schema), [Metrics glossary](Metrics-Glossary), [How to add results](How-to-Add-Results), and this changelog.
- Component pages for [ehdb (HDB)](ehdb), [ehgraph (HGraph)](ehgraph), [server](server), [worker](worker), [gateway](gateway), [cli](cli), [catalog](catalog), and [tools](tools). The other tracked components are on [Other components](Other-Components).
- [CI baseline 2026-12-01](CI-Baseline-2026-12-01): per-repo run count, failure count, fail rate, median duration, and maximum duration, computed from `ci/ci_runs.csv`. No result rows exist under `components/` yet.
- Sidebar: `_Sidebar`.
