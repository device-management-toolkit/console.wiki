# Device Identity, Timestamps and Duplicate Records

> **Status:** Draft. The PRs below are open and not merged. The section [Adding an Unreachable Device](#adding-an-unreachable-device) is built and under review; it has no PR yet. Last updated 2026-12-01.

## Summary

Each device record in Console gets a server-managed `id`, a `createdDate`, a `lastUpdated`, a `connectionType` (`CIRA` or `Direct`) and an optional `productType`. Deleting a device flags the record instead of removing it. When a device is added without a GUID, Console reads the AMT UUID from the device and uses it as the GUID, so a later `rpc-go` registration updates the same record instead of creating a second one.

**Parent issue:** `device-management-toolkit/console#1382` (follow-up to `console#843`)

**Repos changed:**

| Repo | PR | Purpose |
|---|---|---|
| `console` | #1383 | Database columns for `id`, `createddate`, `lastupdated`, `producttype`, `connectiontype` (SQLite, Postgres, MongoDB) |
| `console` | #1384 | `id`, `createdDate` and `lastUpdated` on the `/api/v1` device shape, set by the server |
| `console` | #1385 | `connectionType` rules; `productType` accepted |
| `console` | #1386 | Soft delete, and restore when the same GUID is added again |
| `console` | #1387 | Read the AMT UUID when a device is added without a GUID |
| `rpc-go` | #1401 | Sends `connectionType` from `activate` and from `amtinfo --sync` |
| `sample-web-ui` | #3689 | Add direct devices, tag-only edits for CIRA devices, show the new fields |

The five `console` PRs are stacked and merge in order. `console#1029` is the earlier single PR and is superseded by the stack.

---

## Problem Statement

Console had no creation or update timestamps for a device, and did not record whether a device connects over CIRA or directly. MPS provides both.

The UI Add Device dialog sends a hostname and AMT credentials but no GUID. Console generated a random GUID for that record. `rpc-go` always registers a device under its real AMT UUID, so the GUIDs never matched and the same machine ended up with two records.

---

## High-Level Flow: Adding a Device

```mermaid
flowchart TD
    A[POST /api/v1/devices] --> B{Does the request have a guid?}
    B -- yes --> E
    B -- no --> C[Connect to the device with the hostname<br/>and AMT credentials, read the AMT UUID]
    C --> D{Did the lookup work?}
    D -- yes: use the AMT UUID as the guid --> E{Is there already a record with this guid?}
    D -- no --> F[400 with the likely cause.<br/>Nothing is saved]
    E -- no --> G[Insert: generate id,<br/>set createdDate and lastUpdated,<br/>set connectionType]
    E -- yes, soft-deleted --> H[Restore the record with the new details.<br/>Keep the original id and createdDate]
    E -- yes, live --> I[409 conflict.<br/>rpc-go then sends a PATCH for the same record]
```

The lookup is one WSMAN call to the device, `AMT_SetupAndConfigurationService.GetUuid`. It happens only inside `POST /api/v1/devices`.

---

## What the API Returns

All new fields are optional and additive. Clients that never send them keep working.

```json
{
  "guid": "4c4c4544-004b-4210-8033-b6c04f504633",
  "hostname": "device1.example.com",
  "tags": ["lab"],
  "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
  "createdDate": "2026-05-26T12:00:00Z",
  "lastUpdated": "2026-06-19T09:30:00Z",
  "connectionType": "Direct",
  "productType": "vPro"
}
```

| Field | Set by | Rule |
|---|---|---|
| `id` | Server | Generated on insert. Separate from the hardware UUID in `guid`. Never changes; a value sent by a client is ignored. |
| `createdDate` | Server | Set on insert. Never changes. |
| `lastUpdated` | Server | Set on insert and on every edit of the record. See [Timestamps](#timestamps). |
| `connectionType` | Server or client | `CIRA` or `Direct`. See the rules below. Any other value returns 400. |
| `productType` | Client | Optional. Stored as sent. Console does not detect it. |

### `connectionType` rules

1. A request that sends `CIRA` or `Direct` (any letter case) sets the value.
2. On create, when the request does not send it:
   - the record has an MPS username: `CIRA`;
   - the record is a discovered device with no MPS username: left empty, because Console does not know yet;
   - otherwise: `Direct`.
3. A PATCH that does not send it, or sends it empty, keeps the stored value. A value is derived (rule 2) only when the record has none.
4. `rpc-go` sends it from `activate` (`CIRA` when the profile has CIRA, otherwise `Direct`) and from `amtinfo --sync` (`CIRA` when AMT has an MPS configured, `Direct` when AMT confirms it has none, nothing when it could not read that).
5. The UI shows the stored value. For a discovered device with no value and no MPS username, the Connection column is blank.

### Why the AMT UUID lookup can fail

When the lookup fails, the response is 400 and the message names the likely cause.

| Cause | What the message says |
|---|---|
| Connection refused | AMT is not accepting direct connections on 16992/16993. The device may not be activated, or it may be configured for CIRA. |
| Credentials rejected | Check the AMT username and password. |
| TLS handshake failed | Check Use TLS and Allow Self-Signed Certificates against how the device was configured. |
| Unreachable or timed out | Check the hostname, the network path and any firewall. |

---

## Timestamps

- **Meaning:** `lastUpdated` is the last edit of the device record. It is not the last activity of the device; connection status and last-seen updates do not change it.
- **Where they are shown:** the device General tab in the UI, as "Added" and "Last Updated", in the browser's local date and time format. The API returns RFC 3339 UTC.
- **Sorting and filtering:** not supported on these fields. They are not indexed.
- **Relation to duplicates:** none. Duplicate handling uses `guid` only.

| Event | `createdDate` | `lastUpdated` |
|---|---|---|
| Add | set | set to the same value |
| Edit, including tags only | unchanged | updated |
| `rpc-go` sync (PATCH), even when nothing changed | unchanged | updated |
| Soft delete | unchanged | unchanged |
| Restore by adding the same GUID again | unchanged | updated |
| GUID confirmed for a device added while unreachable | unchanged | updated |
| Connection status or last-seen change | unchanged | unchanged |

Rows that existed before this change have empty `createdDate` and `lastUpdated`. An empty value means "not recorded"; it is not a creation time. `lastUpdated` is filled in on the row's next edit.

---

## One-liners

- **Two identifiers:** `guid` is the AMT hardware UUID and is what `rpc-go` and CIRA present. `id` is Console's own key for the record.
- **GUID form:** Console stores and compares `guid` in lowercase. The same GUID in upper case is treated as the same device (409 on a second add).
- **Client-supplied GUID:** when a request includes a `guid`, Console uses it as sent and does not check it against the device.
- **Uniqueness:** `guid` is unique in the database on all three backends. If a UI add and an `rpc-go` registration arrive at the same time, the second insert fails on that constraint and returns 409.
- **Soft delete:** `DELETE /api/v1/devices/:guid` flags the record. Lists, counts and lookups hide it, and CIRA authentication rejects it. The response shape is unchanged.
- **Restore:** adding a device whose GUID belongs to a soft-deleted record restores that record. The response is 201, the same as a new add, and does not say that a restore happened. The new request's details replace the old ones (tags and credentials are not merged); `id` and `createdDate` are kept. Any caller who can add devices can restore one.
- **CIRA devices:** they are added by the registration flow, not through the UI. In the UI only their tags can be edited.
- **Direct devices:** they are added through the UI Add Device dialog, which sends no GUID, so the AMT UUID lookup runs.
- **All three databases:** SQLite, Postgres and MongoDB behave the same.

---

## Adding an Unreachable Device

A failed AMT UUID lookup blocks the add. Devices are sometimes unreachable for network reasons, so the user can choose to add the device anyway and Console confirms the GUID later.

```mermaid
flowchart TD
    A[User adds a device in the UI] --> B[Console tries to read the AMT UUID]
    B -- works --> C[Record saved under the AMT UUID]
    B -- fails --> D[Dialog shows the cause and a warning:<br/>the device may appear twice]
    D -- user cancels --> E[Nothing is saved]
    D -- user chooses Add anyway --> F[Record saved under a placeholder guid,<br/>marked guidUnresolved]
    F --> G[User opens the device from the list]
    G --> H[Console tries the AMT UUID lookup again]
    H -- fails --> I[Device stays on the placeholder guid]
    H -- works, UUID is new --> J[guid replaced with the AMT UUID,<br/>marker cleared, id and createdDate unchanged]
    H -- works, UUID has a soft-deleted record --> K[That record is restored with these details.<br/>The placeholder is removed]
    H -- works, UUID has a live record --> L[409: the device is already registered.<br/>UI offers to delete this entry]
```

---

## Backward Compatibility

| Area | Compatible | Notes |
|---|---|---|
| New fields | Yes | Optional and additive. |
| Soft delete | Yes | Same status codes. Adding a deleted GUID again still returns 201. |
| Older `rpc-go` | Yes | A build that does not send `connectionType` still registers and syncs. |
| Error format | Yes | Errors keep the existing `{"error": "...", "message": "..."}` shape. |
| `POST /api/v1/devices` without a `guid` | **Changed** | It used to save the device under a random GUID even when the device was offline. It now needs a reachable device and AMT credentials, or returns 400. `allowUnresolved=true` saves the device anyway. |

---

## Known Gaps

| Gap | Detail |
|---|---|
| Migration order | The two new migrations are numbered lower than one already on `main`, so a database that has run current `main` would skip them. They will be renumbered before merge. |
| Rows from before this change | `id` and `createdDate` are never filled in for an existing row; `lastUpdated` and `connectionType` are filled in on its next edit. A backfill is not part of these PRs. |
| GUID byte order | Not yet verified on a device that the AMT UUID Console reads and the UUID `rpc-go` reports are always in the same byte order. |
| Raw device reply in the error | The "credentials rejected" message is followed by AMT's HTML reply. |
| Timeout message on Windows | A filtered port or unreachable host returns the generic lookup message after about 21 seconds, not the unreachable message. |
| AMT calls on a deleted device | `/api/v1/amt/*` on a soft-deleted device still contacts the device and returns 500, not 404. |
| Sync after delete | The next `rpc-go` sync restores a soft-deleted device, as a discovered device. |
| `lastUpdated` on sync | Every `rpc-go` sync updates `lastUpdated`, even when nothing changed. |

---

## Response to Review Feedback

Responses to the feedback below, from Sudhir Pola (2026-11-19).

### Priority items

| # | Feedback | Response |
|---|---|---|
| 1 | Reconsider the 400 status for lookup failures; consider 422, 502, 504. | 400 is kept and is deliberate. Console already reports this kind of use-case error as 400 across `/api/v1`. A 5xx on an add request would look like a Console fault to monitoring and to scripts that retry on 5xx. 401 was considered and rejected for the reason given in the feedback. Telling the causes apart is handled by item 2. |
| 2 | Add a machine-readable reason code now. | Agreed on the need. It is outside the scope of #1382 and will be a separate issue and PR. The existing error format stays: `error` and `message` remain strings, and one optional string field `code` is added beside them, so existing clients are not affected. The proposed nested shape `{"error": {"code", "message"}}` would break `/api/v1` clients that read `error` as a string. The same PR will remove the raw device reply from the message and classify failures by error type instead of by text. |
| 3 | Fix the backward-compatibility claim. | Accepted. The claim is replaced by the [Backward Compatibility](#backward-compatibility) table, which states the change to `POST` without a `guid`. "Add anyway" is being built now and ships with this work. |

### Functional gaps

| Feedback | Response |
|---|---|
| GUID canonicalization: case and byte order. | Case is handled: `guid` is stored and compared in lowercase. Byte order is not yet verified on a device and is listed under Known Gaps. |
| Insert race between a UI add and an `rpc-go` registration. | Covered by the existing unique constraint on `guid` (SQL primary key and unique constraint; MongoDB unique index). The second insert returns 409, and `rpc-go` then sends a PATCH. |
| Restore on POST: status, visibility, replace or merge, who may restore. | Documented under One-liners: 201; the response does not say a restore happened; details are replaced, `id` and `createdDate` kept; any caller who can add devices can restore. |
| Client-supplied GUID is never verified. | Accepted as is and now stated under One-liners. |
| Existing rows: prefer a backfill. | Not done in these PRs. The current behaviour and its limit (`id` and `createdDate` stay empty on old rows) are listed under Known Gaps. A backfill migration can be a follow-up. |

### Timestamps

| Feedback | Response |
|---|---|
| Name a consumer and the format. | The UI General tab, as "Added" and "Last Updated", in local date and time. |
| Sort, filter, index. | Not supported; not indexed. |
| Parity with MPS. | Field names follow the issue. A field-by-field comparison with MPS has not been done. |
| Does `lastUpdated` change on restore, soft delete, resolve, and a no-change `rpc-go` PATCH? | Yes, no, yes, yes. See the table under [Timestamps](#timestamps). |
| "Last configuration change", not "last activity". | Stated under Timestamps. |
| Value on migrated rows. | Empty, meaning not recorded. Stated under Timestamps. |
| Relation to duplicate handling. | None. |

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
