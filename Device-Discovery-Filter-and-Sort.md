# Design notes: server-side filter & sort on `GET /api/v1/devices`

Status: **Draft** — needs decisions on the [open questions](#open-questions)

## Summary

- **Ask:** which filter/sort params are needed beyond the ones available
  today (`hostname`, `friendlyName`, `tags`, `activated`, `discovered`)?
  [#1077](https://github.com/device-management-toolkit/console/issues/1077) proposes `skuType`, `currentMode`, `lmsInstalled`,
  `osName`, plus `sort`/`order`.

## Background

| Issue / PR | What it is |
|---|---|
| [#858](https://github.com/device-management-toolkit/console/issues/858) | Original device-discovery request. |
| [#1093](https://github.com/device-management-toolkit/console/issues/1093) | Parent issue: dashboard + filter/sort + export. Says sort should work "by any column". |
| [#1077](https://github.com/device-management-toolkit/console/issues/1077) | **This task.** Adds `filter[skuType]`, `filter[currentMode]`, `filter[lmsInstalled]`, `filter[osName]`, `sort`, `order`. |
| [#1210](https://github.com/device-management-toolkit/console/issues/1210) | Same problem for `currentMode`/`discovered`. Solved by denormalizing into columns. |
| [#1211](https://github.com/device-management-toolkit/console/pull/1211), [#1214](https://github.com/device-management-toolkit/console/pull/1214) | #1210 implementation (new columns; stats + `activated`/`discovered` filters). |

## Problem

Filtering and sorting are exposed through GET /api/v1/devices. Existing filters use top-level device fields. The proposed inventory filters depend on values inside deviceInfo: currentMode already has a queryable currentmode column, while fwSku, lmsInstalled, and osName remain in the JSON string; skuType must be derived from fwSku. Because PostgreSQL, SQLite, and MongoDB store deviceinfo as a string, these nested values cannot be queried uniformly through the shared Repository interface without additional handling.

## Current state: filters on `/devices` today

Source: `internal/controller/httpapi/v1/devices.go` (`get`), `odata.go`,
`export.go`.

### `GET /api/v1/devices`

| Query param | Values | Behaviour |
|---|---|---|
| `hostname` | string | Exact match on the `hostname` column (`GetByColumn`). |
| `friendlyName` | string | Exact match on the `friendlyname` column (`GetByColumn`). |
| `tags` | comma-separated list, e.g. `tags=lab,floor2` | Matches devices whose `tags` contain the given tags (`GetByTags`). |
| `activated` | `true` | Managed devices: discovered is not true, including legacy records. Independent of AMT control mode. |
| `discovered` | `true` | Discovered devices not yet moved to Managed: discovered = true, regardless of AMT control mode. |

Notes / current limitations:

- **Filters don't combine.** The handler checks them in a fixed order and
  uses only the first one that is set: `hostname` → `friendlyName` → `tags` →
  `activated=true` → `discovered=true` → no filter. Every other filter param is
  ignored.
- `activated` / `discovered` only react to the literal value `true`; any
  other value (including `false`) falls through to the unfiltered list.
- There is no sort / order support yet. Paginated list paths order by guid; hostname/friendly-name lookups do not explicitly specify ordering. With $count=true, totalCount currently reports all devices for the tenant, not the filtered count. Hostname and friendly-name lookups currently bypass $top/$skip pagination.

### `GET /api/v1/devices/export`

No filter params. Returns every device for the tenant, capped at 500 records.

### `GET /api/v1/devices/stats`

No filter params. Returns `totalCount`, `activatedCount`, and
`discoveredCount` for the tenant, using the same `activated` / `discovered`
rules as above.

### `GET /api/v1/devices/tags`

No filter params. Returns the distinct tags used by the tenant's devices.

## Scope: what #1077 adds

| Query param | Backed by | Type |
|---|---|---|
| `filter[skuType]` | new `skutype` column, derived from the `fwSku` bitmask | string (`vPro` / `ISM` / …) |
| `filter[currentMode]` | existing `currentmode` column (from #1210) | string; stored descriptive values or `ACM`/`CCM` aliases, pending decision |
| `filter[lmsInstalled]` | new `lmsinstalled` column | bool |
| `filter[osName]` | new `osname` column | string |
| `sort` + `order` | Explicit allowlist of supported public fields: the above fields plus hostname, friendlyName, etc. | — |

Provisioned State (from [#1093](https://github.com/device-management-toolkit/console/issues/1093)) is covered by `currentMode`.

## Options considered

The same three options were weighed for #1210 in
[API contract update & DB query mechanism to fetch Device Stats](https://github.com/device-management-toolkit/console/wiki/API-contract-update-&-DB-query-mechanism-to-fetch-Device-Stats).
They apply equally here.

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **Denormalize** — copy each field from `deviceInfo` into its own column on write | Plain queries, same behaviour on all 3 DBs, indexable, DB-side paging | One migration + write-path code to keep columns in sync | **Recommended** (used by #1210) |
| **Query the JSON blob directly** | No new columns | Postgres (`::jsonb ->>`) and SQLite (`json_extract`) need different SQL; MongoDB cannot directly query nested fields in the current string representation | Rejected |
| **Filter in Go** — load rows, parse `deviceInfo`, filter in memory | No schema change | Loads every device into memory; paging can't be pushed to the DB; doesn't scale | Rejected |

## Proposed approach

Extend the existing `GET /api/v1/devices` endpoint with filter and sort query parameters. No new API endpoint is required. rpc-go already supplies `fwSku`, `currentMode`, `lmsInstalled`, and `osName` through the existing device sync flow.

Follow the #1210 pattern:

1. Add nullable columns to `devices`: `skutype`, `lmsinstalled`, `osname`
   (`currentmode` and `discovered` already exist).
2. Populate the mirror fields from the final merged deviceInfo on insert/update. Preserve omitted PATCH fields and distinguish lmsInstalled=false from missing/unknown. Backfill existing SQL rows and MongoDB documents.
3. Derive `skutype` from the `fwSku` bitmask (below).
4. Implement equivalent filtering, sorting, and pagination behind the same Repository method: SQL WHERE/ORDER BY and MongoDB filters with ordered bson.D sort specifications. Apply filtering and sorting before pagination.

### `skuType` derivation

`fwSku` is a bitmask stored as a decimal string. The frontend already decodes it this way ([sample-web-ui `devices.component.ts`](https://github.com/device-management-toolkit/sample-web-ui/blob/device-type-column/src/app/devices/devices.component.ts#L437-L442), branch `device-type-column`):

```go
func skuTypeFromFWSku(fwSku string) string {
    n, err := strconv.Atoi(fwSku)
    if err != nil {
        return ""
    }
    switch {
    case n&0x10 != 0:
        return "ISM"
    case n&0x08 != 0:
        return "vPro"
    default:
        return "" // or "Non-vPro" — see open question below
    }
}
```

This runs once when `deviceInfo` is written and the result is stored in the
`skutype` column.

## Open questions

### Product

- [ ] Is the #1077 list (`skuType`, `currentMode`, `lmsInstalled`, `osName`, `sort`, `order`) the full set, or do we need any more filter/sort params (e.g. Provisioned State, AMT enabled status from #1093) in this same pass?
- [ ] `sort=currentMode` — alphabetical, or lifecycle order (`Pre-Prov` → `CCM` → `ACM`)? Lifecycle order needs an explicit rank mapping; plain alphabetical can also differ between databases.
- [ ] Do multiple `filter[...]` params combine with AND? Should they also combine with the existing `tags`/`hostname`/`friendlyName` params (today only one filter is applied)?
- [ ] Should `filter[currentMode]` accept stored strings such as “Admin Control Mode”, aliases such as `ACM`/`CCM`, or both?
- [ ] How should missing/invalid `fwSku`, valid Non-vPro values, and both SKU bits set be classified?

### Technical

- [ ] Denormalize every filter/sort field, or only the ones inside `deviceInfo`?
- [ ] Invalid `sort` column or `order` value — return 400, or fall back to the default sort?
- [ ] Should `$count=true` return the filtered count? How do we preserve compatibility with existing clients?
- [ ] What are the case-sensitivity and NULL ordering rules across databases?
- [ ] Should sorting use `guid` as a deterministic tie-breaker?

## Current UI behavior

* Search filters only the currently loaded page, client-side.
* Tag selection is sent to the API with the active tab filter.
* The API currently applies only one filter; tag and tab filters do not combine.
* The active tab is the selected Managed or Discovered tab. You can select multiple tags; they’re sent together and match any selected tag by default. Currently, when tags are selected, the API ignores the active tab filter.

## Revision Log

* June 15 2026: Console issue #1077 was created for device filtering and sorting. Work was paused until discovery was completed. Initial analysis was captured in the wiki by Shradha shortly after.
* Late November–early December 2026: After discovery was completed, the team returned to #1077. The requirements were revised through discussions led by Sudhir, incorporating Ganesh’s input; Sudhir was coordinating with Ganesh and Mike. The wiki history records the documentation changes.
* November 26 – December 2 2026: Sinchana worked on POC:
Console PR #1435: initial Go-based filtering approach, later closed. 
Console draft PR #1437: database-side approach using denormalized fields.
Sample Web UI draft PR #3722: UI prototype. A demo video was also shared for feedback.
* December 3 2026: Sudhir created spike #1451 to assess whether denormalization is needed, particularly for MongoDB. Its outcome is a prerequisite for deciding how to proceed with #1437. Further Sample UI work was paused; the prototype is for UI/UX feedback, with Mike to provide input.
* December 4 2026: After Sinchana requested review of the drafts, spike, issue and demo, Ganesh shared a proposal under discussion, pending consensus:
Keep a client-side search for the current page; Mike will share a draft/sample.
Add fleet-wide backend $filter and $orderby without denormalized fields: evaluate Go filtering or json_extract for SQLite, and JSON queries for Postgres. Continue Mongo analysis separately and avoid breaking Mongo changes unless customers request them.
Add UI controls backed by the fleet-wide API, with accurate counts and a clear distinction from current-page search.
* December 4 2026: Sinchana started spike analysis
* December 8 2026: Mike created https://github.com/device-management-toolkit/sample-web-ui/tree/feat/device-filter-highlight from a feature standpoint -- this is all we were thinking for a device filter. client side first, leverages the existing device filter that we intended to extend, we can later add api side, but this should handle look and feel. Feel free to take and run with it. It doesn't include sort, that would be a separate PR. to be clear , zero console changes required for this part.
* Current status: The direction is still being discussed. No final decision has been made on denormalization, Mongo support or the UI design.

