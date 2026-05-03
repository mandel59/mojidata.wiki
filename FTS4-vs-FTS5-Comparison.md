# FTS4 vs FTS5 for idsfind

This page records a local comparison between the legacy FTS4-based `idsfind.db` in `@mandel59/idsdb` and the FTS5-based `idsfind.db` in `@mandel59/idsdb-fts5`.

The goal was to check two things:

- whether `idsfind` behavior changes for longer and more complex IDS queries
- how much FTS5 helps once whole-pattern matching, placeholders, variables, and multiplicity are involved

## Benchmark setup

- Repository revision: `efd9a8589d77`
- Runtime: `Node.js v24.15.0`
- Platform: `darwin-arm64`
- API path under test: `idsfind()` on the `better-sqlite3` backend
- FTS4 package: `@mandel59/idsdb`
- FTS5 package: `@mandel59/idsdb-fts5`
- Measured iterations: `30`
- Warmup iterations: `5`

The comparison was run against the same `moji.db` and the same `idsfind()` implementation. Only the `idsfind.db` backend changed.

## Result-set compatibility

The following longer queries were checked:

- `["§⿰？魚§"]`
- `["§⿰？魚§", "火"]`
- `["§⿱x⿰xx§"]`
- `["§⿱x⿰xx§", "口"]`
- `["§⿱x⿰xx§", "木"]`
- `["耳*3"]`
- `["木", "耳*3"]`
- `["§⿱艹⿰日月§", "日", "月"]`

For all 8 queries:

- the final result set was identical between FTS4 and FTS5
- the result order was also identical

No behavior change was observed in these tested cases.

## Full idsfind() latency

The table below shows end-to-end `idsfind()` time, including both the FTS prefilter and the post-audit pass.

| Query | Final hits | FTS candidates | FTS4 avg | FTS5 avg | FTS5 vs FTS4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `["§⿰？魚§"]` | 35 | 55 | 58.49 ms | 15.58 ms | -73.35% |
| `["§⿰？魚§", "火"]` | 35 | 55 | 64.35 ms | 17.22 ms | -73.23% |
| `["§⿱x⿰xx§"]` | 161 | 20638 | 544.77 ms | 546.70 ms | +0.35% |
| `["§⿱x⿰xx§", "口"]` | 18 | 4862 | 143.77 ms | 140.45 ms | -2.30% |
| `["§⿱x⿰xx§", "木"]` | 6 | 2570 | 101.64 ms | 84.11 ms | -17.24% |
| `["耳*3"]` | 51 | 1372 | 66.23 ms | 60.79 ms | -8.21% |
| `["木", "耳*3"]` | 4 | 89 | 30.66 ms | 11.34 ms | -63.02% |
| `["§⿱艹⿰日月§", "日", "月"]` | 1 | 1 | 93.51 ms | 26.27 ms | -71.91% |

## FTS prefilter only

To separate FTS cost from post-audit cost, the `results` CTE was also measured directly for a smaller subset.

| Query | FTS4 avg | FTS5 avg | FTS5 vs FTS4 |
| --- | ---: | ---: | ---: |
| `["§⿰？魚§"]` | 58.28 ms | 14.16 ms | -75.71% |
| `["§⿱x⿰xx§"]` | 20.33 ms | 20.42 ms | +0.44% |
| `["§⿱x⿰xx§", "口"]` | 21.21 ms | 12.31 ms | -41.93% |
| `["§⿱艹⿰日月§", "日", "月"]` | 88.91 ms | 23.93 ms | -73.08% |

## Interpretation

- FTS5 helps a lot when the query is selective.
  Whole-pattern queries such as `§⿰？魚§` and exact-pattern queries such as `§⿱艹⿰日月§` became roughly 70% faster.
- The broad variable query `§⿱x⿰xx§` is the main exception.
  Its FTS candidate set is very large (`20638` rows), and the post-audit stage dominates total runtime, so FTS5 provides almost no end-to-end gain there.
- Adding one more constraint can make FTS5 useful again.
  For example, `["§⿱x⿰xx§", "木"]` still has a large candidate set, but FTS5 reduced total runtime by about 17%.
- Multiplicity queries also improved, though less dramatically.
  `["耳*3"]` improved by about 8%, while `["木", "耳*3"]` improved by about 63% because the combined query is much more selective.

## Size difference

For the current generated databases:

- FTS4 `idsfind.db`: `32,757,760 bytes`
- FTS5 `idsfind.db`: `32,993,280 bytes`

That is an increase of `235,520 bytes` (`+0.72%`).

## Notes

- These measurements use the native SQLite path (`better-sqlite3`).
- `sql.js` is still limited to the FTS4 package because the official `sql.js` build used in this repository does not provide FTS5 support.
- D1 imports now use the FTS5 IDS database dump generated from `@mandel59/idsdb-fts5`.
- The long-query checks here support keeping FTS5 as a separate package and preferring it for D1 and native backends where available.
- SQLite WASM FTS5 requirements remain tracked separately in [#32](https://github.com/mandel59/mojidata/issues/32).

## Related issues

- [#13 Investigate a Cloudflare D1 backend for mojidata-api](https://github.com/mandel59/mojidata/issues/13) - closed; D1 backend and Worker deployment are implemented.
- [#18 Validate FTS5 compatibility for idsfind and, if safe, unify on a single FTS5 idsdb package](https://github.com/mandel59/mojidata/issues/18) - closed; FTS5 is kept as a separate package and used where supported.
- [#32 Document and validate FTS5 idsfind DB requirements for sqlite-wasm backends](https://github.com/mandel59/mojidata/issues/32) - open.
