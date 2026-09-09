# Design notes: server-side filter/sort on `deviceInfo` fields

Status: **draft — approach agreed, a few small questions left.**

## Where this comes from

- **[#1077](https://github.com/device-management-toolkit/console/issues/1077)** — this task, word for word. Endpoint: `GET /api/v1/devices`. New params: `filter[skuType]`, `filter[currentMode]`, `filter[lmsInstalled]`, `filter[osName]`, `sort`, `order`.
- **[#1093](https://github.com/device-management-toolkit/console/issues/1093)** — the parent issue (dashboard + filter/sort + export). It confirms sort should work "by any column".
- **[#858](https://github.com/device-management-toolkit/console/issues/858)** — the original device-discovery request that #1093/#1077 come from.
- **[#1210](https://github.com/device-management-toolkit/console/issues/1210)** — ran into the exact same wall we're about to hit, but for `currentMode`/`discovered` instead of `skuType`/`lmsInstalled`/`osName`. **Conclusion there: denormalize.** They copied those two fields out of the `deviceInfo` blob into real columns on the `devices` table, kept them in sync on every write, and filtered/sorted on the columns directly. That code isn't in this branch yet — it lives on `origin/activated-discovered-filter-api`.

## What we need to filter & sort on (scope for #1077)

| Query param | Backed by | Type |
|---|---|---|
| `filter[skuType]` | new `skutype` column, derived from the `fwSku` bitmask | string (`vPro` / `ISM` / …) |
| `filter[currentMode]` | `currentmode` column (from #1210) | string (`ACM` / `CCM` / …) |
| `filter[lmsInstalled]` | new `lmsinstalled` column | bool |
| `filter[osName]` | new `osname` column | string |
| `sort` + `order` | any of the above, plus existing top-level columns (`hostname`, `friendlyName`, …) | — |

#1093 also mentions Provisioned State and AMT enabled status, but those aren't in #1077. Leaving them out so we don't build more than what's asked.

## Challenge with filter

The API part is easy. The hard part is how we actually check each filter against `deviceInfo`, given we have three databases to support. #1210 hit this same wall and wrote up their thinking in a wiki ADR — worth reading: [API contract update & DB query mechanism to fetch Device Stats](https://github.com/device-management-toolkit/console/wiki/API-contract-update-&-DB-query-mechanism-to-fetch-Device-Stats). They looked at three options, and they apply just as well to `skuType`/`lmsInstalled`/`osName`:

- **Denormalize.** Copy the field out of `deviceInfo` into a real column whenever a device is written; `deviceInfo` stays the source of truth. Plain SQL, no per-engine tricks, works the same on Postgres/SQLite/Mongo, and you can index it. Costs a migration plus a bit of write-path code to keep the column in sync.
- **Query the JSON blob directly** (this is what the original ask literally described). Ruled out by the ADR: Postgres (`::jsonb ->>`) and SQLite (`json_extract`) need different syntax even though they share one code path today, and Mongo can't do this at all since `deviceinfo` is stored as a plain string, not a document — you'd need in-DB JavaScript or a schema change anyway.
- **Compute it in Go.** Load the rows, unmarshal `deviceInfo`, filter in a loop. No schema change, same logic everywhere, but it doesn't scale — you're loading everything into memory, and you lose the ability to push `top`/`skip` paging down to the database.

**The approach adopted to fix this issue was to denormalize the required params (only 2 parameters were needed)**

## Same problem with more parameters here

#1210 fixed this by adding nullable columns, syncing them from `deviceInfo` on every write, and adding one repo method per filter (`GetActivated`, `GetDiscovered`, …) — written twice: once in `internal/usecase/sqldb/device.go` as a SQL `WHERE` clause, once in `internal/usecase/nosqldb/mongo/device.go` as a `bson.M` filter, same method name and signature on both. We do the same:

- Add nullable columns to `devices`: `skutype`, `lmsinstalled`, `osname` (`currentmode`/`discovered` already available).
- Fill them in from `deviceInfo` on insert/update — `deviceInfo` is still the source of truth, the columns are just a queryable copy.
- decode `skutype` based on `fwSku` bitmask (see below).
- Filtering/sorting is then a plain `WHERE`/`ORDER BY` on SQL, or a `bson.M` filter on Mongo — two separate implementations behind the same `Repository` interface, same as #1210.

## `skuType` derivation 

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

We compute this once when `deviceInfo` is written, and store the result in the new `skutype` column — same idea as `currentmode`/`discovered` in #1210.

## Open questions

- [ ] What should `skuType` be when neither bit is set — `""`, or an explicit `"Non-vPro"` label? (#1093 mentions "Non-vPro" as its own bucket.)
- [ ] Do multiple `filter[...]` params AND together? Do they combine with the existing `tags`/`hostname`/`friendlyName` params on `GET /devices`?
- [ ] What happens on a bad `sort` column name or a bad `order` value — 400, or just fall back to the default sort?
- [ ] Is the #1077 list (`skuType`, `currentMode`, `lmsInstalled`, `osName`, `sort`, `order`) the full set, or do we need any more filter/sort params (e.g. Provisioned State, AMT enabled status from #1093) in this same pass?
- [ ] `sort=currentMode` — plain alphabetical order, or a defined lifecycle order (`Pre-Prov` → `CCM` → `ACM`)? Plain `ORDER BY` on the string gives byte/lexicographic order, not the logical provisioning sequence, and that order can differ across Postgres/SQLite/Mongo collations. A lifecycle order needs an explicit rank mapping (e.g. a `CASE`/priority value), which is more than just picking a column to sort by.

