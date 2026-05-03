# Cloudflare D1 Deployment

Last updated: 2026-05-03 JST

This page records the current Cloudflare D1 deployment state for the standalone `mojidata-api` Worker.

## Current production state

- Worker URL: `https://mojidata-api-d1.mandel59.workers.dev`
- Worker version ID: `8b4a5fd9-6c22-4f8b-a448-4e91c02d9b02`
- Deployed PR: [#38 Deploy mojidata-api D1 blue-green release](https://github.com/mandel59/mojidata/pull/38)
- Deployed commit: `0ac5aecc55275082f4ddb8902ec6d60c3376ca8b`
- Deployed bookmark: `cloudflare`
- JSON response caching: `Cache-Control: no-store`

## Active D1 databases

| Binding | Database | Database ID |
| --- | --- | --- |
| `MOJIDATA_DB` | `mojidata-api-d1-mojidata-20260503-bg` | `7d7a62e6-bc66-4c83-8716-ceab92fb972d` |
| `IDSFIND_DB` | `mojidata-api-d1-idsfind-20260503-bg` | `950b99cd-dc7f-451f-b7fe-2f01385fb3df` |

## Rollback databases retained

| Binding | Database | Database ID |
| --- | --- | --- |
| `MOJIDATA_DB` | `mojidata-api-d1-mojidata` | `7db8cd1a-c166-4192-a90e-0c1e782a1654` |
| `IDSFIND_DB` | `mojidata-api-d1-idsfind` | `095f48e1-4a92-481f-83c8-ef71a35ac98f` |

Rollback manifest for this deployment: `/tmp/mojidata-api-d1-rollback-20260503-bg.json`.

The manifest is currently an operator-local artifact. Durable rollback manifest storage is tracked in [#36](https://github.com/mandel59/mojidata/issues/36).

## Blue/green deployment flow

1. Prepare the SQL dumps for `mojidata` and `idsfind`.
2. Create a new inactive pair of D1 databases for the release.
3. Import the prepared dumps into the inactive pair.
4. Promote the Worker bindings to the new D1 pair.
5. Deploy the same Worker name so the public API URL remains stable.
6. Run live smoke checks against the stable Worker URL.
7. Keep the previous D1 pair as the rollback target until the observation window is complete.

Because the Worker URL remains stable, `mojidata-web-app` does not need a coordinated release for D1 blue/green database cutovers. The API response header `Cache-Control: no-store` avoids stale JSON responses across the cutover boundary.

## Verification

Smoke checks after deployment:

| Route | Result | Observed time |
| --- | --- | ---: |
| `/api/v1/mojidata?char=漢` | 200 OK | 138.8 ms |
| `/api/v1/ivs-list?char=漢` | 200 OK | 56.2 ms |
| `/api/v1/idsfind?ids=日` | 200 OK | 91.8 ms |

The `unihan_fts` lookup for `char=漢` improved from a full scan to an indexed reverse lookup:

| Database path | Query plan | Rows read | SQL duration |
| --- | --- | ---: | ---: |
| Previous full-scan SQL | `SCAN unihan USING INDEX unihan_UCS` | 550,257 | 496.6467 ms |
| Current indexed SQL | `SEARCH unihan_value_ref USING INDEX unihan_value_ref_ref_UCS (ref=?)` | 11 | 0.4718 ms |

The live API request for this lookup returned `200 OK` in `0.101795 s`.

## Open follow-up

- [#36 Establish blue/green deployment flow for mojidata-api D1](https://github.com/mandel59/mojidata/issues/36): cleanup of rollback artifacts, old D1 deletion policy, `wrangler` config placeholder cleanup, and repeatable post-deploy verification.
- [#19 Validate mojidata-api D1 deployment within Cloudflare free plan limits](https://github.com/mandel59/mojidata/issues/19): broader remote benchmark and free-plan conclusion.
