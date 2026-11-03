# ADR: Adopt ("Manage") an already-activated Discovered device

- **Status:** Proposed
- **Branch:** `feat/dashboard-device-counts`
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
- Only eligible devices (already activated, and supporting ISM or vPro) can be managed.
  For the others, the Manage action is disabled and the UI explains why.

### Fleet example (from the issue discussion)

| Group | Count | State | Expected after discovery | Manage action |
|---|---|---|---|---|
| vPro, activated (ACM/CCM) | 2 | Activated, possibly via MEBx or another tool | **Discovered** | Enabled |
| vPro, pre-provisioning | 3 | Not activated | Discovered | Disabled, with reason |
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

## 4. Wireframes

### 4.1 Devices page, Discovered tab (row action)

![Devices page, Discovered tab with Manage row action](https://github.com/device-management-toolkit/console/wiki/ADR-adopt-discovered-device-assets/4.1-discovered-tab.png)

### 4.2 Discovered device details (side pane), eligible device

![Discovered device details, eligible device](https://github.com/device-management-toolkit/console/wiki/ADR-adopt-discovered-device-assets/4.2-details-eligible.png)

### 4.3 Discovered device details (side pane), not eligible

![Discovered device details, not eligible](https://github.com/device-management-toolkit/console/wiki/ADR-adopt-discovered-device-assets/4.3-details-not-eligible.png)

### 4.4 Manage dialog

![Manage dialog](https://github.com/device-management-toolkit/console/wiki/ADR-adopt-discovered-device-assets/4.4-manage-dialog.png)

### 4.5 After success

![After success](https://github.com/device-management-toolkit/console/wiki/ADR-adopt-discovered-device-assets/4.5-after-success.png)

## 5. Decision

1. Add a **Manage** button to the read-only discovered device side pane (PR #3670) and to
   the Discovered tab row actions.
2. Show Manage only in the console build, and only on devices in the Discovered state.
3. **Eligibility** is evaluated client-side for display and re-validated by the backend
   on submit:
   - Eligible: `activated` **and** (`ISM` **or** `vPro`/Corporate SKU).
   - Otherwise the button is **disabled, not hidden**, with a tooltip and an inline
     reason (see the table below). Disabled plus an explanation was chosen over hiding so
     users can tell why a device they can see is not actionable.
4. Clicking Manage opens a dialog asking for the **AMT username and password**.
   Whether to also expose TLS, self-signed and cert-hash options is open (Q5).
5. On submit the UI calls the adopt endpoint. The backend validates the credentials by
   connecting to the device.
   - **Success:** snackbar, then navigate to `/devices?tab=managed`. The device appears
     in Managed and the counts update.
   - **Failure:** the dialog stays open with an inline error and the user can retry.
     Nothing moves tabs.
6. The existing `?tab=managed|discovered` query param (already implemented) is reused to
   land the user on the correct tab.

### Ineligibility reasons

| Condition | Message (en) |
|---|---|
| Not activated (pre-provisioning) | "This device is not activated yet. Activate it first, then it can be managed." |
| No AMT/ISM/vPro support | "This device does not support Intel vPro or Intel Standard Manageability, so it cannot be managed." |
| Capability unknown or not reported | "Device capabilities could not be determined. Re-run discovery." |

All strings go through ngx-translate in `en.json` plus the other 11 locale files.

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
     +-- not eligible --> disabled button + reason
     |
     +-- eligible -----> dialog: username / password
                              |
                              v
                      POST adopt (backend connects to AMT with creds)
                              |
                +-------------+--------------+
                | success                    | failure (401, unreachable, timeout)
                v                            v
        device -> MANAGED            inline error, dialog stays open
        navigate ?tab=managed
```

## 7. Open questions

### Q-A. Where should a device added from the UI be listed?

**Current flow:** a device added from the UI (Add Device wizard, `POST /api/v1/devices`
with `username`/`password`, or activated through a profile) is stored as a regular device
and therefore falls under **Managed**. It never appears in Discovered.

**Proposed flow:** Managed now means "the user explicitly chose to manage this device",
and Discovered means "found on the network, not yet adopted". This raises two cases:

| Case | Question |
|---|---|
| Device added from the UI that was **never discovered** | Managed or Discovered? |
| Device added from the UI that **discovery later finds** (same GUID) | Duplicate in Discovered? |
| Device in **Discovered** that the user then adds through Add Device (same GUID) | Move or duplicate? |
