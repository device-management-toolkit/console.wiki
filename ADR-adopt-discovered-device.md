# ADR: Adopt ("Manage") an already-activated Discovered device

- **Status:** Proposed
- **Tracking:** item 4 & 5 of https://github.com/device-management-toolkit/console/issues/1299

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
- Only devices that support ISM or vPro can be managed. For the others, the Manage action
  is disabled and the UI explains why. A device that merely looks not activated can still
  be managed, with a hint that the credentials may be rejected.

### Fleet example (from the issue discussion)

| Group | Count | State | Expected after discovery | Manage action |
|---|---|---|---|---|
| vPro, activated (ACM/CCM) | 2 | Activated, possibly via MEBx or another tool | **Discovered** | Enabled |
| vPro, pre-provisioning | 3 | Not activated | Discovered | Enabled, with a soft hint |
| non-vPro | 5 | No AMT/ISM/vPro support | Discovered | Disabled, with reason |

## 3. What "adopt" means (definition for this ADR)

> **Adopt** = register an already-activated device with Console using its **existing
> Intel AMT admin credentials**. No activation and no profile are involved.

- It is **not** the activation flow, and it does not use a Console/RPS profile.
- Console stores the credentials, validates them by connecting to AMT, and flips the
  device from Discovered to Managed.
- It works regardless of how the device was activated (MEBx, another tool, or an older
  RPS).

This matches the existing enterprise "add device" path (`POST /api/v1/devices` with
`username`/`password`, see `addDevice()` in the service).

> **Naming:** this ADR says "adopt" for the concept. In the UI, the API and the code the
> action is called **Manage** (`POST /api/v1/devices/{guid}/manage`, `ManageDeviceDialogComponent`).
> The endpoint was renamed from `/adopt` during review.

## 4. Wireframes

### 4.1 Devices page, Discovered tab (row action)

<img width="1192" height="580" alt="image" src="https://github.com/user-attachments/assets/32f90bba-1d4f-4d2d-b6c4-3fc96cde197f" />


### 4.2 Discovered device details (side pane), eligible device

<img width="863" height="558" alt="image" src="https://github.com/user-attachments/assets/7f15f827-f4ab-4871-86db-c1aac9092571" />

### 4.3 Discovered device details (side pane), not eligible

<img width="861" height="556" alt="image" src="https://github.com/user-attachments/assets/f9a42a30-aee5-4662-9621-0b4ff7f90cb8" />

### 4.4 Manage dialog

<img width="864" height="561" alt="image" src="https://github.com/user-attachments/assets/978381ca-18f3-44a4-99ad-43aaa540efcc" />

### 4.5 After success

<img width="867" height="328" alt="image" src="https://github.com/user-attachments/assets/e3c9dba6-f677-48a9-8470-c60e177ec188" />

## 5. Decision

1. Add a **Manage** button to the read-only discovered device side pane (PR #3670) and to
   the Discovered tab row actions.
2. Show Manage only in the console build, and only on devices in the Discovered state.
3. **Eligibility is computed by Console on read** and returned as `management`
   (`{ eligible, reason }`) on every device. It is never stored, and the UI only displays
   it. Discovery data can be stale, so only a device that definitely cannot be managed is
   blocked:
   - **Not eligible:** the firmware SKU has neither the ISM nor the vPro bit. The Manage
     button is **disabled, not hidden**, with the reason shown below it, so users can tell
     why a device they can see is not actionable.
   - **Eligible with a hint:** the device looks not activated, or discovery reported no
     capability. Manage stays **enabled** and a soft hint is shown. The credential check
     on submit is the authoritative test.
   - **Eligible:** everything else.
   - The backend re-checks on submit and returns 409 if the device is already managed or
     unsupported.
4. Clicking Manage opens a dialog asking for the **AMT username and password**
   (username defaults to `admin`). Whether to also expose TLS, self-signed and cert-hash
   options is open (Q5).
5. On submit the UI calls `POST /api/v1/devices/{guid}/manage`. The backend validates the
   credentials by connecting to the device.
   - **Success:** snackbar, then navigate to `/devices?tab=managed`. The device appears
     in Managed and the counts update.
   - **Failure:** the dialog stays open with a specific inline error (see the API
     contract below) and the user can retry. Nothing moves tabs.
6. The existing `?tab=managed|discovered` query param (already implemented) is reused to
   land the user on the correct tab.

### Eligibility reasons and hints

| `management.reason` | `eligible` | Manage button | Message (en) |
|---|---|---|---|
| `unsupported` (no ISM or vPro SKU bit) | `false` | Disabled | "This device cannot be managed because it does not support Intel vPro or Intel Standard Manageability." |
| `notActivated` (pre-provisioning or no control mode) | `true` | Enabled, soft hint | "This device appears not to be activated, so the credentials may be rejected. Console verifies them when you submit." |
| `unknown` (no SKU or mode reported) | `true` | Enabled, soft hint | "This device's capabilities were not reported. Console verifies the credentials when you submit." |
| none | `true` | Enabled | none |

An unsupported SKU wins over the control mode. Telling a device that can never be managed
to "activate it first" would send the user down a dead end.

The two hints replace the earlier hard blocks ("not activated yet" and "capability could
not be determined"). Those blocked devices whose discovery data was merely stale, and
Manage already verifies the credentials against the device.

All strings go through ngx-translate in `en.json` plus the other 11 locale files.

### API contract: `POST /api/v1/devices/{guid}/manage`

Request body: `{ "username": "...", "password": "..." }`. Both are required, and an empty
value returns 400. A successful call returns 200 with the managed device.

| Condition | Status | UI message (en) |
|---|---|---|
| Credentials rejected by AMT | **403** | "The device rejected the username or password." |
| Device unreachable (refused, timeout, no route) | 504 | "Console could not reach the device, or the connection timed out." |
| TLS handshake failed (e.g. untrusted certificate) | 502 | "The secure (TLS) connection to the device failed, for example because its certificate is not trusted." |
| Endpoint is not an Intel AMT service | 422 | "The device did not respond as an Intel AMT device." |
| Already managed, or unsupported | 409 | generic error |
| Anything else | 5xx | generic error |

Rejected credentials return **403, not 401**, because the web UI treats any 401 as an
expired session and logs the user out.

Console classifies the connection error in `internal/usecase/devices/manage_errors.go`.

## 6. Behaviour flow

```
Run discovery
     |
     v
All devices -> DISCOVERED tab      (regardless of activation state; item 5)
     |
     v
Open details -> [Manage]
     |
     +-- unsupported ----> disabled button + reason
     |
     +-- eligible -------> dialog: username / password
         (soft hint if          |
          notActivated or       v
          unknown)      POST /manage (backend connects to AMT with creds)
                                |
                +---------------+----------------+
                | success                        | failure (403, 504, 502, 422, ...)
                v                                v
        device -> MANAGED                inline error, dialog stays open
        navigate ?tab=managed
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
| 6 | Same `activate` command | Already Discovered (from case 1) | Same POST | **Managed**: the existing record is updated and the flag cleared, so there is no duplicate and no 409 |
| 7 | Same `activate` command | Already present with the **same GUID**, Managed (for example added through a `curl` call that supplied the real GUID) | POST returns 409, then PATCH with the AMT password and no `discovered` | Stays **Managed**, credentials updated |
| 8 | Same `activate` command | Added by the user from the UI **without a GUID** (Console generated a random GUID) | POST with the real AMT GUID, `discovered=false` and the AMT password (the GUID does not match, so no 409) | The UI record stays **Managed**, and rpc-go creates a second **Managed** record for the same device (duplicate) |
| 9 | Same `activate` command, post-activation sync step | Any | PATCH for TLS settings and device info, no AMT password | **No change** |
| 10 | `activate` without `--url` (local only) | Any | Nothing is sent to Console | **No change**, and no record is created |

Notes:

- Case 1 for a device that is not supported lands in Discovered with the Manage action disabled
  (`unsupported`). A device that is not activated also lands in Discovered, but Manage stays
  enabled with a soft hint (`notActivated`). Running case 6 later moves it to Managed.
- `activate --url` registers the device in Console **before** activating it. If activation then
  fails, the device is already Managed with the profile's AMT password, which may not have been set
  on the device. Open: should rpc-go or Console clean this up?
- `--url` with missing or wrong Console credentials fails before anything is sent to Console.
- The UI Add Device request provides neither a GUID nor a `deviceInfo` object. Console generates
  the GUID, and `discovered` stays unset, so the device shows as Managed (the Managed filter is
  `discovered IS NOT TRUE`). Only a `curl` (REST) call can supply the real GUID or `deviceInfo`:
  - `curl` with the real GUID: the GUID matches a later rpc-go record (cases 3 and 7).
  - `curl` with `deviceInfo` and a password, no `deviceInfo.discovered`: `Insert` sets
    `discovered=false`, so Managed.
  - `curl` with `deviceInfo` and no password: `discovered` is derived from
    `deviceInfo.currentMode` ("Not Activated" gives Discovered, admin or client control mode gives
    Managed), unless `deviceInfo.discovered` is set explicitly, which is honoured as given.
- Duplicates (cases 4 and 8): Console generates a random GUID when the UI Add Device request has
  none, while rpc-go always sends the real AMT GUID. The schema only enforces `UNIQUE (guid)`, so
  nothing links the two records for the same IP or device, and the `adoptExisting` check in
  `Insert` matches on GUID only. This also applies to Q-A, row 2 ("device added from the UI that
  discovery later finds"): in practice the GUIDs differ, so GUID matching alone does not prevent
  the duplicate.
