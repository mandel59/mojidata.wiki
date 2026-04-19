Welcome to the mojidata wiki!

## Benchmark Notes

### mojidata-api backend benchmark (2026-04-19)

This section records a local comparison between the `sql.js` and `better-sqlite3` backends for `mojidata-api`.

#### Benchmark setup

- Repository revision: `915110c4fa7bf2096f212a6b8dcfc688892bd08b`
- Benchmark scenario set version: `1`
- Node.js: `v24.13.0`
- Platform: `darwin-arm64`
- Iterations: `30`
- Warmup iterations: `5`
- Cold-start iterations: `3`
- Command:

```sh
corepack yarn mojidata-api:bench:prepare
corepack yarn mojidata-api:bench:local --output-dir /tmp/mojidata-bench-report-20260419
```

#### Average latency comparison

| Scenario | `sql.js` avg | `better-sqlite3` avg | Delta |
| --- | ---: | ---: | ---: |
| `mojidata-basic` | 939.96 ms | 650.75 ms | -30.77% |
| `mojidata-select` | 68.48 ms | 32.96 ms | -51.86% |
| `ivs-list` | 2.78 ms | 1.53 ms | -45.19% |
| `mojidata-variants` | 734.88 ms | 447.12 ms | -39.16% |
| `idsfind-ids` | 80.38 ms | 60.92 ms | -24.22% |
| `idsfind-property` | 20.50 ms | 11.13 ms | -45.72% |

#### p95 comparison

| Scenario | `sql.js` p95 | `better-sqlite3` p95 | Delta |
| --- | ---: | ---: | ---: |
| `mojidata-basic` | 1039.08 ms | 691.91 ms | -33.41% |
| `mojidata-select` | 70.27 ms | 34.64 ms | -50.71% |
| `ivs-list` | 3.09 ms | 1.69 ms | -45.31% |
| `mojidata-variants` | 868.50 ms | 778.44 ms | -10.37% |
| `idsfind-ids` | 83.84 ms | 70.33 ms | -16.11% |
| `idsfind-property` | 22.62 ms | 12.30 ms | -45.62% |

#### Notes

- In this run, `better-sqlite3` was faster than `sql.js` in every measured scenario.
- The biggest average improvement was `mojidata-select` at `-51.86%`.
- `mojidata-basic` and `mojidata-variants` remain relatively expensive even after the backend switch, so they are good candidates for query-level profiling and optimization.
- `mojidata-variants` improved substantially on average, but its p95 is still high compared with the other scenarios. That suggests tail-latency work is still worth doing even if `better-sqlite3` becomes the preferred backend.

#### Related docs

- Benchmark workflow in the repository: [`docs/mojidata-api-benchmarks.md`](https://github.com/mandel59/mojidata/blob/main/docs/mojidata-api-benchmarks.md)
