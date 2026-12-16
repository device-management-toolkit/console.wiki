# Device Identity, Timestamps and Duplicate Records

> **Status:** All PRs listed below are merged into `main` (2026-12-15 and 2026-12-16). Last updated 2026-12-16.
>
> **Parent issue:** device-management-toolkit/console#1382 (follow-up to console#843).

## Summary

The main goal is to avoid creating two records for the same AMT device when it is added through the UI and later registered by `rpc-go`.

Console now uses the real AMT UUID whenever possible. It also adds a stable record ID, device metadata, optional soft delete, and support for adding a direct device before its identity can be verified.

## Problem Statement

Previously, the UI added a device using a randomly generated GUID, while `rpc-go` registered the same device using its actual AMT UUID. Console treated them as two different devices.

Now both registration paths use the same AMT GUID when the device is reachable, so they can refer to the same record.

## Device Identity Model

- **`id`:** Server-generated identity of the Console record. It stays the same if that record's placeholder GUID is replaced.
- **`guid`:** AMT device identity, used for API lookups and duplicate detection. Console stores and compares GUIDs in lowercase. A supplied GUID is used without verifying it against AMT.

## High-Level Flow: Adding a Device

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 22, "padding": 8}}}%%
flowchart LR
    A[Add device] --> B{GUID supplied?}
    B -- Yes --> E{Existing GUID?}
    B -- No --> C[Read AMT UUID]
    C -- Success --> E
    C -- Failure --> F{Direct + Add anyway?}
    F -- Yes --> H[201: Save Unverified]
    F -- No --> G[400: Not saved]
    E -- None --> I[201: Create]
    E -- Active --> J[409: Conflict]
    E -- Soft-deleted --> K[201: Restore]
```

Console reads the AMT UUID directly using the hostname and AMT credentials (`AMT_SetupAndConfigurationService.GetUuid`, up to 15 seconds). GUID uniqueness is enforced in SQLite, Postgres and MongoDB.

On an active-record conflict, the UI offers **Move to Managed** if the existing device is in Discovered; `rpc-go` updates the existing record. Restore applies when soft delete is enabled.

## What the API Returns

The following fields are optional additions to the device API.

| Field | Purpose |
|---|---|
| `id` | Stable Console record ID |
| `createdDate` | When the record was created |
| `lastUpdated` | When the last accepted record update occurred |
| `connectionType` | `CIRA` or `Direct`, when known |
| `productType` | Optional client-provided product information, stored as sent |

The server manages `id`, `createdDate` and `lastUpdated`; they are read-only in OpenAPI.

### `connectionType` rules

- Console accepts `CIRA` or `Direct` (case-insensitive); invalid values return 400.
- If not supplied, Console infers CIRA from the presence of an MPS username, otherwise Direct. For a discovered device without an MPS username, it leaves the type unknown.
- Updates preserve the stored type unless the client supplies a value, the type is missing, or the MPS username changes and the type needs to be inferred again.
- `rpc-go activate` sends the type when creating a record based on the activation profile (MPS address and certificate for CIRA); `activate --local` does not send it. After activation and on `amtinfo --sync`, `rpc-go` reports AMT's actual remote access status when known.

The UI displays the stored connection type (blank if unknown). Console still routes by MPS username, not by `connectionType`. An explicitly supplied type can therefore differ from the routing behavior.

### Timestamps

- `createdDate` is set on creation and preserved for the same record.
- `lastUpdated` is set on creation and advances on accepted updates (including tag edits, syncs with unchanged values, restore and GUID resolution). Soft delete, connection-status/last-seen changes, and requests with no editable fields do not advance it.

These are record metadata, not device activity or duplicate-detection criteria. The UI shows **Added** and **Last Updated** on the General tab in local time. The API uses UTC RFC 3339 with nine fractional digits (also for the soft-delete date). Timestamp sorting, filtering and indexing are not supported.

## Adding an Unreachable Device

If a direct device cannot be verified, the UI shows the lookup failure and allows the user to fix the details or select **Add anyway**. The add button is disabled while the lookup is running.

- **Add anyway** retries using `POST /api/v1/devices?allowUnresolved=true`. Console creates a placeholder GUID and sets `deviceInfo.guidUnresolved: true`; the UI displays **Unverified**. Console owns this marker.
- CIRA devices cannot use placeholder GUIDs and must be added with their GUID.
- When an unverified device is opened, the UI calls `POST /api/v1/devices/resolve/{guid}` to verify its identity.

| Verification result | Console behavior |
|---|---|
| UUID still unavailable | Keep the placeholder and return 400 with the reason. |
| Real GUID is available and unused | Replace the placeholder GUID and clear the unverified marker, preserving the record ID and creation date. |
| Real GUID belongs to an active record | Return 409; keep both records and allow the user to delete the placeholder. Automatically merging records is not supported. |
| Real GUID belongs to a soft-deleted record | If soft delete is enabled, restore that record with the new details and remove the placeholder. Preserve the restored record's own ID and creation date. |

The resolution operation preserves edits made during the lookup. If concurrent updates prevent resolution after three attempts, Console returns 409 without resolving the GUID.

### API errors

- **400:** Unable to retrieve the AMT UUID (for example, missing connection details, unreachable device, refused/closed connection, invalid credentials, or TLS failure). A CIRA device cannot be saved using a placeholder.
- **409:** An active record already uses the GUID, or concurrent changes prevent GUID resolution. For an existing-device conflict, the response includes `guid` and `discovered` so the UI can offer the appropriate action.

Errors retain the `error` and `message` fields. Detailed technical errors go to the Console log; machine-readable failure codes are deferred.

## Soft Delete

Soft delete is **disabled by default**. Enable it with `app.soft_delete_devices: true` in `config.yml` or `APP_SOFT_DELETE_DEVICES=true`.

| Default behavior | Soft delete enabled |
|---|---|
| Delete permanently removes the record. | Delete marks the record as deleted and clears its stored passwords. |
| Adding the same GUID creates a new record. | Adding the same GUID restores the original record, preserving its ID and creation date. Other details, including credentials, come from the new request. |

Deleted devices are hidden from lists and lookups; device operations and CIRA login return 404. A restore returns 201 and is allowed for anyone who can add devices; the response does not distinguish restore from creation.

Console clears cached connections on delete/restore. A device still running `rpc-go` sync can be registered again on its next sync in either mode.

## Backward Compatibility

- New fields are optional. Older `rpc-go` versions can still register and sync devices.
- Delete behavior and status codes are unchanged by default; soft delete is opt-in.
- Error responses keep the existing format, with additional fields on existing-device conflicts.
- **Behavior change:** A POST without a GUID previously created a random GUID even for offline devices. It now attempts a lookup and returns 400 if the lookup fails, unless a direct device is explicitly added with `allowUnresolved=true`.

### Existing records after upgrade

- Records without an `id` receive one at Console startup, including soft-deleted records. The backfill is safe to rerun, works in batches of 500 for up to one minute, and logs failures for retry on the next startup.
- `createdDate` remains empty because the original creation time is unknown.
- `lastUpdated` and, where possible, `connectionType` are populated on the next accepted update.
- Empty fields are omitted from API responses.

## Known Gaps

- Existing duplicates are not merged automatically; an unverified record may coexist with a verified record.
- Client-supplied GUIDs are not verified against AMT. Byte order has been checked on one AMT 15 device.
- A soft-deleted record reserves its GUID across tenants. There is no permanent removal option while soft delete is enabled; this is a follow-up before enabling it by default.
- Routing still uses MPS username. Logging mismatches and routing by connection type are follow-up work.
- Machine-readable AMT lookup failure codes are deferred; **Add anyway** is offered for any failed direct-device lookup, not just network failures.
- Validation was documented on one AMT 15 and one AMT 11 device. Results for other AMT generations are not documented; MPS parity has not been evaluated.

## Implementation References

All PRs are merged.

| Area | Repository / PRs |
|---|---|
| Database fields, API metadata and existing ID backfill | console #1383, #1384, #1498 |
| Connection type and product type | console #1385 |
| Soft delete and restore | console #1386 |
| AMT UUID lookup and unresolved-device handling | console #1387, #1445, #1446 |
| Registration and sync | rpc-go #1401 |
| Direct add, CIRA editing, metadata display and unverified devices | sample-web-ui #3689, #3737, #3755 |

The original console#1029 PR was replaced by this set.

## Response to Review Feedback

Thanks to Sudhir Pola for the November 19 review. Here is the status of the feedback.

- **Lookup errors:** HTTP 400 is retained to match Console's API. HTTP 401 was considered and rejected because the UI could interpret it as session expiry. A machine-readable reason code is a follow-up.
- **Registration:** The POST behavior change and Add anyway option are described in [Backward Compatibility](#backward-compatibility).
- **GUIDs and duplicates:** Lowercase comparison, the AMT 15 byte-order check, database uniqueness, `rpc-go` conflict handling and the unverified-GUID limitation are described above.
- **Restore:** See [Soft Delete](#soft-delete) for the status code, authorization and field handling.
- **Timestamps:** See [Timestamps](#timestamps) for their meaning, exceptions and UI display. They do not affect duplicate detection; sorting, filtering and indexing are not supported.
- **Existing rows:** Startup backfills record IDs only; unknown historical creation dates stay empty.
- **Still open:** MPS parity has not been evaluated.

---

## Review Feedback

### Priority items

1. **Reconsider the 400 status for lookup failures.**
   - The request is well-formed in all four failure cases. The failure is on the device or network side.
   - Do not use 401 for rejected credentials, because the UI may treat it as session expiry. Record that 401 was considered and rejected.
   - Consider 422 for unusable input and 502/504 for unreachable or timed-out devices. If 400 stays, state that it is a deliberate choice.
   - Recommended codes per failure cause:

   | Failure Cause | Recommended Code | Why It Fits |
   |---|---|---|
   | Connection refused | 502 Bad Gateway | Console acted as a gateway and received a connection refusal from the upstream AMT device. |
   | Credentials rejected | 422 Unprocessable Content | The client submitted syntactically valid JSON, but the semantic values (username/password) failed authentication against the target device. Avoid 401, as 401 implies the user is unauthenticated with Console, not with the downstream AMT device. |
   | TLS handshake failed | 502 Bad Gateway or 422 | Use 422 if the user supplied invalid TLS flags in the request payload, or 502 if the upstream device's certificate is misconfigured. |
   | Unreachable or timed out | 504 Gateway Timeout | Console acted as a gateway and timed out waiting for a response from the target AMT host. |

2. **Add a machine-readable reason code now.** The follow-up lists it as new work, but without it the first release freezes a text-only contract.
   - **What it is:** a short, stable string in the error body that names the failure cause, separate from the human-readable message. Clients branch on the code and show or log the message.
   - **Why now:** today the only signal is the message text, so the UI would have to match on wording such as "Check the AMT username and password". Any rewording, or a translated message, silently breaks that logic. Once clients depend on text, changing it later is a breaking change.
   - **Where it is needed:** the "add anyway" flow in the follow-up must tell a credentials failure (the user can fix it) from an unreachable device (the user may choose to add anyway). It also lets the UI highlight the right field, for example the password input.
   - **Rules:**
     - Codes are an enum, documented, and never reused or renamed.
     - The message may change freely and is not part of the contract.
     - The same field set is used for every error, so a validation 400 such as an invalid `connectionType` also carries a code.
   - **Proposed codes:**

     | Code | Failure cause | HTTP status |
     |---|---|---|
     | `AMT_CONNECTION_REFUSED` | Connection refused | 502 |
     | `AMT_AUTH_FAILED` | Credentials rejected | 422 |
     | `AMT_TLS_FAILED` | TLS handshake failed | 502 or 422 |
     | `AMT_UNREACHABLE` | Unreachable or timed out | 504 |
     | `INVALID_CONNECTION_TYPE` | `connectionType` is not `CIRA` or `Direct` | 400 |

   - **Example body:**

     ```json
     {
       "error": {
         "code": "AMT_AUTH_FAILED",
         "message": "Check the AMT username and password."
       }
     }
     ```

   - The raw error stays in the server log, not in the body.
3. **Fix the backward-compatibility claim.** "Existing status codes are unchanged" is not accurate. A POST without a GUID used to succeed for an offline device and now fails. Reword the claim, or make the lookup opt-in until "add anyway" ships.

### Functional gaps

- **GUID canonicalization:** case and SMBIOS vs AMT byte order can still produce duplicates. Define the canonical form used by the lookup and by `rpc-go`.
- **Insert race:** a UI add and an `rpc-go` registration can both pass the existence check. Specify a unique constraint and map a violation to 409.
- **Restore on POST:**
  - What status code does it return, 201 or 200?
  - Does the caller know a restore happened?
  - Are old tags, credentials and links replaced or merged?
  - Who may resurrect a record deleted by someone else?
- **Client-supplied GUID** is never verified against the device. If that is accepted, say so.
- **Existing rows:** fields that appear only after the first edit are awkward for clients. Prefer a backfill.

### Timestamps: `createdDate` and `lastUpdated`

The doc says how they are set but not how they are used.

- No consumer is named. `sample-web-ui` will "show the new fields", but where and in what format is not stated.
- No statement on sort or filter support, or on indexing.
- Parity with MPS is implied but not specified.
- State whether `lastUpdated` changes on:
  - restore
  - soft delete
  - resolve
  - an `rpc-go` PATCH that changes nothing
- Say that `lastUpdated` means "last configuration change", not "last activity".
- Define the value on migrated rows and note that it should not be read as the real creation time.
- Explain how the timestamps relate to duplicate handling, if there any related ?
