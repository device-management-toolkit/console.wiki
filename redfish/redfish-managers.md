# Redfish Managers Resource

## Table of Contents

- [Overview](#overview)
  - [References](#references)
- [Implementation Guidelines](#implementation-guidelines)
- [URIs - Supported](#uris---supported)
  - [Status Indicators](#status-indicators)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
  - [GET /redfish/v1/Managers - Managers Collection Endpoint](#get-redfishv1managers---managers-collection-endpoint)
  - [GET /redfish/v1/Managers/{ManagerId} - Individual Manager Endpoint](#get-redfishv1managersmanagerid---individual-manager-endpoint)
  - [PATCH /redfish/v1/Managers/{ManagerId} - Update Manager](#patch-redfishv1managersmanagerid---update-manager)
  - [GET /redfish/v1/Managers/{ManagerId}/NetworkProtocol - Network Protocol Configuration](#get-redfishv1managersmanageridnetworkprotocol---network-protocol-configuration)
  - [PATCH /redfish/v1/Managers/{ManagerId}/NetworkProtocol - Update Network Configuration](#patch-redfishv1managersmanageridnetworkprotocol---update-network-configuration)
  - [GET /redfish/v1/Managers/{ManagerId}/EthernetInterfaces - Manager Network Interfaces](#get-redfishv1managersmanageridethernetinterfaces---manager-network-interfaces)
  - [GET /redfish/v1/Managers/{ManagerId}/EthernetInterfaces/{InterfaceId} - Individual Network Interface](#get-redfishv1managersmanageridethernetinterfacesinterfaceid---individual-network-interface)
  - [GET /redfish/v1/Managers/{ManagerId}/LogServices - Manager Log Services](#get-redfishv1managersmanageridlogservices---manager-log-services)
  - [GET /redfish/v1/Managers/{ManagerId}/LogServices/{LogServiceId} - Individual Log Service](#get-redfishv1managersmanageridlogserviceslogserviceid---individual-log-service)
  - [GET /redfish/v1/Managers/{ManagerId}/VirtualMedia - Virtual Media Collection](#get-redfishv1managersmanageridvirtualmedia---virtual-media-collection)
  - [POST /redfish/v1/Managers/{ManagerId}/VirtualMedia/{MediaId}/Actions/VirtualMedia.InsertMedia - Insert Virtual Media](#post-redfishv1managersmanageridvirtualmediamediaidactionsvirtualmediainsertmedia---insert-virtual-media)
  - [POST /redfish/v1/Managers/{ManagerId}/Actions/Manager.Reset - Manager Reset Action](#post-redfishv1managersmanageridactionsmanagerreset---manager-reset-action)
  - [GET /redfish/v1/Managers/{ManagerId}/SerialInterfaces - Serial Interfaces](#get-redfishv1managersmanageridserialinterfaces---serial-interfaces)
- [Property Support Summary](#property-support-summary)
  - [Properties with AMT Limitations](#properties-with-amt-limitations)
  - [Properties Not Applicable for AMT](#properties-not-applicable-for-amt)

## Overview

The Managers resource represents management controller capabilities in the Redfish data model, providing access to Intel Active Management Technology (AMT) management functions through standardized Redfish interfaces. This resource is device-specific and handles the mapping of AMT management capabilities to DMTF-compliant Manager schema.

> **📋 PLANNING STATUS**: This document represents future planning for Managers implementation in DMT Console. All endpoints and features described are currently in the analysis and design phase and are planned for future development.

**Endpoint Overview:**

- **Managers Collection** - Retrieves all management controllers in the service
- **Individual Manager** - Provides detailed manager information including AMT capabilities
- **Network Service Configuration** - Manages network interfaces and remote access settings
- **Certificate Management** - Handles digital certificates and security credentials
- **Virtual Media** - Supports remote media mounting and management capabilities
- **Log Services** - Provides system event logging and retrieval functionality

### References

- **DMTF Redfish Specification**: [Manager Schema](https://redfish.dmtf.org/schemas/v1/Manager.json)
- **Intel AMT SDK**: Active Management Technology Software Development Kit
- **AMT Management Interface**: Intel AMT management capabilities and APIs
- **DMTF Manager Profile**: Redfish Manager implementation guidelines

## Implementation Guidelines

The Managers implementation must:

1. **AMT Integration**: Seamlessly map Intel AMT management capabilities to Redfish Manager schema
2. **Standards Compliance**: Maintain full compatibility with DMTF Redfish Manager standards
3. **Security**: Implement robust security measures for management controller access
4. **Performance**: Provide efficient access to AMT management functions
5. **Reliability**: Ensure reliable management operations with appropriate error handling
6. **Compatibility**: Support various AMT versions and capabilities

## URIs - Supported

### Status Indicators

- ✅ **Supported** - Fully implemented and tested
- 🚧 **In Progress** - Currently under development
- 📋 **Planned** - Scheduled for future implementation

*Note: All endpoints are currently in planning phase and will be implemented as part of the Redfish service expansion.*

## URIs - Not Supported

*This section will be populated with endpoints that are not supported in the current implementation.*

## URIs - To be Analysed

The following Managers endpoints require analysis for AMT integration, based on DMTF Redfish Publications OpenAPI specification:

### GET /redfish/v1/Managers - Managers Collection Endpoint

**Status**: 📋 Planned

**Purpose**: Retrieve collection of management controllers

**AMT Integration**: Map to AMT-enabled devices

### GET /redfish/v1/Managers/{ManagerId} - Individual Manager Endpoint

**Status**: 📋 Planned

**Purpose**: Retrieve individual manager details

**AMT Integration**: Map to specific AMT controller

### PATCH /redfish/v1/Managers/{ManagerId} - Update Manager

**Status**: 📋 Planned

**Purpose**: Update manager configuration

**AMT Integration**: Configure AMT management settings

### GET /redfish/v1/Managers/{ManagerId}/NetworkProtocol - Network Protocol Configuration

**Status**: 📋 Planned

**Purpose**: Retrieve network protocol configuration

**AMT Integration**: Map to AMT network settings

### PATCH /redfish/v1/Managers/{ManagerId}/NetworkProtocol - Update Network Configuration

**Status**: 📋 Planned

**Purpose**: Update network protocol settings

**AMT Integration**: Configure AMT network services

### GET /redfish/v1/Managers/{ManagerId}/EthernetInterfaces - Manager Network Interfaces

**Status**: 📋 Planned

**Purpose**: Retrieve manager network interfaces

**AMT Integration**: Map to AMT network interfaces

### GET /redfish/v1/Managers/{ManagerId}/EthernetInterfaces/{InterfaceId} - Individual Network Interface

**Status**: 📋 Planned

**Purpose**: Retrieve individual network interface details

**AMT Integration**: Map to specific AMT interface configuration

### GET /redfish/v1/Managers/{ManagerId}/LogServices - Manager Log Services

**Status**: 📋 Planned

**Purpose**: Retrieve available log services

**AMT Integration**: Map to AMT logging capabilities

### GET /redfish/v1/Managers/{ManagerId}/LogServices/{LogServiceId} - Individual Log Service

**Status**: 📋 Planned

**Purpose**: Retrieve individual log service details

**AMT Integration**: Map to specific AMT logging function

### GET /redfish/v1/Managers/{ManagerId}/VirtualMedia - Virtual Media Collection

**Status**: 📋 Planned

**Purpose**: Retrieve virtual media capabilities

**AMT Integration**: Map to AMT virtual media functions

### POST /redfish/v1/Managers/{ManagerId}/VirtualMedia/{MediaId}/Actions/VirtualMedia.InsertMedia - Insert Virtual Media

**Status**: 📋 Planned

**Purpose**: Insert virtual media

**AMT Integration**: Use AMT virtual media insertion

### POST /redfish/v1/Managers/{ManagerId}/Actions/Manager.Reset - Manager Reset Action

**Status**: 📋 Planned

**Purpose**: Reset management controller

**AMT Integration**: Implement AMT reset functionality

### GET /redfish/v1/Managers/{ManagerId}/SerialInterfaces - Serial Interfaces

**Status**: 📋 Planned

**Purpose**: Retrieve serial interface configuration

**AMT Integration**: Map to AMT serial over LAN capabilities

## Property Support Summary

### Properties with AMT Limitations

*This section will be populated with properties that have limitations when working with Intel AMT.*

### Properties Not Applicable for AMT

*This section will be populated with properties that are not applicable in the Intel AMT environment.*
