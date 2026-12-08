# ADR: Adopt an already-activated Discovered device

- **Status:** Accepted, implemented in console v1.50.0 and sample-web-ui v4.5.0 / v4.5.1 (see [Revision log](#revision-log))
- **Tracking:** item 4 & 5 of https://github.com/device-management-toolkit/console/issues/1299, story https://github.com/device-management-toolkit/console/issues/1378
- **PRs:**
  - https://github.com/device-management-toolkit/console/pull/1405 (Console: filters, flag clear on PATCH, `management` field, migrations). Merged 20-Nov-2026, released in v1.50.0
  - https://github.com/device-management-toolkit/sample-web-ui/pull/3702 (UI: Adopt action through the edit device dialog). Merged 19-Nov-2026, released in v4.5.0
  - https://github.com/device-management-toolkit/sample-web-ui/pull/3712 (UI follow-up: hide Edit on Discovered rows, rename translation keys). Merged 20-Nov-2026, released in v4.5.1

---

## 1. Current Behaviour

Console discovery (rpc-go v3) finds AMT-capable devices on the network. The Devices page
already has two console-only tabs, **Managed** and **Discovered**
([devices.component.ts](src/app/devices/devices.component.ts)). The tabs are backed by
`GET /api/v1/devices?activated=true` and `?discovered=true`
([devices.service.ts](src/app/devices/devices.service.ts)), and the counts come from
`DeviceStats.activatedCount` / `discoveredCount`.

- When discovery finds a device that is **already activated**, Console places it in the
  **Managed** tab automatically. Activation does not mean the user chose to manage the
  device through Console. This is Console-side behaviour (item 5), not UI, but the UI
  work in this ADR depends on it.
- Users can see discovered device details (item 3), but there is **no action** to move a
  device from Discovered to Managed.

## 2. Expected Behaviour

- Every device found by discovery appears in the **Discovered** tab, **regardless of
  activation state**.
- A device moves to **Managed** only when the user explicitly chooses to manage (adopt)
  it.
- Only devices that support ISM or vPro **and are activated** can be adopted. For the
  others, the Adopt action is disabled and the UI explains why.

### Fleet example (from the issue discussion)

| Group | Count | State | Expected after discovery | Adopt action |
|---|---|---|---|---|
| vPro, activated (ACM/CCM) | 2 | Activated, possibly via MEBx or another tool | **Discovered** | Enabled |
| vPro, pre-provisioning | 3 | Not activated | Discovered | Disabled, with reason (activate first) |
| non-vPro | 5 | No AMT/ISM/vPro support | Discovered | Disabled, with reason |

## 3. What "adopt" means (definition for this ADR)

> **Adopt** = register an already-activated device with Console by saving its **existing
> Intel AMT admin credentials**. No activation and no profile are involved.

- It is **not** the activation flow, and it does not use a Console/RPS profile.
- Console stores the credentials and flips the device from Discovered to Managed. It does
  **not** connect to the device to check them first (see Decision 5).
- It works regardless of how the device was activated (MEBx, another tool, or an older
  RPS).

It reuses the existing edit device path: the edit device dialog and
`PATCH /api/v1/devices` with `username`/`password` (`editDevice()` in the service).

> **Naming:** the action is called **Adopt** in the UI (button, tooltip and success
> message) and in the translation keys (`devices.adopt.*`, renamed from `devices.manage.*`
> in sample-web-ui#3712). The API field is `management`. The **Managed** tab and the "Discovered, not managed" pill keep their
> names, because they describe the state a device is in, not the action. The wireframes
> below were drawn before the rename and still say "Manage".

## 4. Wireframes

> **Heads-up:** these wireframes were drawn for the earlier requirement, where Console
> validated the AMT credentials against the device before moving it to Managed. Credential
> validation has since been removed, and Adopt now uses the existing edit device dialog, so
> the screens may change. Treat them as indicative of the layout, not the final UI.

### 4.1 Devices page, Discovered tab (row action)

<img width="1192" height="580" alt="image" src="https://github.com/user-attachments/assets/32f90bba-1d4f-4d2d-b6c4-3fc96cde197f" />


### 4.2 Discovered device details (side pane), eligible device

<img width="863" height="558" alt="image" src="https://github.com/user-attachments/assets/7f15f827-f4ab-4871-86db-c1aac9092571" />

### 4.3 Discovered device details (side pane), not eligible

<img width="861" height="556" alt="image" src="https://github.com/user-attachments/assets/f9a42a30-aee5-4662-9621-0b4ff7f90cb8" />

### 4.4 Adopt dialog (superseded)

> **Superseded.** This dedicated dialog was dropped after review. Adopt now opens the
> existing edit device dialog, pre-filled with the device's hostname, where the user
> enters the AMT username and password (see Decision 4).

<img width="864" height="561" alt="image" src="https://github.com/user-attachments/assets/978381ca-18f3-44a4-99ad-43aaa540efcc" />

### 4.5 After success

<img width="867" height="328" alt="image" src="https://github.com/user-attachments/assets/e3c9dba6-f677-48a9-8470-c60e177ec188" />

## 5. Decision

1. Add an **Adopt** button to the read-only discovered device side pane, next to the
   "Discovered, not managed" status pill, and to the Discovered tab row actions.
2. Show Adopt only in the console build, and only on devices in the Discovered state.
   The Edit row action is hidden on the Discovered tab, so the eligibility check cannot be
   bypassed (sample-web-ui#3712).
3. **Eligibility is computed by Console on read** and returned as `management`
   (`{ eligible, reason }`) on discovered devices only. It is never stored, and the UI
   only displays it. A device is eligible only if its firmware SKU has the ISM or vPro
   bit **and** it is in admin or client control mode.
   - **Not eligible:** the Adopt button is **disabled, not hidden**. In the side pane the
     reason is shown under the button; in the table it is the button's tooltip. The
     disabled row button stays focusable, so keyboard and screen-reader users get the
     reason too.
   - The UI computes this with a shared `adoptEligibility(device)` function, used by both
     the side pane and the row action. A device without a `management` field (an older
     Console) is treated as not eligible.
   - The field is **advisory**. The UI enforces it; the PATCH does not.
4. Clicking Adopt opens the **existing edit device dialog**
   (`AddDeviceEnterpriseComponent`) for that device. The user enters the AMT username and
   password and saves, which sends `PATCH /api/v1/devices`.
   - **Success:** snackbar ("Device is now managed"), then the Managed tab is selected.
     Selecting the tab loads the lists, so the UI only sets the active tab and does not
     navigate. The device appears in Managed and the counts update.
   - **Cancel:** nothing is sent and the device stays in Discovered.
5. **Console moves the device when a password is saved.** A `PATCH /api/v1/devices` that
   saves a non-empty password for a Discovered device clears its `discovered` flag. This
   is the only place the flag is cleared, and it is never set back, so a later discovery
   sync cannot move an adopted device back to Discovered.
   - The password is **not** checked against the device. A wrong password still moves the
     device to Managed; the failure shows up when Console next connects to it, and the
     user fixes it with Edit.
   - A PATCH without a password, or with an empty one, never changes the tab.
   - `rpc-go activate --url` already falls back to this PATCH (with the AMT password) when
     the device exists, so profile activation of a discovered device moves it to Managed
     the same way (case 6 below).
6. **Existing data is migrated.** Before this change, a discovered device that was already
   ACM or CCM was shown as Managed. A one-time migration sets `discovered = false` in both
   the column and the `deviceinfo` blob for those rows, so they stay in Managed after the
   upgrade and the next update cannot flip them back. Rows that are not activated or have
   no control mode stay in Discovered.
   - SQLite and PostgreSQL: SQL migration
     `20261119000000_migrate_discovered_activated_to_managed`.
   - MongoDB: a matching one-time update run at startup, recorded in a `migrations`
     collection so it never runs twice.
7. **No dedicated endpoint and no credential check (changed after review).** An earlier
   revision added `POST /api/v1/devices/{guid}/manage`, which connected to the device with
   the credentials and saved them only if that worked, plus its own dialog and error
   mapping. Review concluded the existing edit device dialog and PATCH are enough, so the
   endpoint, the credential check and the dialog were removed. No new endpoint is added.

### Eligibility reasons

| `management.reason` | `eligible` | Adopt button | Message (en) |
|---|---|---|---|
| `unsupported`: no ISM or vPro SKU bit, or no SKU **and** no control mode reported | `false` | Disabled | "This device cannot be adopted because it does not support Intel vPro or Intel Standard Manageability." |
| `notActivated`: Not Activated or Pre-Provisioning, or a SKU but no control mode | `false` | Disabled | "This device cannot be adopted because it is not activated. Activate it with rpc-go, then sync." |
| `unknown`: a control mode but no SKU, or a mode Console does not recognise | `false` | Disabled | "This device cannot be adopted because its Intel AMT capabilities were not reported. Run discovery with access to the MEI driver, then sync." |
| none | `true` | Enabled | none |

An unsupported SKU wins over the control mode. Telling a device that can never be managed
to "activate it first" would send the user down a dead end.

An earlier revision kept `notActivated` and `unknown` devices **enabled with a soft hint**,
because the credential check on submit was the authoritative test. With the check removed,
an adopt for those devices would save credentials Console cannot use, so they are blocked.

All strings go through ngx-translate in `en.json` plus the other 11 locale files.

### API contract

No new endpoint. Two existing behaviours change:

| Call | Effect on the tabs |
|---|---|
| `GET /api/v1/devices?activated=true` / `?discovered=true`, `GET /api/v1/devices/stats` | Follow the `discovered` flag only. A discovered device stays Discovered whatever its activation state. Devices with no flag stay Managed. |
| `PATCH /api/v1/devices` with a non-empty `password` | A Discovered device moves to Managed. |
| `PATCH /api/v1/devices` without `password`, or with `""` | No change. |
| `POST /api/v1/devices` | Unchanged. |

New read-only field on discovered devices: `management: { eligible, reason }`.

## 6. Behaviour flow

```
Run discovery
     |
     v
All devices -> DISCOVERED tab      (regardless of activation state; item 5)
     |
     v
Row action or details -> [Adopt]
     |
     +-- not eligible -----> disabled Adopt button + reason
     |   (unsupported, notActivated, unknown)
     |
     +-- eligible ---------> edit device dialog: username / password
                                    |
                     +--------------+--------------+
                     | save                        | cancel
                     v                             v
          PATCH /api/v1/devices            nothing sent,
          (password saved, flag cleared,   stays DISCOVERED
           no connection to AMT)
                     |
                     v
          device -> MANAGED
          Managed tab selected
```

## 7. Open questions

### Q-A. Where should a device added from the UI be listed?

**Resolved (confirmed by Ganesh):** a device added from the UI is listed under **Managed**.
This is also what the code does today. The rows below that are about duplicates and moves
are still open.

**Current flow:** a device added from the UI (Add Device wizard, `POST /api/v1/devices`
with `username`/`password`, or activated through a profile) is stored as a regular device
and therefore falls under **Managed**. It never appears in Discovered.

**Proposed flow:** Managed now means "the user explicitly chose to manage this device",
and Discovered means "found on the network, not yet adopted". This raises three cases:

| Case | Question | Status |
|---|---|---|
| Device added from the UI that was **never discovered** | Managed or Discovered? | **Resolved: Managed** |
| Device added from the UI that **discovery later finds** (same GUID) | Duplicate in Discovered? | Open |
| Device in **Discovered** that the user then adds through Add Device (same GUID) | Move or duplicate? | Open |

## Review Feedback

### Feedback from Sudhir ( 03-Nov-2026)

1. Today, RPC-GO 3.x with profile-based activation can add a device to Console using the command below. Console then holds the device credentials, so OOBM operations (inventory, KVM, SOL and others) work immediately. Because the user explicitly added the device through RPC-GO, it should go directly to the Managed tab and never appear in Discovered.

```bash
$RPC_BINARY activate --url "https://$CONSOLE_IP:8181/api/v1/admin/profiles/export/$PROFILE_NAME?domainName=$DOMAIN_NAME"  --auth-username $CONSOLE_USER  --auth-password $CONSOLE_PASS -n --skip-amt-cert-check
```

Please see the table below for the expected behavior of rpc-go commands in relation to the Discovered and Managed tabs in Console.

| # | rpc-go command | GUID in Console before | What rpc-go sends | Tab after |
|---|---|---|---|---|
| 1 | `amtinfo --sync --url .../api/v1/devices` | Not present | POST with `discovered=true`, no password | **Discovered**, whatever the activation state |
| 2 | `amtinfo --sync` | Already Discovered | PATCH, no `discovered`, no password | Stays **Discovered**, info refreshed |
| 3 | `amtinfo --sync` | Added by the user through a `curl` call to `POST /api/v1/devices` (username and password) **with the real GUID**, so already Managed | Same PATCH as case 2 | Stays **Managed**: the sync cannot move it back, because the PATCH does not send `discovered` and the flag is write-once |
| 4 | `amtinfo --sync` | Added by the user from the UI **without a GUID** (IP, username and password only), so Console generated a random GUID | POST with the real AMT GUID, `discovered=true`, no password (the GUID does not match, so this is a new record) | The UI record stays **Managed**, and a second record for the same device appears in **Discovered** (duplicate) |
| 5 | `activate --url .../profiles/export/...` with `--auth-username/--auth-password` (Console login) | Not present | POST with `discovered=false` and the AMT admin password from the profile | **Managed** |
| 6 | Same `activate` command | Already Discovered (from case 1) | POST returns 409, then PATCH with the AMT password and no `discovered` | **Managed**: the PATCH carries a password, so Console clears the write-once discovered flag. No duplicate. |
| 7 | Same `activate` command | Already present with the **same GUID**, Managed (for example added through a `curl` call that supplied the real GUID) | POST returns 409, then PATCH with the AMT password and no `discovered` | Stays **Managed**, credentials updated |
| 8 | Same `activate` command | Added by the user from the UI **without a GUID** (Console generated a random GUID) | POST with the real AMT GUID, `discovered=false` and the AMT password (the GUID does not match, so no 409) | The UI record stays **Managed**, and rpc-go creates a second **Managed** record for the same device (duplicate) |
| 9 | Same `activate` command, post-activation sync step | Any | PATCH for TLS settings and device info, no AMT password | **No change** |
| 10 | `activate` without `--url` (local only) | Any | Nothing is sent to Console | **No change**, and no record is created |

Notes:

- Case 1 for a device that is not supported, or not activated, lands in Discovered with the
  Adopt action disabled (`unsupported` or `notActivated`). Running case 6 later activates
  it and moves it to Managed.
- `activate --url` registers the device in Console **before** activating it. If activation then
  fails, the device is already Managed with the profile's AMT password, which may not have been set
  on the device. Open: should rpc-go or Console clean this up?
- `--url` with missing or wrong Console credentials fails before anything is sent to Console.
- The UI Add Device request provides neither a GUID nor a `deviceInfo` object. Console generates
  the GUID, and `discovered` stays unset, so the device shows as Managed (the Managed filter is
  `discovered IS NOT TRUE`). Only a `curl` (REST) call can supply the real GUID or `deviceInfo`:
  - `curl` with the real GUID: the GUID matches a later rpc-go record (cases 3 and 7).
  - `curl` with `deviceInfo` (with or without a password): `discovered` is derived from
    `deviceInfo.currentMode` ("Not Activated" gives Discovered, admin or client control mode gives
    Managed), unless `deviceInfo.discovered` is set explicitly, which is honoured as given.
    `POST` does not look at the password; an earlier revision that made a password force Managed
    was dropped after review.
- Duplicates (cases 4 and 8): Console generates a random GUID when the UI Add Device request has
  none, while rpc-go always sends the real AMT GUID. The schema only enforces `UNIQUE (guid)`, so
  nothing links the two records for the same IP or device, and `Insert` on an existing GUID
  returns 409 (there is no upsert). This also applies to Q-A, row 2 ("device added from the UI that
  discovery later finds"): in practice the GUIDs differ, so GUID matching alone does not prevent
  the duplicate.

### Feedback from PR review (19-Nov-2026)

- Drop `POST /api/v1/devices/{guid}/manage`. Adopt in the UI can open the existing edit
  device dialog and `PATCH /api/v1/devices` with the username and password.
- Keep the filter change (discovered stays Discovered), clearing the flag when a password is
  saved, and the `management` field. Drop the credential check and the POST upsert.
- Applied in this revision (Decisions 4, 5 and 7).

---

## Revision log

| Rev | Date | Change | Trigger |
|---|---|---|---|
| 1 | 03-Nov-2026 | Initial ADR. **Manage** button on the discovered device side pane and Discovered row actions. Eligible = activated **and** ISM/vPro, evaluated in the UI and re-checked by the backend. A dedicated dialog asks for the AMT username and password; the backend **validates the credentials by connecting to the device** before moving it to Managed. On failure the dialog stays open. Wireframes 4.1 to 4.5 added. | Items 4 and 5 of console#1299 |
| 2 | 04-Nov-2026 | Review feedback: a device added through `rpc-go activate --url` (profile activation) goes straight to **Managed**, never Discovered. | ADR review |
| 3 | 13-Nov-2026 | PRs console#1405 and sample-web-ui#3702 shared for review. Added the rpc-go placement table (cases 1 to 10) and notes on duplicates and failed `activate --url`. | ADR review |
| 4 | 18-Nov-2026 | **UI and API changes from the first PR review round:** <br>- Endpoint renamed `/adopt` to `POST /api/v1/devices/{guid}/manage`, response field `adoption` to `management`, so UI, API and docs use one word. <br>- Eligibility moved to Console, computed on read as `management: { eligible, reason }`, never stored. <br>- UI change: only `unsupported` disables the button; `notActivated` and `unknown` keep it **enabled with a soft hint**, because the credential check on submit is authoritative. <br>- Dialog username defaults to `admin`, and shows a specific inline error per failure (403 rejected credentials, 504 unreachable, 502 TLS, 422 not AMT, 409 already managed). 403 instead of 401 so the UI does not log the user out. <br>- Q-A row 1 resolved: a device added from the UI is Managed (confirmed in review). <br>- Review Feedback section added. | PR review comments on console#1405 and sample-web-ui#3702 |
| 5 | 20-Nov-2026 | **Credential (password) validation removed:** <br>- Dropped `POST /api/v1/devices/{guid}/manage`, the credential check, the dedicated Adopt dialog, its error mapping, and the POST upsert onto a discovered GUID. <br>- Adopt now opens the **existing edit device dialog** and sends `PATCH /api/v1/devices`; saving a non-empty password clears the `discovered` flag (write-once). A wrong password still moves the device; the user fixes it with Edit. <br>- With no check on submit, `notActivated` and `unknown` are **disabled again** (rev 4 soft hints reverted). <br>- UI text renamed **Manage to Adopt** (button, tooltip, success message). <br>- On success the UI selects the Managed tab instead of navigating to `?tab=managed`. <br>- One-time migration keeps existing ACM/CCM discovered rows in Managed: SQL `20261119000000_migrate_discovered_activated_to_managed`, plus a matching Mongo update (added after a PR review comment flagged the Mongo upgrade gap). <br>- Wireframes marked as indicative, 4.4 marked superseded. | PR review comments on console#1405 and sample-web-ui#3702 (19-Nov-2026): the existing edit device dialog and PATCH are enough, so the new endpoint is not needed. Test failures reported in PR review on build `dev-0dd8475b`: Not Activated device returned 504, concurrent adopts returned 403 for correct credentials |
| 6 | 19/20-Nov-2026 | **Code merged:** sample-web-ui#3702 on 19-Nov-2026 (v4.5.0); console#1405 on 20-Nov-2026 (v1.50.0); follow-up sample-web-ui#3712 on 20-Nov-2026 (v4.5.1). | PRs approved |

Open follow-ups: credential check on adopt (deferred in PR review); failed `activate --url` leaving a Managed record with a wrong password (Failure 4 in the console#1405 review).
