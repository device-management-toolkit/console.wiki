# Device Identity, Timestamps and Duplicate Records

> **Status:** All PRs below are open, in draft, and not merged. Last updated 2026-12-03.

## Summary

This work does three things for device records in Console:

1. **Identity and timestamps.** Every device gets an `id`, a `createdDate` and a `lastUpdated`, all set by Console.
2. **Connection type.** Every device records whether it connects through `CIRA` or `Direct`.
3. **No more duplicate records.** When a device is added from the UI, Console reads the AMT UUID from the device and uses it as the GUID. A later `rpc-go` registration then finds the same record.

It also adds an optional soft delete and a way to add a device that Console cannot reach yet.

**Parent issue:** `device-management-toolkit/console#1382` (follow-up to `console#843`)

**Pull requests:**

| Repo | PR | What it does |
|---|---|---|
| `console` | #1383 | Database columns for the new fields (SQLite, Postgres, MongoDB) |
| `console` | #1384 | `id`, `createdDate` and `lastUpdated` in the device API, set by the server |
| `console` | #1385 | `connectionType` rules; `productType` accepted |
| `console` | #1386 | Optional soft delete, and restore when the same GUID is added again |
| `console` | #1387 | Read the AMT UUID when a device is added without a GUID |
| `console` | #1445 | Add a device that cannot be reached, under a placeholder GUID |
| `console` | #1446 | Check such a device again and move it to its real GUID |
| `rpc-go` | #1401 | Sends `connectionType` from `activate` and from `amtinfo --sync` |
| `sample-web-ui` | #3689 | Add direct devices, tags-only edit for CIRA devices, show the new fields |
| `sample-web-ui` | #3737 | "Add anyway" in the Add Device dialog, and the "Unverified" badge |

The seven `console` PRs are stacked and merge in order, #1383 first. `console#1029` is the earlier single PR and is replaced by this stack.

---

## Problem Statement

- Console did not record when a device was added or last edited.
- Console did not record whether a device connects through CIRA or directly.
- The UI Add Device dialog sends a hostname and AMT credentials, but no GUID. Console made up a random GUID for that record. `rpc-go` always registers a device under its real AMT UUID. The two GUIDs never matched, so the same machine got two records.

---

## High-Level Flow: Adding a Device

```mermaid
flowchart TD
    A[POST /api/v1/devices] --> B{Does the request have a guid?}
    B -- yes --> E
    B -- no --> C[Console connects to the device<br/>and reads the AMT UUID]
    C --> D{Did that work?}
    D -- yes: the AMT UUID becomes the guid --> E{Is there already a record with this guid?}
    D -- no --> F[400 with a short reason.<br/>Nothing is saved]
    E -- no --> G[New record: id, createdDate,<br/>lastUpdated and connectionType are set]
    E -- yes --> I[409 conflict.<br/>rpc-go then updates the same record]
```

Console reads the AMT UUID with one call to the device (`AMT_SetupAndConfigurationService.GetUuid`). It always connects directly to the hostname for this, using the AMT username and password from the request.

---

## What the API Returns

All new fields are optional. Clients that do not know them keep working.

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
| `id` | Server | Created when the device is added. Never changes. A value sent by a client is ignored. |
| `createdDate` | Server | Set when the device is added. Never changes. |
| `lastUpdated` | Server | Set when the device is added and on every edit. See [Timestamps](#timestamps). |
| `connectionType` | Server or client | `CIRA` or `Direct`. See the rules below. |
| `productType` | Client | Optional. Stored as sent. |

`id`, `createdDate` and `lastUpdated` are marked read-only in the OpenAPI schema.

### `connectionType` rules

1. If the request sends `CIRA` or `Direct` (any letter case), that value is stored. Any other value returns 400.
2. When a device is added and the request does not send a value (or sends it empty):
   - the device has an MPS username: `CIRA`;
   - the device is a discovered device with no MPS username: left empty, because Console does not know yet;
   - otherwise: `Direct`.
3. An edit that does not send a value (or sends it empty) keeps the stored value. A device that has none gets one by rule 2.
4. `rpc-go` sends the value from `activate` and from `amtinfo --sync`: `CIRA` when AMT has an MPS configured, `Direct` when AMT confirms it has none, and nothing when it could not tell.
5. The UI shows the stored value. For a discovered device with no value, the Connection column is blank.

### When Console cannot read the AMT UUID

The request returns 400 and nothing is saved. The message is one short sentence. The full technical error goes to the Console log, not to the response.

| What happened | Message |
|---|---|
| Hostname, username or password is missing | guid was omitted, so hostname, username, and password are required to read the AMT UUID from the device |
| The device refused the connection | `<host>` refused the connection. AMT may not be activated, or the device uses CIRA. |
| The device closed the connection | `<host>` closed the connection before answering. One possible cause is that the device is configured for CIRA. |
| AMT rejected the login | `<host>` rejected the AMT username or password. |
| The secure connection failed | The secure connection to `<host>` failed. Check Use TLS and Allow Self-Signed Certificates. |
| The host did not answer | `<host>` could not be reached. Check the hostname and the network. |
| Anything else | Console could not read the AMT UUID from `<host>`. |

---

## Timestamps

- `lastUpdated` is the last edit of the device record. It is not the last time the device was seen. Connection status and last-seen updates do not change it.
- The UI shows both values on the device General tab as "Added" and "Last Updated", in the browser's local date and time. The API returns RFC 3339 UTC.
- Sorting and filtering on these fields is not supported.
- They play no part in duplicate handling. That uses `guid` only.

| Event | `createdDate` | `lastUpdated` |
|---|---|---|
| Device added | set | set to the same value |
| Edit, including tags only | unchanged | updated |
| Edit that names no editable field | unchanged | unchanged |
| `rpc-go` sync, even when nothing changed | unchanged | updated |
| Soft delete | unchanged | unchanged |
| Restore by adding the same GUID again | unchanged | updated |
| Placeholder GUID replaced by the real one | unchanged | updated |
| Connection status or last-seen change | unchanged | unchanged |

Devices that existed before this change have empty `createdDate` and `lastUpdated`. Empty means "not recorded". `lastUpdated` is filled in on the next edit.

---

## Soft Delete

Soft delete is **off by default**. Turn it on with `app.soft_delete_devices: true` in `config.yml`, or `APP_SOFT_DELETE_DEVICES=true`.

| | Off (default) | On |
|---|---|---|
| `DELETE /api/v1/devices/:guid` | Removes the record, as before | Keeps the record and marks it as deleted |
| Deleted device in lists, counts and lookups | Gone | Hidden |
| Calls to a deleted device (`GET`, `PATCH`, `/api/v1/amt/*`, CIRA login) | 404 | 404 |
| Adding the same GUID again | New record with a new `id` | The old record is restored. It keeps its `id` and `createdDate`; the other details come from the new request |

With soft delete on, a restore returns 201, the same as a new add. The response does not say that a restore happened. Anyone who can add devices can restore one.

---

## Adding an Unreachable Device

Sometimes Console cannot reach a device when it is added, for example because AMT is not activated yet. The user can add it anyway and Console checks it again later.

```mermaid
flowchart TD
    A[User adds a device in the UI] --> B[Console tries to read the AMT UUID]
    B -- works --> C[Device saved under its AMT UUID]
    B -- fails --> D[Dialog shows the reason<br/>and an Add anyway button]
    D -- user cancels --> E[Nothing is saved]
    D -- Add anyway --> F[Device saved under a placeholder guid<br/>and shown as Unverified]
    F --> G[User opens the device]
    G --> H[Console tries to read the AMT UUID again]
    H -- fails --> I[Device stays Unverified]
    H -- works, no other record has this UUID --> J[Device moves to its real guid.<br/>id and createdDate stay the same]
    H -- works, a live record has this UUID --> L[409: already registered.<br/>UI asks whether to delete this entry]
```

- **API:** `POST /api/v1/devices?allowUnresolved=true` saves the device under a placeholder GUID when the lookup fails. Without the parameter nothing changes: a failed lookup returns 400.
- **Marker:** such a device has `deviceInfo.guidUnresolved: true`. Only Console sets or clears it.
- **Check again:** `POST /api/v1/devices/resolve/{guid}` retries the lookup and returns the device as it is afterwards. The UI calls it when an Unverified device is opened.
- **Nothing is merged.** If the real GUID already has its own record, Console returns 409 and both records stay. The user decides which one to delete.
- With soft delete on, if the real GUID belongs to a deleted record, that record is restored with these details and the placeholder is removed.

---

## One-liners

- **Two identifiers:** `guid` is the AMT hardware UUID, which `rpc-go` and CIRA use. `id` is Console's own key for the record.
- **GUID letter case:** Console stores and compares `guid` in lowercase. The same GUID in upper case is the same device.
- **GUID sent by the client:** used as sent. Console does not check it against the device.
- **Uniqueness:** `guid` is unique in the database. If a UI add and an `rpc-go` registration arrive together, the second one gets 409.
- **CIRA devices:** registered by `rpc-go`, not added in the UI. In the UI only their tags can be edited.
- **Direct devices:** added in the UI Add Device dialog, which sends no GUID, so Console reads the AMT UUID.
- **All three databases:** SQLite, Postgres and MongoDB behave the same.

---

## Backward Compatibility

| Area | Compatible | Notes |
|---|---|---|
| New fields | Yes | Optional. |
| Delete | Yes | Unchanged by default. Soft delete is opt-in and keeps the same status codes. |
| Older `rpc-go` | Yes | A build that does not send `connectionType` still registers and syncs. |
| Error format | Yes | Errors keep the `{"error": "...", "message": "..."}` shape. |
| `POST /api/v1/devices` without a `guid` | **Changed** | It used to save the device under a random GUID even when the device was offline. It now needs a reachable device and AMT credentials, or returns 400. `allowUnresolved=true` saves the device anyway. |

---

## What Was Tested

Tested on 2026-12-03 with an AMT 15 and an AMT 21 device, against Console, `rpc-go` and the UI built from these PRs.

- `rpc-go` sync creates one record per device, and a second sync updates the same record.
- Adding an existing GUID again returns 409, also in upper case.
- Edits keep `id`, `createdDate` and `connectionType`.
- With soft delete on: a deleted device returns 404 everywhere, and adding it again restores it with the same `id`.
- Add anyway, the Unverified badge and the check on open work in the UI.
- A device added while AMT was deactivated and then activated with `rpc-go` ends up with two records. Opening the first one returns 409 and the UI offers to delete it.
- The AMT UUID that Console reads matched the UUID that `rpc-go` reports on the AMT 15 device.

---

## Known Gaps

| Gap | Detail |
|---|---|
| Devices from before this change | `id` and `createdDate` stay empty on existing devices. `lastUpdated` and `connectionType` are filled in on the next edit. A backfill is not part of these PRs. |
| `lastUpdated` on sync | Every `rpc-go` sync updates `lastUpdated`, even when nothing changed. |
| Sync after a soft delete | With soft delete on, the next `rpc-go` sync restores a deleted device. |
| Use TLS does not match the device | Console reports "refused the connection". The message does not mention the Use TLS setting. |
| A failed check on open is silent | When the check of an Unverified device fails, the device just stays Unverified. The UI does not say why. |
| Not yet tested on a device | A check that succeeds and moves the record to its real GUID, and a first add from the UI that reads the AMT UUID successfully. |
| Machine-readable error code | Not part of these PRs. See the response below. |
| `rpc-go` and Use TLS on older AMT | After an ACM activation `rpc-go` marks the device as Use TLS in Console. That is right from AMT 18 on, but wrong on older AMT when the profile has TLS off. This is existing `rpc-go` behaviour and needs its own fix. |

---

## Response to Review Feedback

Responses to the feedback below, from Sudhir Pola (2026-11-19).

### Priority items

| # | Feedback | Response |
|---|---|---|
| 1 | Reconsider the 400 status for lookup failures; consider 422, 502, 504. | 400 is kept on purpose. Console already reports this kind of error as 400 across `/api/v1`. A 5xx on an add request would look like a Console fault to monitoring and to scripts that retry on 5xx. 401 was considered and rejected for the reason given in the feedback. Telling the causes apart is covered by item 2. |
| 2 | Add a machine-readable reason code now. | Agreed on the need. It is outside the scope of #1382 and will be a separate issue and PR. The existing error format stays: `error` and `message` remain strings, and one optional string field `code` is added beside them, so existing clients are not affected. The proposed nested shape `{"error": {"code", "message"}}` would break `/api/v1` clients that read `error` as a string. The raw device reply is already removed from the message in #1387. |
| 3 | Fix the backward-compatibility claim. | Accepted. The claim is replaced by the [Backward Compatibility](#backward-compatibility) table, which states the change to `POST` without a `guid`. "Add anyway" is built (#1445, #1446, `sample-web-ui#3737`). |

### Functional gaps

| Feedback | Response |
|---|---|
| GUID canonicalization: case and byte order. | Case is handled: `guid` is stored and compared in lowercase. Byte order matched on the AMT 15 test device; see [What Was Tested](#what-was-tested). |
| Insert race between a UI add and an `rpc-go` registration. | Covered by the unique constraint on `guid` in all three databases. The second insert returns 409, and `rpc-go` then updates the record. |
| Restore on POST: status, visibility, replace or merge, who may restore. | See [Soft Delete](#soft-delete): 201; the response does not say a restore happened; details are replaced, `id` and `createdDate` kept; anyone who can add devices can restore. Soft delete is now off by default. |
| Client-supplied GUID is never verified. | Accepted as is and stated under One-liners. |
| Existing rows: prefer a backfill. | Not done in these PRs. Listed under Known Gaps. A backfill migration can be a follow-up. |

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
