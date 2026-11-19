# Device Identity, Timestamps and Duplicate Records

> **Status:** Draft. The PRs below are open and not merged. The section [Proposed follow-up](#proposed-follow-up-add-an-unreachable-device) is a proposal and is not implemented.

## Summary

Each device record in Console gets a server-managed `id`, a `createdDate`, a `lastUpdated`, a `connectionType` (`CIRA` or `Direct`) and an optional `productType`. Deleting a device flags the record instead of removing it. When a device is added without a GUID, Console reads the AMT UUID from the device and uses it as the GUID, so a later `rpc-go` registration updates the same record instead of creating a second one.

**Parent issue:** `device-management-toolkit/console#1382` (follow-up to `console#843`)

**Repos changed:**

| Repo | PR | Purpose |
|---|---|---|
| `console` | #1383 | Database columns for `id`, `createddate`, `lastupdated`, `producttype`, `connectiontype` (SQLite, Postgres, MongoDB) |
| `console` | #1384 | `id`, `createdDate` and `lastUpdated` on the `/api/v1` device shape, set by the server |
| `console` | #1385 | `connectionType` derived or validated; `productType` accepted |
| `console` | #1386 | Soft delete, and restore when the same GUID is added again |
| `console` | #1387 | Read the AMT UUID when a device is added without a GUID |
| `rpc-go` | #1401 | Sends `connectionType` when it registers a device |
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
    E -- no --> G[Insert: generate id,<br/>set createdDate and lastUpdated,<br/>derive connectionType]
    E -- yes, soft-deleted --> H[Restore the record with the new details.<br/>Keep the original id and createdDate]
    E -- yes, live --> I[409 conflict.<br/>rpc-go then sends a PATCH for the same record]
```

---

## What the API Returns

All new fields are optional. Existing fields and status codes are unchanged, and clients that never send the new fields keep working.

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
| `lastUpdated` | Server | Set on insert and on every edit of device details, including a tags-only edit. Connection status and last-seen updates do not change it. |
| `connectionType` | Server or client | `CIRA` or `Direct`. When omitted, `CIRA` if the record has an MPS username, otherwise `Direct`. Any other value returns 400. |
| `productType` | Client | Optional. Stored as sent. Console does not detect it. |

### Why the AMT UUID lookup can fail

When the lookup fails, the 400 message names the likely cause and keeps the raw error for support.

| Cause | What the message says |
|---|---|
| Connection refused | AMT is not accepting direct connections on 16992/16993. The device may not be activated, or it may be configured for CIRA. |
| Credentials rejected | Check the AMT username and password. |
| TLS handshake failed | Check Use TLS and Allow Self-Signed Certificates against how the device was configured. |
| Unreachable or timed out | Check the hostname, the network path and any firewall. |

---

## One-liners

- **Two identifiers:** `guid` is the AMT hardware UUID and is what `rpc-go` and CIRA present. `id` is Console's own key for the record.
- **Existing rows:** the migration gives old rows default values. The new fields are omitted from the response for such a row until its first edit, and `connectionType` is filled in on that edit.
- **Soft delete:** `DELETE /api/v1/devices/:guid` flags the record. Lists, counts and lookups hide it, and CIRA authentication rejects it. The response shape is unchanged.
- **Restore:** adding a device whose GUID belongs to a soft-deleted record restores that record with the new details.
- **CIRA devices:** they are added by the registration flow, not through the UI. In the UI only their tags can be edited.
- **Direct devices:** they are added through the UI Add Device dialog, which sends no GUID, so the AMT UUID lookup runs.
- **rpc-go:** sends `connectionType` from its existing CIRA flag. It does not send the server-managed fields.
- **All three databases:** SQLite, Postgres and MongoDB behave the same.

---

## Proposed Follow-up: Add an Unreachable Device

Today a failed AMT UUID lookup blocks the add. The proposal lets the user add the device anyway and fixes the GUID later.

```mermaid
flowchart TD
    A[User adds a device in the UI] --> B[Console tries to read the AMT UUID]
    B -- works --> C[Record saved under the AMT UUID]
    B -- fails --> D[UI shows the cause and a warning:<br/>adding now may create a duplicate record]
    D -- user cancels --> E[Nothing is saved]
    D -- user chooses Add anyway --> F[Record saved under a placeholder guid,<br/>marked as not resolved]
    F --> G[User opens the device]
    G --> H[Console tries the AMT UUID lookup again]
    H -- fails --> I[Device stays on the placeholder guid]
    H -- works, UUID is new --> J[guid replaced with the AMT UUID,<br/>record marked as resolved, id unchanged]
    H -- works, UUID already has a record --> K[409: the device is already registered.<br/>UI offers to delete the placeholder]
```

**What Console needs** (one more PR on top of #1387):

| Change | Detail |
|---|---|
| Opt-in on add | An optional flag on `POST /api/v1/devices` that saves the device under a placeholder GUID when the lookup fails. Without the flag, the 400 stays as it is today. |
| Marker on the record | An optional field that says the GUID is a placeholder, so the UI knows which devices to retry. |
| Reason code | A machine-readable cause on the 400, so the UI does not have to parse the message text. |
| Resolve endpoint | Runs the lookup again and replaces the placeholder GUID with the AMT UUID. Needs a new repository method in both `sqldb` and `mongo`. |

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

