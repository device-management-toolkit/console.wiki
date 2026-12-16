# Device Identity, Timestamps and Duplicate Records

> **Status:** All PRs below are merged into `main` (2026-12-15 and 2026-12-16). Last updated 2026-12-16.

## Summary

This change separates the Console record ID from the AMT device GUID and adds server-managed timestamps. Console also records whether a device uses `CIRA` or `Direct` when it can determine the connection type. For records created before the upgrade, see [Existing records after upgrade](#existing-records-after-upgrade).

When the UI adds a reachable device without a GUID, Console now reads the real AMT UUID. A later `rpc-go` registration using the same GUID matches that record instead of creating a second one. This addresses the original duplicate-registration path. It does not merge existing duplicates or guarantee that a placeholder and a verified record cannot coexist.

The change also adds opt-in soft delete and an explicit way to register a direct device before Console can verify its GUID.

**Parent issue:** `device-management-toolkit/console#1382` (follow-up to `console#843`)

**Pull requests (all merged):**

| Repo | PR | What it does |
|---|---|---|
| `console` | #1383 | Database columns for the new fields (SQLite, Postgres, MongoDB) |
| `console` | #1384 | `id`, `createdDate` and `lastUpdated` in the device API, set by the server |
| `console` | #1498 | Gives devices from before the upgrade an `id` at startup |
| `console` | #1385 | `connectionType` rules; `productType` accepted |
| `console` | #1386 | Optional soft delete, and restore when the same GUID is added again |
| `console` | #1387 | Read the AMT UUID when a device is added without a GUID |
| `console` | #1445 | Add a device that cannot be reached, under a placeholder GUID |
| `console` | #1446 | Check such a device again and move it to its real GUID |
| `rpc-go` | #1401 | Sends `connectionType` when it registers and syncs a device |
| `sample-web-ui` | #3689 | Add direct devices, limited edit for CIRA devices, show the new fields |
| `sample-web-ui` | #3737 | "Add anyway" in the Add Device dialog, and the "Unverified" badge |
| `sample-web-ui` | #3755 | Edit the friendly name of a CIRA device |

`console#1029` is the earlier single PR and was replaced by this set.

---

## Problem Statement

- Console did not record when a device was added or last edited.
- Console did not record whether a device connects through CIRA or directly.
- The UI Add Device dialog sends a hostname and AMT credentials, but no GUID. Console made up a random GUID for that record. `rpc-go` always registers a device under its real AMT UUID. The two GUIDs never matched, so the same machine got two records.

---

## Device Identity Model

| Field | What it identifies | How it is assigned and used |
|---|---|---|
| `id` | The Console record | Console generates it for new records. It stays the same when that record's placeholder GUID is replaced. It is not used for device lookup or duplicate detection. |
| `guid` | The AMT device, or a temporary identifier while unverified | Console uses the caller-supplied GUID without verifying it against the device, reads the AMT UUID when no GUID is supplied, or creates a placeholder when unresolved registration is requested. Console stores and compares GUIDs in lowercase and uses them for device API lookups and duplicate detection. |

A separate record ID lets Console keep the same record identity even when it replaces a placeholder GUID. If resolution restores a different, soft-deleted record, the restored record keeps **its own** ID and the placeholder is removed.

---

## High-Level Flow: Adding a Device

```mermaid
flowchart TD
    A["POST /api/v1/devices"] --> B{"GUID supplied?"}
    B -- Yes --> E{"Record with this GUID?"}
    B -- No --> C["Read AMT UUID (up to 15 seconds)"]
    C -- Succeeds --> E
    C -- Fails --> F{"allowUnresolved=true?"}
    F -- No --> G["400 with the reason — nothing saved"]
    F -- Yes --> L{"CIRA device?"}
    L -- Yes --> M["400 — add the device with its GUID"]
    L -- No --> H["201 — save placeholder as Unverified"]
    E -- None --> I["201 — create record"]
    E -- Active --> J["409 — names the existing record"]
    E -- Soft-deleted --> K["201 — restore existing record"]
```

After a registration conflict, `rpc-go` updates the existing record. A placeholder follows the separate [GUID resolution flow](#adding-an-unreachable-device).

Console reads the AMT UUID with one call to the device (`AMT_SetupAndConfigurationService.GetUuid`). It always connects directly to the hostname for this, using the AMT username and password from the request. The lookup stops after 15 seconds.

---

## What the API Returns

All new fields are optional. Clients that do not know them keep working.

```json
{
  "guid": "4c4c4544-004b-4210-8033-b6c04f504633",
  "hostname": "device1.example.com",
  "tags": ["lab"],
  "id": "0f8fad5b-d9cb-469f-a165-70867728950e",
  "createdDate": "2026-05-26T12:00:00.000000000Z",
  "lastUpdated": "2026-06-19T09:30:00.000000000Z",
  "connectionType": "Direct",
  "productType": "vPro"
}
```

| Field | Set by | Rule |
|---|---|---|
| `id` | Server | Created when the device is added. Never changes. A value sent by a client is ignored. |
| `createdDate` | Server | Set when the device is added. Never changes. |
| `lastUpdated` | Server | Set when the device is added and on every accepted update. See [Timestamps](#timestamps). |
| `connectionType` | Server or client | `CIRA` or `Direct`. See the rules below. |
| `productType` | Client | Optional. Stored as sent. |

`id`, `createdDate` and `lastUpdated` are marked read-only in the OpenAPI schema.

### `connectionType` rules

1. If the request sends `CIRA` or `Direct` (any letter case), that value is stored. Any other value returns 400. A value that was sent is kept even when it does not match the MPS username.
2. When a device is added and the request does not send a value (or sends it empty):
   - the device has an MPS username: `CIRA`;
   - the device is a discovered device with no MPS username: left empty, because Console does not know yet;
   - otherwise: `Direct`.
3. An edit that does not send a value (or sends it empty) keeps the stored value, with one exception: when the same edit changes the MPS username, Console works the value out again by rule 2. A device that has no value also gets one by rule 2.
4. `rpc-go` sends the value it reads from AMT:
   - `activate` sends it only when it creates the record: `CIRA` when the profile has both an MPS address and its certificate, otherwise `Direct`. `activate --local` sends none. When the record already exists, `activate` does not send it, so a stored value is not overwritten.
   - After activation, and on `amtinfo --sync`, it reads the remote access status from AMT and sends `CIRA` or `Direct` from what AMT really has. It sends nothing when it could not tell.
5. The UI shows the stored value. For a discovered device with no value, the Connection column is blank.

Console still routes requests by the MPS username, not by `connectionType`. See [Known Gaps](#known-gaps).

### When the device already exists

Adding a GUID that an active record already uses returns 409. The body names the existing record, so a client can act on it:

```json
{
  "error": "This device is already in Discovered.",
  "message": "This device is already in Discovered.",
  "guid": "4c4c4544-004b-4210-8033-b6c04f504633",
  "discovered": true
}
```

`discovered` is `true` when the existing record is in Discovered. The message is then "This device is already in Discovered." and the UI offers **Move to Managed**. Otherwise the message is "This device is already added."

### When Console cannot read the AMT UUID

By default, the request returns 400 and nothing is saved. If the request uses `allowUnresolved=true` and the device is not a CIRA device, Console saves an unverified placeholder instead. The table below lists the messages. Console chooses the message from the type of the error, not from its text. Full technical errors go to the Console log. The API does not yet provide a machine-readable reason code.

| What happened | Message |
|---|---|
| Hostname, username or password is missing | guid was omitted, so hostname, username, and password are required to read the AMT UUID from the device |
| The device refused the connection | `<host>` refused the connection. Check Use TLS, AMT activation, and whether the device uses CIRA. |
| The device closed the connection | `<host>` closed the connection. |
| AMT rejected the login | `<host>` rejected the AMT username or password. |
| The secure connection failed | The secure connection to `<host>` failed. Check Use TLS and Allow Self-Signed Certificates. |
| The host did not answer, or the lookup took longer than 15 seconds | `<host>` could not be reached. Check the hostname and the network. |
| Anything else | Console could not read the AMT UUID from `<host>`. |
| `allowUnresolved=true` for a CIRA device | The AMT UUID could not be read, and a CIRA device cannot be added without it. Add the device with its guid. |

---

## Timestamps

- `lastUpdated` records the most recent accepted update to the device record, even when a request resubmits the same values. It is not strictly a configuration-change timestamp and does not track device activity, connection status, or last-seen time. An edit with no editable field does not advance it.
- The UI shows both values on the device General tab as "Added" and "Last Updated", in the browser's local date and time. The API returns RFC 3339 UTC with nine fraction digits, always the same width, so the stored values sort correctly as text. The soft-delete date uses the same format.
- Sorting and filtering on these fields is not supported.
- They play no part in duplicate handling. That uses `guid` only.

| Event | `createdDate` | `lastUpdated` |
|---|---|---|
| Device added | set | set to the same value |
| Edit, including tags only or with the same values as before | unchanged | updated |
| Edit that names no editable field | unchanged | unchanged |
| `rpc-go` sync, even when nothing changed | unchanged | updated |
| Soft delete | unchanged | unchanged |
| Restore by adding the same GUID again | unchanged | updated |
| Placeholder GUID replaced by the real one | unchanged | updated |
| Connection status or last-seen change | unchanged | unchanged |

For records created before the upgrade, see [Existing records after upgrade](#existing-records-after-upgrade).

---

## Soft Delete

Soft delete is **off by default**. Turn it on with `app.soft_delete_devices: true` in `config.yml`, or `APP_SOFT_DELETE_DEVICES=true`.

| | Off (default) | On |
|---|---|---|
| `DELETE /api/v1/devices/:guid` | Removes the record, as before | Keeps the record, marks it as deleted and clears its stored passwords |
| Deleted device in lists, counts and lookups | Gone | Hidden |
| Calls to a deleted device (`GET`, `PATCH`, `/api/v1/amt/*`, CIRA login) | 404 | 404 |
| Adding the same GUID again | New record with a new `id` | The old record is restored. It keeps its `id` and `createdDate`; the other details, including the passwords, come from the new request |

With soft delete on, a restore returns 201, the same as a new add. The response does not say that a restore happened. Anyone who can add devices can restore one.

Console drops its cached connection to the device after a delete and after a restore, so a re-added device is contacted with the new hostname and credentials at once.

A device that still runs `rpc-go` sync is added again on its next sync, in both modes. With soft delete off it comes back as a new record. With soft delete on it comes back as the same record, with its `id` and `createdDate`.

With soft delete on, a deleted record still holds its GUID. See [Known Gaps](#known-gaps).

---

## Adding an Unreachable Device

A direct device can be added before Console can read its AMT UUID.

**In the UI.** The Add Device dialog has one button. While Console tries to reach the device, the dialog shows "Testing connection to the device…" and the button is disabled, so the request cannot be sent twice. If the lookup fails, the dialog stays open, shows Console's reason and the line "Fix the details and retry, or select Add anyway to verify later.", and the button changes to **Add anyway**. If the device is already in Discovered, the button changes to **Move to Managed**.

**In the API.** Add anyway retries the add with `POST /api/v1/devices?allowUnresolved=true`. Console saves a placeholder GUID and sets `deviceInfo.guidUnresolved: true`. The UI shows the device as **Unverified**. Only Console sets or clears the marker. A CIRA device is not saved this way: it could never connect under a placeholder, so the request returns 400 and asks for the GUID.

When the user opens an unverified device, the UI calls `POST /api/v1/devices/resolve/{guid}` to retry the lookup.

| Result of the retry | What happens | Which record identity remains? |
|---|---|---|
| Console still cannot read the AMT UUID | Console returns 400 with the same short reason as on add. The device stays Unverified. The UI shows the reason and stays on the device list. | The placeholder keeps its existing `id` and `createdDate`. |
| No other record has the real GUID | Console replaces the placeholder GUID with the real AMT UUID and clears the unresolved marker. | The same record keeps its `id` and `createdDate`. |
| An active record has the real GUID | Console returns 409. Nothing is merged. Both records remain until the user takes action. The UI names both records and asks whether to delete the placeholder. | Both records keep their own IDs. |
| A soft-deleted record has the real GUID and soft delete is enabled | Console restores the deleted record with the new details and removes the placeholder. | The restored record keeps **its** `id` and `createdDate`. The placeholder's identity is not carried over. |

The lookup can take several seconds. Console reads the record again after the lookup and writes only the GUID, the device info and `lastUpdated`, so an edit made during the lookup is kept. If an edit lands between that read and the write, Console reads again and retries. After three tries it returns 409 and nothing changes.

---

## Backward Compatibility

| Area | Compatible | Notes |
|---|---|---|
| New fields | Yes | Optional. |
| Delete | Yes | Unchanged by default. Soft delete is opt-in and keeps the same status codes. |
| Older `rpc-go` | Yes | A build that does not send `connectionType` still registers and syncs. |
| Error format | Yes | Errors keep the `{"error": "...", "message": "..."}` shape. The 409 for an existing device adds `guid` and `discovered`. |
| `POST /api/v1/devices` without a `guid` | **Changed** | It used to save a random GUID even when the device was offline. Console now uses the AMT UUID if the lookup succeeds and returns 400 if it fails by default. Use `allowUnresolved=true` to opt in to placeholder registration for a direct device. |

### Existing records after upgrade

| Field | New record | Record created before the upgrade | Later |
|---|---|---|---|
| `id` | Generated by Console | Empty | Filled at the next Console start |
| `createdDate` | Set by Console | Not recorded | Stays empty, because the real date is not known |
| `lastUpdated` | Set to the creation time | Not recorded | Set to the time of the next accepted update |
| `connectionType` | Supplied or inferred when possible | Not populated | Inferred when possible, or stored if supplied, on the next accepted update |

At startup Console gives every device that has no `id` one. This covers soft-deleted devices too. It only touches devices whose `id` is still empty, so it is safe on every start and when several instances start together. It works in batches of 500 and stops after one minute. A failure does not stop startup: Console logs an error with the number of devices still without an `id` and tries again on the next start.

An empty field is left out of the API response. An unrecorded timestamp is not a historical creation or update time.

---

## Known Gaps

| Gap | Detail |
|---|---|
| A soft-deleted device blocks its GUID | The GUID is unique across all records, deleted ones included. With soft delete on, a deleted device blocks that GUID for every other tenant, and there is no way to remove the record for good. Planned as a follow-up, and needed before soft delete can be on by default. |
| Routing does not follow `connectionType` | Console routes by the MPS username. A record can hold `Direct` together with an MPS username. Planned follow-up: log a warning when the two disagree, then route by `connectionType`. |
| A CIRA device cannot be added without its GUID | Console returns 400 and asks for the GUID. |
| No `createdDate` for older devices | Devices from before the upgrade get an `id`, but their `createdDate` stays empty. |
| Client-supplied GUIDs are not verified | Console uses a supplied GUID without checking it against the device's AMT UUID. |
| Existing duplicates are not merged | An active GUID conflict leaves both records in place. |
| No machine-readable error code | Lookup errors have human-readable messages. The stable reason code is deferred. Add anyway is offered after any failed lookup, not only after a network failure. |
| Broader AMT validation | The merged build was run against one AMT 15 device and one AMT 11 device. Results for other generations are not documented. |

---

## Response to Review Feedback

Thanks to Sudhir Pola for the November 19 review. Here’s what changed and what’s still open.

- **Lookup errors.** We kept HTTP 400 to match Console’s API. We ruled out 401 because the UI could treat it as an expired session. A machine-readable `code` is a follow-up that will keep the existing `error` and `message` fields.
- **Registration.** [Backward Compatibility](#backward-compatibility) explains what changed when a POST omits the GUID. **Add anyway** is available after a failed lookup for a direct device.
- **GUIDs and duplicates.** Console compares GUIDs in lowercase. Byte order matched on one AMT 15 device. All three databases enforce GUID uniqueness, and `rpc-go` updates the existing record after a 409. Console does not verify client-supplied GUIDs.
- **Restore.** Soft delete is off by default. When enabled, re-adding the same GUID returns 201 and keeps the original `id` and `createdDate`. See [Soft Delete](#soft-delete) for details.
- **Timestamps.** `lastUpdated` tracks accepted record updates, even if values don’t change. It does not track device activity or affect duplicate detection. See [Timestamps](#timestamps) for the event-by-event rules and UI display. Sorting, filtering, and indexing are not supported.
- **Existing rows.** Devices from before the upgrade now get an `id` at startup. Their creation date is not known, so `createdDate` stays empty.
- **Still open.** MPS parity has not been evaluated.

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
