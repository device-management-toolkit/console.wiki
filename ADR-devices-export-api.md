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

> **Decision for Option A:** All AMT, OS, and peripheral fields are mixed into a single flat blob. As more peripherals are added (e.g. BMC, future hardware interfaces), the flat list grows unmanageably. Consumers of the export have no easy way to understand which fields belong to which subsystem without reading documentation.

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

> **Decision for Option B:** Better than a flat blob, but this needs slight modifications. Things like CPU model and physical network adapters don't really belong under `os`, they're platform info. Also, calling the section `amt` is misleading since it also covers ISM devices. We took this structure and cleaned it up in Option C.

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
  "totalCount": 4,
  "exportedAt": "2026-07-07T06:00:00Z",
  "data": [
    {
      "guid": "143e4567-e89b-12d3-a456-426614174000",
      "hostname": "lab-pc-01",
      "friendlyName": "Lab PC Alpha",
      "tags": ["campus-lab", "shared-device"],
      "dnsSuffix": "corp.example.com",
      "deviceInfo": {
        "currentMode": "Admin",
        "discovered": true,
        "lastUpdated": "2026-07-07T05:00:00Z",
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
            "wired": { "ipAddress": "10.0.0.12", "dhcp": true, "static": false },
            "wireless": { "ipAddress": "192.168.1.20" }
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
              { "name": "eth0", "ipAddress": "10.49.76.163", "macAddress": "AA:BB:CC:DD:EE:FF" },
              { "name": "eth1", "ipAddress": "10.49.76.164", "macAddress": "AA:BB:CC:DD:EE:00" }
            ],
            "wireless": { "ipAddress": "10.0.2.25" }
          }
        },
        "bmc": {
          "vendor": "AMI",
          "model": "MegaRAC",
          "firmwareVersion": "1.2.3"
        }
      }
    },
    {
      "guid": "243e4567-e89b-12d3-a456-426614174001",
      "hostname": "lab-pc-02",
      "friendlyName": "Lab PC Beta",
      "tags": ["campus-lab"],
      "dnsSuffix": "corp.example.com",
      "deviceInfo": {
        "currentMode": "client control mode",
        "discovered": true,
        "lastUpdated": "2026-07-06T18:00:00Z",
        "amt": {
          "amtEnabledInBIOS": true,
          "fwVersion": "16.0.15",
          "fwBuild": "3100",
          "fwSku": "8",
          "features": "AMT Pro",
          "tlsMode": "TLS 1.2",
          "lmsInstalled": true,
          "lmsVersion": "2410.5.0.0",
          "meInterfaceVersion": "16.0.15.1900",
          "dhcpEnabled": true,
          "certHashes": ["c3d4e5"],
          "upid": {
            "csmeId": "5B56B40D6FEA573193620111",
            "oemId": "",
            "oemPlatformIdType": "Not Set (0)"
          },
          "network": {
            "wired": { "ipAddress": "10.0.0.13", "dhcp": true, "static": false },
            "wireless": null
          }
        },
        "os": {
          "name": "windows",
          "version": "10.0.19045",
          "distro": "Windows 10 Enterprise",
          "cpu": "Intel(R) Core(TM) i5-1235U",
          "monitorConnected": false,
          "ethernetAdapterCount": 1,
          "ieee8021xEnabled": false,
          "network": {
            "wired": [
              { "name": "Ethernet", "ipAddress": "10.49.76.170", "macAddress": "BB:CC:DD:EE:FF:00" }
            ],
            "wireless": null
          }
        },
        "bmc": null
      }
    },
    {
      "guid": "343e4567-e89b-12d3-a456-426614174002",
      "hostname": "discovered-pc-01",
      "friendlyName": "",
      "tags": [],
      "dnsSuffix": "",
      "deviceInfo": {
        "currentMode": "not activated",
        "discovered": true,
        "lastUpdated": "2026-07-07T03:15:00Z",
        "amt": {
          "amtEnabledInBIOS": true,
          "fwVersion": "15.0.45",
          "fwBuild": "2900",
          "fwSku": "16400",
          "features": "Intel Standard Manageability Corporate",
          "tlsMode": null,
          "lmsInstalled": false,
          "lmsVersion": null,
          "meInterfaceVersion": "15.0.45.2100",
          "dhcpEnabled": true,
          "certHashes": [],
          "upid": null,
          "network": {
            "wired": { "ipAddress": "10.0.0.20", "dhcp": true, "static": false },
            "wireless": null
          }
        },
        "os": {
          "name": "linux",
          "version": "5.15.0-91-generic",
          "distro": "Ubuntu 22.04 LTS",
          "cpu": "Intel(R) Core(TM) i3-1115G4",
          "monitorConnected": false,
          "ethernetAdapterCount": 1,
          "ieee8021xEnabled": false,
          "network": {
            "wired": [
              { "name": "eth0", "ipAddress": "10.49.76.180", "macAddress": "CC:DD:EE:FF:00:11" }
            ],
            "wireless": null
          }
        },
        "bmc": null
      }
    },
    {
      "guid": "443e4567-e89b-12d3-a456-426614174003",
      "hostname": "lab-server-01",
      "friendlyName": "Lab Server Rack A",
      "tags": ["server", "rack-a"],
      "dnsSuffix": "corp.example.com",
      "deviceInfo": {
        "currentMode": "Admin",
        "discovered": false,
        "lastUpdated": "2026-07-05T12:00:00Z",
        "amt": {
          "amtEnabledInBIOS": true,
          "fwVersion": "16.1.32",
          "fwBuild": "3400",
          "fwSku": "16392",
          "features": "AMT Pro Corporate",
          "tlsMode": "TLS 1.3",
          "lmsInstalled": true,
          "lmsVersion": "2410.5.0.0",
          "meInterfaceVersion": "16.1.32.2200",
          "dhcpEnabled": false,
          "certHashes": ["f1e2d3", "a4b5c6"],
          "upid": {
            "csmeId": "6C67C51E7GFB684204730222",
            "oemId": "DELL",
            "oemPlatformIdType": "Type 1"
          },
          "network": {
            "wired": { "ipAddress": "10.0.1.5", "dhcp": false, "static": true },
            "wireless": null
          }
        },
        "os": {
          "name": "linux",
          "version": "6.5.0-45-generic",
          "distro": "Ubuntu 22.04 LTS",
          "cpu": "Intel(R) Xeon(R) E-2386G",
          "monitorConnected": false,
          "ethernetAdapterCount": 4,
          "ieee8021xEnabled": true,
          "network": {
            "wired": [
              { "name": "eth0", "ipAddress": "10.49.77.5", "macAddress": "DD:EE:FF:00:11:22" },
              { "name": "eth1", "ipAddress": "10.49.77.6", "macAddress": "DD:EE:FF:00:11:23" },
              { "name": "eth2", "ipAddress": "10.49.77.7", "macAddress": "DD:EE:FF:00:11:24" },
              { "name": "eth3", "ipAddress": "10.49.77.8", "macAddress": "DD:EE:FF:00:11:25" }
            ],
            "wireless": null
          }
        },
        "bmc": {
          "vendor": "Dell",
          "model": "iDRAC9",
          "firmwareVersion": "6.10.30.10"
        }
      }
    }
  ]
}
```

---

## Open Questions

### 1. Where will wired/wireless network fields come from?

The proposed JSON example includes `amt.network.wired`, `amt.network.wireless`, `os.network.wired[]`, and `os.network.wireless`. These fields do not currently exist in `DeviceInfo`.

- Does this require extending rpc amtinfo --sync to collect network adapter details?
- Does this require a DB schema update (new fields in the deviceInfo JSON blob)?

**Sudhir:**

- For **Management Engine (me) network**: wired/wireless IP addresses come from existing AMT fields already collected by `rpc amtinfo --sync`. These are part of the standard ME interface query.
- For **Operating System (os) network**: detailed adapter and IP information requires extended OS telemetry collection. This may require:
  - Enhancement to `rpc amtinfo --sync` to collect detailed OS network adapter list
  - DB schema update to store the expanded OS network details in `deviceInfo`

### 2. DB schema alignment

The proposed export JSON uses a nested structure (`amt.{}`, `os.{}`, `bmc.{}`), but the DB today stores `deviceInfo` as a flat JSON blob.

- Do we need to update the DB schema to match the nested structure, or do we keep the flat blob and transform it at the API layer on export?
- If we keep the flat DB schema and only reshape on export: any future change to the DB field names or structure will silently break the export API. Who is responsible for keeping the mapping in sync?
 -If we update the DB to store the nested structure: this is a breaking migration — all existing deviceInfo rows need to be migrated, and every writer (rpc amtinfo --sync, Console API) needs to be updated.

**Sudhir:**

- **Strategy**: Keep the database schema flat (minimal breaking changes), and perform the nested transformation at the API layer (in the export endpoint).
- **Responsibility**: The export API handler is responsible for mapping flat DB fields → nested JSON response. A mapping helper will document the flat→nested transformation.
- **Future Migration Path**: If Console adopts nested `deviceInfo` at the DB level, the export API will need to evolve accordingly. This will be driven by a separate ADR when the time comes.

### 3. Do we need export metadata?

Should the response include metadata fields such as:

- `exportedAt` — timestamp when export was generated
- `exportedBy` — authenticated user ID
- `exportFormat` — schema version for versioning
- `filterApplied` — which filters were active for this export

**Sudhir:**

- **Yes**, all four fields are included in the response schema.
- `exportedAt` and `exportFormat` are **required** for auditing and schema compatibility.
- `exportedBy` and `filterApplied` are **optional** to support scenarios where the export is run by a system service or lacks filter context.
- This enables downstream tooling to understand *when* the export occurred, *who* initiated it, and *what filters* were applied.

### 4. Do we need a summary section?

Should the export include aggregated counts?

- Total devices
- activatedCount vs. not activated count
- discoveredCount
- vProCount vs. ISMCount

**Sudhir:**

- **Current**: Include only `totalCount` for simplicity. This is the most critical metric and unblocks the feature.
- **Future enhancements** (Phase 2+): Add `activatedCount`, `discoveredCount`, and distribution breakdowns (`byOperatingSystem`, `byTlsMode`) once operational dashboards require them.

---

## Option C — Proposed nested structure (grouped for export readability) 

> **Decision: Option C is chosen.** This is the cleaned-up version of Option B. `amt` is renamed to `me` so it works for both AMT and ISM devices. Hardware details like CPU and network adapters now live under a dedicated `platform` section instead of being lumped into `os`.

### Data Grouping Overview

The export organizes device information into logical subsystems for clarity and extensibility:

```mermaid
graph TB
    Export["Device Export Response"]
    Export --> Metadata["Metadata<br/>exportedAt, exportedBy<br/>exportFormat, filterApplied"]
    Export --> Summary["Summary Statistics<br/>totalCount"]
    Export --> Data["Data Array<br/>Individual Device Records"]

    Data --> Device["Device Record<br/>guid, hostname, friendlyName<br/>tags, dnsSuffix"]
    Device --> DeviceInfo["deviceInfo Object"]

    DeviceInfo --> ME["Management Engine - me<br/>AMT/ISM firmware, TLS config<br/>network settings, certificates, UPID"]
    DeviceInfo --> OS["Operating System - os<br/>OS name, version, distro<br/>LMS Info, monitors, 802.1X"]
    DeviceInfo --> Platform["Platform Details - platform<br/>CPU model, adapter count<br/>wired and wireless adapters"]
    DeviceInfo --> BMC["Baseboard Mgmt - bmc<br/>High-level summary"]

    ME --> MENetwork["ME Network<br/>wired IP, DHCP, wireless IP"]
    Platform --> PlatformAdapters["Adapters<br/>wired interfaces with IPs and MACs<br/>wireless IP"]
```

#### Example Device Record - ME Device

```json
{
  "guid": "143e4567-e89b-12d3-a456-426614174000",
  "hostname": "lab-pc-01",
  "friendlyName": "Lab PC Alpha",
  "tags": ["campus-lab", "shared-device"],
  "dnsSuffix": "corp.example.com",
  "firstDiscovered": "2025-06-15T10:30:00Z",
  "lastSynced": "2026-07-20T14:22:15Z",
  "lastUpdated": "2026-07-20T14:22:15Z",
  "deviceInfo": {
    "me": {
      "currentMode": "Admin",
      "mebxEnabledInBIOS": true,
      "fwVersion": "16.1.32",
      "fwBuild": "3400",
      "fwSku": "16392",
      "features": "AMT Pro Corporate",
      "tlsMode": "TLS 1.2",
      "dhcpEnabled": true,
      "certHashes": ["a1b2c3xxx", "d4e5f6xxx"],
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
      "lmsInstalled": true,
      "lmsVersion": "2410.5.0.0",
      "meInterfaceVersion": "16.1.25.2124",
      "monitorConnected": true,
      "ieee8021xEnabled": false
    },
    "platform": {
      "cpu": "Intel(R) Core(TM) Ultra 7 165H",
      "ethernetAdapterCount": 2,
      "adapters": {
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
    "bmc": null
  }
}
```

> **Note on BMC fields:** Currently restricted to high-level summary (vendor, model, firmware version). Future versions will expand to include sensors, event logs, firmware upgrade capabilities, and detailed health status.

#### Example Device Record — Non-ME Device

For devices without Management Engine capabilities (e.g., standard Intel systems, non-vPro workstations, or non-Intel platforms), the `me` field is `null`:

```json
{
  "guid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "hostname": "standard-pc-05",
  "friendlyName": "Standard Workstation",
  "tags": ["standard-fleet"],
  "dnsSuffix": "corp.example.com",
  "firstDiscovered": "2025-08-10T09:15:00Z",
  "lastSynced": "2026-07-15T11:45:30Z",
  "lastUpdated": "2026-07-15T11:45:30Z",
  "deviceInfo": {
    "me": null,
    "os": {
      "name": "linux",
      "version": "6.8.0-51-generic",
      "distro": "Ubuntu 24.04 LTS",
      "lmsInstalled": true,
      "lmsVersion": "2410.5.0.0",
      "meInterfaceVersion": "16.1.25.2124",
      "monitorConnected": true,
      "ieee8021xEnabled": false
    },
    "platform": {
      "cpu": "Intel(R) Core(TM) Ultra 7 165H",
      "ethernetAdapterCount": 2,
      "adapters": {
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
        "wireless": null
      }
    },
    "bmc": null
  }
}
```

#### JSON Schema

**All export responses MUST confirm to this schema for Option C (nested structure):**

```json
{
  "title": "Device Export Response (Option B - Nested)",
  "type": "object",
  "required": ["metadata", "summary", "data"],
  "properties": {
    "metadata": {
      "type": "object",
      "required": ["exportedAt", "exportFormat"],
      "properties": {
        "exportedAt": {
          "type": "string",
          "format": "date-time",
          "description": "ISO 8601 timestamp when the export was generated"
        },
        "exportedBy": {
          "type": ["string", "null"],
          "description": "Authenticated user ID or system identifier"
        },
        "exportFormat": {
          "type": "string",
          "enum": ["v1"],
          "description": "Schema version for backwards compatibility"
        },
        "filterApplied": {
          "type": ["object", "null"],
          "description": "Filters applied to this export"
        }
      }
    },
    "summary": {
      "type": "object",
      "required": ["totalCount"],
      "properties": {
        "totalCount": { "type": "integer", "minimum": 0, "description": "Total number of devices matching the export filters" }
      },
      "description": "Summary statistics for the export. Future versions will include activatedCount, discoveredCount, and distribution by OS/TLS mode."
    },
    "data": {
      "type": "array",
      "description": "Array of exported device records",
      "items": {
        "type": "object",
        "required": ["guid", "hostname", "deviceInfo"],
        "properties": {
          "guid": { "type": "string", "format": "uuid" },
          "hostname": { "type": "string" },
          "friendlyName": { "type": ["string", "null"] },
          "tags": { "type": "array", "items": { "type": "string" } },
          "dnsSuffix": { "type": ["string", "null"] },
          "firstDiscovered": { "type": ["string", "null"], "format": "date-time" },
          "lastSynced": { "type": ["string", "null"], "format": "date-time" },
          "lastUpdated": { "type": ["string", "null"], "format": "date-time" },
          "deviceInfo": { "$ref": "#/definitions/DeviceInfo" }
        }
      }
    }
  },
  "definitions": {
    "DeviceInfo": {
      "type": "object",
      "required": ["me", "os", "platform", "bmc"],
      "properties": {
        "me": { "$ref": "#/definitions/MEInfo" },
        "os": { "$ref": "#/definitions/OSInfo" },
        "platform": { "$ref": "#/definitions/PlatformInfo" },
        "bmc": { "$ref": "#/definitions/BMCInfo" }
      }
    },
    "MEInfo": {
      "type": ["object", "null"],
      "properties": {
        "currentMode": {
          "type": ["string", "null"],
          "description": "Management Engine control mode (AMT for vPro, ISM for standard)"
        },
        "mebxEnabledInBIOS": { "type": "boolean" },
        "fwVersion": { "type": ["string", "null"] },
        "fwBuild": { "type": ["string", "null"] },
        "fwSku": { "type": ["string", "null"] },
        "features": { "type": ["string", "null"] },
        "tlsMode": { "type": ["string", "null"] },
        "dhcpEnabled": { "type": "boolean" },
        "certHashes": { "type": "array", "items": { "type": "string" } },
        "upid": { "$ref": "#/definitions/UPID" },
        "network": { "$ref": "#/definitions/MENetwork" }
      }
    },
    "PlatformInfo": {
      "type": ["object", "null"],
      "description": "Hardware platform details independent of the operating system",
      "properties": {
        "cpu": { "type": ["string", "null"], "description": "CPU model string as reported by the platform" },
        "ethernetAdapterCount": { "type": ["integer", "null"], "minimum": 0, "description": "Total number of physical Ethernet adapters detected" },
        "adapters": { "$ref": "#/definitions/PlatformAdapters" }
      }
    },
    "PlatformAdapters": {
      "type": ["object", "null"],
      "description": "Physical network adapter inventory for the device",
      "properties": {
        "wired": {
          "type": ["array", "null"],
          "description": "List of wired (Ethernet) network adapters",
          "items": {
            "type": "object",
            "required": ["name"],
            "properties": {
              "name": { "type": "string", "description": "Adapter interface name (e.g. eth0, Ethernet)" },
              "ipAddress": { "type": ["string", "null"], "format": "ipv4" },
              "macAddress": { "type": ["string", "null"] }
            }
          }
        },
        "wireless": {
          "type": ["object", "null"],
          "description": "Wireless adapter summary",
          "properties": {
            "ipAddress": { "type": ["string", "null"], "format": "ipv4" }
          }
        }
      }
    },
    "OSInfo": {
      "type": ["object", "null"],
      "properties": {
        "name": { "type": ["string", "null"] },
        "version": { "type": ["string", "null"] },
        "distro": { "type": ["string", "null"] },
        "lmsInstalled": { "type": "boolean" },
        "lmsVersion": { "type": ["string", "null"] },
        "meInterfaceVersion": { "type": ["string", "null"] },
        "monitorConnected": { "type": "boolean" },
        "ieee8021xEnabled": { "type": "boolean" }
      }
    },
    "BMCInfo": {
      "type": ["object", "null"],
      "properties": {
        "vendor": { "type": ["string", "null"] },
        "model": { "type": ["string", "null"] },
        "firmwareVersion": { "type": ["string", "null"] }
      }
    },
    "UPID": {
      "type": ["object", "null"],
      "properties": {
        "csmeId": { "type": ["string", "null"] },
        "oemId": { "type": ["string", "null"] },
        "oemPlatformIdType": { "type": ["string", "null"] }
      }
    },
    "MENetwork": {
      "type": "object",
      "properties": {
        "wired": {
          "type": ["object", "null"],
          "properties": {
            "ipAddress": { "type": ["string", "null"], "format": "ipv4" },
            "dhcp": { "type": ["boolean", "null"] },
            "static": { "type": ["boolean", "null"] }
          }
        },
        "wireless": {
          "type": ["object", "null"],
          "properties": {
            "ipAddress": { "type": ["string", "null"], "format": "ipv4" }
          }
        }
      }
    }
  }
}
```

#### Pagination & Filtering

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| `limit` | integer | 25 | 100 | Number of devices per page |
| `offset` | integer | 0 | N/A | Starting position (0-based) |
| `tags` | string | (none) | N/A | Comma-separated list; returns devices matching ANY tag |
| `status` | string | all | N/A | Values: `connected`, `disconnected`, `all` |
| `discovered` | boolean | N/A | N/A | If true, returns only discovered devices |

#### HTTP Endpoint Specification

**Endpoint:** `GET /api/v1/devices/export`

**Authentication:** Bearer JWT token from `POST /api/v1/authorize`

**Headers:**

| Header | Value | Required | Notes |
|--------|-------|----------|-------|
| `Authorization` | Bearer `<jwt_token>` | Yes | Signed JWT; expiration enforced per `auth.jwtExpiration` |
| `Accept` | `application/json` \| `text/csv` | No | Defaults to `application/json` if omitted; CSV support is future |

**Query Example:**

```
GET /api/v1/devices/export?tags=vPro,production&status=connected
```

**Response (Status 200 - JSON):**

Conforms to the JSON Schema defined above. Returns an object with `metadata`, `summary`, and `data` array.

**Error Responses:**

- `401 Unauthorized` — Missing or invalid JWT token
- `400 Bad Request` — Invalid query parameter (e.g., `limit > 100`, malformed tag list)
- `403 Forbidden` — Authenticated user lacks export permissions
- `500 Internal Server Error` — Database or export generation failure

---
