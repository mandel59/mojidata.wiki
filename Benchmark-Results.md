# Benchmark Results

## Cloudflare D1 deployment checks (2026-05-03)

The standalone D1 Worker is deployed at `https://mojidata-api-d1.mandel59.workers.dev`.

- Worker version ID: `8b4a5fd9-6c22-4f8b-a448-4e91c02d9b02`
- Deployed commit: `0ac5aecc55275082f4ddb8902ec6d60c3376ca8b`
- Deployed PR: [#38 Deploy mojidata-api D1 blue-green release](https://github.com/mandel59/mojidata/pull/38)
- JSON responses are served with `Cache-Control: no-store`.

### Live smoke checks

| Route | Result | Observed time |
| --- | --- | ---: |
| `/api/v1/mojidata?char=漢` | 200 OK | 138.8 ms |
| `/api/v1/ivs-list?char=漢` | 200 OK | 56.2 ms |
| `/api/v1/idsfind?ids=日` | 200 OK | 91.8 ms |

A live `unihan_fts` request for `char=漢` also returned `200 OK` in `0.101795 s` with a `470` byte response body.

### D1 scan-volume check

The deployed D1 database includes the generated reverse lookup table `unihan_value_ref` and the index `unihan_value_ref_ref_UCS (ref, UCS)`. The targeted `unihan_fts` lookup now uses the reverse lookup index instead of scanning the full `unihan` table.

| Database path | Query plan | Rows read | SQL duration |
| --- | --- | ---: | ---: |
| Previous full-scan SQL | `SCAN unihan USING INDEX unihan_UCS` | 550,257 | 496.6467 ms |
| Current indexed SQL | `SEARCH unihan_value_ref USING INDEX unihan_value_ref_ref_UCS (ref=?)` | 11 | 0.4718 ms |

This confirms that the new D1 schema materially improves the scan-volume problem for this lookup. Broader D1 free-plan validation remains tracked in [#19](https://github.com/mandel59/mojidata/issues/19).

See [[Cloudflare D1 Deployment]] for the active databases and blue/green deployment flow.

## mojidata-api backend benchmark (2026-04-19)

This page records a local comparison between the `sql.js`, `better-sqlite3`, and `node:sqlite` backends for `mojidata-api`.

### Benchmark setup

- Repository revision: `fde4935e4fe5dbdf66d5a5009f4cb9ad6f39a8ec`
- Benchmark scenario set version: `1`
- Node.js: `v24.13.0`
- Platform: `darwin-arm64`
- Iterations: `30`
- Warmup iterations: `5`
- Cold-start iterations: `3`
- Command:

```sh
corepack yarn mojidata-api:bench:prepare
corepack yarn mojidata-api:bench:local --output-dir /tmp/mojidata-node-sqlite-bench-wiki
```

### Average latency comparison

| Scenario | `sql.js` avg | `better-sqlite3` avg | `node:sqlite` avg | `node:sqlite` vs `sql.js` | `node:sqlite` vs `better-sqlite3` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `mojidata-basic` | 911.54 ms | 620.69 ms | 622.89 ms | -31.67% | +0.35% |
| `mojidata-select` | 67.97 ms | 36.70 ms | 44.98 ms | -33.83% | +22.54% |
| `ivs-list` | 2.72 ms | 1.52 ms | 1.61 ms | -41.06% | +5.56% |
| `mojidata-variants` | 635.46 ms | 355.44 ms | 400.62 ms | -36.96% | +12.71% |
| `idsfind-ids` | 77.49 ms | 54.50 ms | 50.67 ms | -34.61% | -7.03% |
| `idsfind-property` | 19.61 ms | 10.32 ms | 14.25 ms | -27.31% | +38.14% |

### p95 comparison

| Scenario | `sql.js` p95 | `better-sqlite3` p95 | `node:sqlite` p95 | `node:sqlite` vs `sql.js` | `node:sqlite` vs `better-sqlite3` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `mojidata-basic` | 960.66 ms | 663.52 ms | 633.17 ms | -34.09% | -4.57% |
| `mojidata-select` | 69.73 ms | 39.18 ms | 52.56 ms | -24.62% | +34.16% |
| `ivs-list` | 2.96 ms | 1.63 ms | 1.75 ms | -40.97% | +7.36% |
| `mojidata-variants` | 684.24 ms | 360.85 ms | 414.69 ms | -39.39% | +14.92% |
| `idsfind-ids` | 78.02 ms | 54.99 ms | 51.15 ms | -34.43% | -6.97% |
| `idsfind-property` | 20.59 ms | 10.84 ms | 14.70 ms | -28.61% | +35.61% |

### Notes

- In this run, both native backends were faster than `sql.js` in every measured scenario.
- `better-sqlite3` remained the best overall local backend.
- `node:sqlite` was the fastest backend for `idsfind-ids`, and it was nearly tied with `better-sqlite3` for `mojidata-basic`.
- `node:sqlite` was slower than `better-sqlite3` on `mojidata-select`, `mojidata-variants`, and `idsfind-property`, so it is viable but not a blanket replacement for `better-sqlite3`.
- `node:sqlite` currently emits Node.js `ExperimentalWarning`, which is worth keeping in mind even though the backend behaved correctly in tests and benchmarks.

### Related docs

- Benchmark tracking issue: [#14 Add comparable performance benchmarking for mojidata-api backends](https://github.com/mandel59/mojidata/issues/14)
- `node:sqlite` backend issue: [#15 Implement a mojidata-api backend using Node.js node:sqlite and benchmark it](https://github.com/mandel59/mojidata/issues/15)
- [[FTS4 vs FTS5 Comparison]]
- [[Cloudflare D1 Deployment]]
