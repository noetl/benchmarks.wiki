# NoETL benchmarks

Long-term record of benchmark and performance results for every [NoETL](https://github.com/noetl) component. Each measured number is kept under the component and the release it came from, so a later version can be compared with an earlier one.

The git repository holds the rows. This wiki is the narrative index: what the layout means, which metric names are allowed, how to append a result, and what the first CI snapshot actually contains. Nothing on these pages is an estimated performance figure. Component pages say where results will go. The only computed numbers are on [CI baseline 2026-12-01](CI-Baseline-2026-12-01), and each of those is calculated from `ci/ci_runs.csv`.

Results are append-only. Do not edit or delete an existing row. A correction is a new row. The rule is spelled out in [How to add results](How-to-Add-Results).

## Links

- Repository: <https://github.com/noetl/benchmarks>
- README on `main`: <https://github.com/noetl/benchmarks/blob/main/README.md>
- Documentation site: <https://noetl.dev>
- Documentation repository: <https://github.com/noetl/docs>

Folder links elsewhere in this wiki point at `main`. Pull request [1](https://github.com/noetl/benchmarks/pull/1) merged on 2026-12-05.

## Pages

- [Layout and schema](Layout-and-Schema)
- [Metrics glossary](Metrics-Glossary)
- [How to add results](How-to-Add-Results)
- [CI baseline 2026-12-01](CI-Baseline-2026-12-01)
- [Changelog](Changelog)

Components with their own page: [ehdb (HDB)](ehdb), [ehgraph (HGraph)](ehgraph), [server](server), [worker](worker), [gateway](gateway), [cli](cli), [catalog](catalog), [tools](tools). The rest are on [Other components](Other-Components).
