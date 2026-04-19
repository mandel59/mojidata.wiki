# mojidata

`mojidata` is a workspace for CJKV character data, search utilities, APIs, and related tooling.

## What is in this project

- Character database generation and packaging
- CLI tools for querying mojidata data
- IDS lookup and decomposition tools
- HTTP APIs for mojidata lookups and search
- Supporting CI/CD, release, and benchmark tooling for the monorepo

## Main packages

- [`packages/mojidata`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata): core character database package
- [`packages/mojidata-cli`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata-cli): command-line tools
- [`packages/idstool`](https://github.com/mandel59/mojidata/tree/main/packages/idstool): IDS-related utilities
- [`packages/mojidata-api`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata-api): compatibility facade for the API packages
- [`packages/mojidata-api-core`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata-api-core): shared API query and execution logic
- [`packages/mojidata-api-runtime`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata-api-runtime): Node runtime composition for mojidata-api
- [`packages/mojidata-api-hono`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata-api-hono): Hono integration for the API
- [`packages/mojidata-api-sqljs`](https://github.com/mandel59/mojidata/tree/main/packages/mojidata-api-sqljs): `sql.js` backend implementation

## Repository links

- [Repository](https://github.com/mandel59/mojidata)
- [Issues](https://github.com/mandel59/mojidata/issues)
- [Releases](https://github.com/mandel59/mojidata/releases)
- [README](https://github.com/mandel59/mojidata/blob/main/README.md)

## Wiki pages

- [[Benchmark Results]]
- [[FTS4 vs FTS5 Comparison]]

## Notes

- Current benchmark tooling lives in the private workspace `@mandel59/mojidata-api-bench`
- Benchmark tracking issue: [#14 Add comparable performance benchmarking for mojidata-api backends](https://github.com/mandel59/mojidata/issues/14)
