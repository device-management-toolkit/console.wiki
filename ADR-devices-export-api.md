# Design: `/api/v1/devices/export` — Device Data Export API

**GitHub Issue:** [device-management-toolkit/console#1076](https://github.com/device-management-toolkit/console/issues/1076)  
**Parent:** [Console Discovery Dashboard & Device Data Export #1093](https://github.com/device-management-toolkit/console/issues/1093)  
**Status:** In Grooming

---

## Overview

Introduce a new Console API endpoint that exports all device data (including `deviceInfo`) in JSON (and optionally CSV) format. This enables fleet operators to extract a complete snapshot of managed and discovered devices for reporting, auditing, and tooling integration.

**Endpoint:** `GET /api/v1/devices/export`

---

## Proposed JSON Schema

The export wraps all device records. Each record exposes the full `Device` and `DeviceInfo` fields as defined in the current DTO.

> **Discussion point:** The current DB/API stores `deviceInfo` as a flat blob. The proposed export response groups fields into `amt`, `os`, and `bmc` sections for readability. See [Open Questions](#open-questions) for the trade-offs.

### Option A — Current flat structure (as stored in DB today)

```json
{
  "guid": "143e4567-e89b-12d3-a456-426614174000",
  "hostname": "lab-pc-01",
  "friendlyName": "Lab PC Alpha",
  "tags": ["campus-lab", "shared-device"],
  "tenantId": "",
  "dnsSuffix": "corp.example.com",
  "connectionStatus": true,
  "lastConnected": "2026-07-07T05:30:00Z",
  "lastSeen": "2026-07-07T06:00:00Z",
  "lastDisconnected": null,
  "deviceInfo": {
    "amtEnabledInBIOS": true,
    "currentMode": "Admin",
    "discovered": true,
    "fwVersion": "16.1.32",
    "fwBuild": "3400",
    "fwSku": "16392",
    "features": "AMT Pro Corporate",
    "lmsInstalled": true,
    "lmsVersion": "2410.5.0.0",
    "meInterfaceVersion": "16.1.25.2124",
    "tlsMode": "TLS 1.2",
    "ipAddress": "10.0.0.12",
    "osName": "linux",
    "osVersion": "6.8.0-51-generic",
    "osDistro": "Ubuntu 24.04 LTS",
    "osIpAddress": "10.49.76.163",
    "cpuModel": "Intel(R) Core(TM) Ultra 7 165H",
    "dhcpEnabled": true,
    "ethernetAdapterCount": 2,
    "monitorConnected": true,
    "ieee8021xEnabled": false,
    "certHashes": ["a1b2c3", "d4e5f6"],
    "upid": {
      "csmeId": "4A45A39C5ED9462082510000",
      "oemId": "",
      "oemPlatformIdType": "Not Set (0)"
    },
    "lastUpdated": "2026-05-21T00:00:00Z"
  }
}
```

> **Decision for Option 1:** All AMT, OS, and peripheral fields are mixed into a single flat blob. As more peripherals are added (e.g. BMC, future hardware interfaces), the flat list grows unmanageably. Consumers of the export have no easy way to understand which fields belong to which subsystem without reading documentation.

### Option B — Proposed nested structure (grouped for export readability)

```json
{
  "guid": "143e4567-e89b-12d3-a456-426614174000",
  "hostname": "lab-pc-01",
  "friendlyName": "Lab PC Alpha",
  "tags": ["campus-lab", "shared-device"],
  "dnsSuffix": "corp.example.com",
  "deviceInfo": {
    "currentMode": "Admin",
    "amt": {
      "amtEnabledInBIOS": true,
      "fwVersion": "16.1.32",
      "fwBuild": "3400",
      "fwSku": "16392",
      "features": "AMT Pro Corporate",
      "tlsMode": "TLS 1.2",
      "lmsInstalled": true,
      "lmsVersion": "2410.5.0.0",
      "meInterfaceVersion": "16.1.25.2124",
      "dhcpEnabled": true,
      "certHashes": ["a1b2c3", "d4e5f6"],
      "upid": {
        "csmeId": "4A45A39C5ED9462082510000",
        "oemId": "",
        "oemPlatformIdType": "Not Set (0)"
      },
      "network": {
        "wired": {
          "ipAddress": "10.0.0.12",
          "dhcp": true,
          "static": false
        },
        "wireless": {
          "ipAddress": "192.168.1.20"
        }
      }
    },
    "os": {
      "name": "linux",
      "version": "6.8.0-51-generic",
      "distro": "Ubuntu 24.04 LTS",
      "cpu": "Intel(R) Core(TM) Ultra 7 165H",
      "monitorConnected": true,
      "ethernetAdapterCount": 2,
      "ieee8021xEnabled": false,
      "network": {
        "wired": [
          {
            "name": "eth0",
            "ipAddress": "10.49.76.163",
            "macAddress": "AA:BB:CC:DD:EE:FF"
          },
          {
            "name": "eth1",
            "ipAddress": "10.49.76.164",
            "macAddress": "AA:BB:CC:DD:EE:00"
          }
        ],
        "wireless": {
          "ipAddress": "10.0.2.25"
        }
      }
    },
    "bmc": {
      "vendor": "string",
      "model": "string",
      "firmwareVersion": "string"
    }
  }
}
```
> Fields are grouped by subsystem (`amt`, `os`, `bmc`). Adding new peripheral data tomorrow (e.g. BMC firmware version, future HW interfaces) means adding a new top-level section under `deviceInfo` — no consumer needs to guess which fields belong where. Network details are scoped to the subsystem that reported them (`amt.network` vs `os.network`).

---

## API Design

### Request

```
GET /api/v1/devices/export
Authorization: Bearer <token>
Accept: application/json        (default)
Accept: text/csv                (for CSV export)
```

### Response (JSON)

```json
{
  "totalCount": 10,
  "exportedAt": "2026-07-07T06:00:00Z",
  "data": [
    { ... device record ... },
    { ... device record ... }
  ]
}
```

---

## Open Questions

### 1. Where will wired/wireless network fields come from?

The proposed JSON example includes `amt.network.wired`, `amt.network.wireless`, `os.network.wired[]`, and `os.network.wireless`. These fields **do not currently exist** in `DeviceInfo`.

- Does this require extending `rpc amtinfo --sync` to collect network adapter details?
- Does this require a DB schema update (new fields in the `deviceInfo` JSON blob)?

### 2. DB schema alignment

The proposed export JSON uses a nested structure (`amt.{}`, `os.{}`, `bmc.{}`), but the DB today stores `deviceInfo` as a flat JSON blob.

- Do we need to update the DB schema to match the nested structure, or do we keep the flat blob and transform it at the API layer on export?
- If we keep the flat DB schema and only reshape on export: any future change to the DB field names or structure will silently break the export API. Who is responsible for keeping the mapping in sync?
- If we update the DB to store the nested structure: this is a breaking migration — all existing `deviceInfo` rows need to be migrated, and every writer (`rpc amtinfo --sync`, Console API) needs to be updated.

### 3. Do we need export metadata?

Should the response include Dicovery feilds as well fields such as:

- `exportedAt` 
- `exportedBy`
- `lastUpdated`
- `lastDiscovered`

### 4. Do we need a summary section?

Should the export include aggregated counts such as:

- Total devices
- Activated vs. not activated count
- Discovered count
- vPro count vs. ISM count

---
