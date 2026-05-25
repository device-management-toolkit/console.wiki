# Redfish EventService Resource

## Table of Contents

- [Overview](#overview)
  - [References](#references)
- [Implementation Guidelines](#implementation-guidelines)
- [URIs - Supported](#uris---supported)
  - [Status Indicators](#status-indicators)
- [URIs - Not Supported](#uris---not-supported)
- [URIs - To be Analysed](#uris---to-be-analysed)
  - [GET /redfish/v1/EventService - Event Service Endpoint](#get-redfishv1eventservice---event-service-endpoint)
  - [GET /redfish/v1/EventService/Subscriptions - Event Subscriptions Collection](#get-redfishv1eventservicesubscriptions---event-subscriptions-collection)
  - [POST /redfish/v1/EventService/Subscriptions - Create Event Subscription](#post-redfishv1eventservicesubscriptions---create-event-subscription)
  - [GET /redfish/v1/EventService/Subscriptions/{SubscriptionId} - Individual Subscription](#get-redfishv1eventservicesubscriptionssubscriptionid---individual-subscription)
  - [PATCH /redfish/v1/EventService/Subscriptions/{SubscriptionId} - Update Subscription](#patch-redfishv1eventservicesubscriptionssubscriptionid---update-subscription)
  - [DELETE /redfish/v1/EventService/Subscriptions/{SubscriptionId} - Delete Subscription](#delete-redfishv1eventservicesubscriptionssubscriptionid---delete-subscription)
  - [POST /redfish/v1/EventService/Actions/EventService.SubmitTestEvent - Submit Test Event](#post-redfishv1eventserviceactionseventservicesubmittestevent---submit-test-event)
  - [GET /redfish/v1/EventService/EventDestinations - Event Destinations Collection](#get-redfishv1eventserviceeventdestinations---event-destinations-collection)
  - [POST /redfish/v1/EventService/EventDestinations - Create Event Destination](#post-redfishv1eventserviceeventdestinations---create-event-destination)
  - [GET /redfish/v1/EventService/EventDestinations/{EventDestinationId} - Individual Event Destination](#get-redfishv1eventserviceeventdestinationseventdestinationid---individual-event-destination)
- [Property Support Summary](#property-support-summary)
  - [Properties with DMT Limitations](#properties-with-dmt-limitations)
  - [Properties Not Applicable for DMT](#properties-not-applicable-for-dmt)

## Overview

The EventService resource provides comprehensive event handling capabilities for the DMT Console's Redfish implementation. This service-level resource manages event subscriptions, notifications, and event processing while integrating with the existing DMT event infrastructure and AMT device event systems.

> **📋 PLANNING STATUS**: This document represents future planning for EventService implementation in DMT Console. All endpoints and features described are currently in the analysis and design phase and are planned for future development.

**Endpoint Overview:**

- **EventService** - Provides centralized event management and subscription services
- **Event Subscription Management** - Handles client subscription creation, configuration, and lifecycle
- **Event Filtering and Routing** - Implements event type filtering and conditional routing
- **Push Notification Mechanisms** - Delivers real-time events via webhooks and callbacks
- **AMT Integration** - Translates AMT device events to Redfish format

### References

- **DMTF Redfish Specification**: [EventService Schema](https://redfish.dmtf.org/schemas/v1/EventService.json)
- **DMTF Event Schema**: [Event Schema](https://redfish.dmtf.org/schemas/v1/Event.json)
- **AMT Event System**: Intel AMT device event infrastructure
- **DMT Event Infrastructure**: Existing DMT event handling system

## Implementation Guidelines

The EventService implementation must:

1. **AMT Integration**: Seamlessly integrate with Intel AMT device event systems
2. **Standards Compliance**: Maintain full compatibility with DMTF Redfish EventService standards
3. **Real-time Processing**: Provide low-latency event processing and delivery
4. **Scalability**: Support high-volume event processing for large device deployments
5. **Security**: Implement secure event transmission and subscriber authentication
6. **Reliability**: Ensure reliable event delivery with appropriate retry mechanisms

## URIs - Supported

### Status Indicators

- ✅ **Supported** - Fully implemented and tested
- 🚧 **In Progress** - Currently under development
- 📋 **Planned** - Scheduled for future implementation

*Note: All endpoints are currently in planning phase and will be implemented as part of the Redfish service expansion.*

## URIs - Not Supported

*This section will be populated with endpoints that are not supported in the current implementation.*

## URIs - To be Analysed

The following EventService endpoints require analysis for DMT Console integration, based on DMTF Redfish Publications OpenAPI specification:

### GET /redfish/v1/EventService - Event Service Endpoint

**Status**: 📋 Planned

**Purpose**: Retrieve event service configuration and capabilities

**DMT Integration**: Integrate with existing DMT event infrastructure

### GET /redfish/v1/EventService/Subscriptions - Event Subscriptions Collection

**Status**: 📋 Planned

**Purpose**: Retrieve collection of event subscriptions

**DMT Integration**: Map to DMT subscription management

### POST /redfish/v1/EventService/Subscriptions - Create Event Subscription

**Status**: 📋 Planned

**Purpose**: Create new event subscription

**DMT Integration**: Use DMT subscription workflow

### GET /redfish/v1/EventService/Subscriptions/{SubscriptionId} - Individual Subscription

**Status**: 📋 Planned

**Purpose**: Retrieve individual subscription details

**DMT Integration**: Map to DMT subscription data

### PATCH /redfish/v1/EventService/Subscriptions/{SubscriptionId} - Update Subscription

**Status**: 📋 Planned

**Purpose**: Update subscription properties

**DMT Integration**: Use DMT subscription modification

### DELETE /redfish/v1/EventService/Subscriptions/{SubscriptionId} - Delete Subscription

**Status**: 📋 Planned

**Purpose**: Delete event subscription

**DMT Integration**: Use DMT subscription cleanup

### POST /redfish/v1/EventService/Actions/EventService.SubmitTestEvent - Submit Test Event

**Status**: 📋 Planned

**Purpose**: Submit test event for validation

**DMT Integration**: Test event delivery mechanisms

### GET /redfish/v1/EventService/EventDestinations - Event Destinations Collection

**Status**: 📋 Planned

**Purpose**: Retrieve collection of event destinations

**DMT Integration**: Map to DMT event destination management

### POST /redfish/v1/EventService/EventDestinations - Create Event Destination

**Status**: 📋 Planned

**Purpose**: Create new event destination

**DMT Integration**: Use DMT destination creation workflow

### GET /redfish/v1/EventService/EventDestinations/{EventDestinationId} - Individual Event Destination

**Status**: 📋 Planned

**Purpose**: Retrieve individual event destination details

**DMT Integration**: Map to specific destination configuration

## Property Support Summary

### Properties with DMT Limitations

*This section will be populated with properties that have limitations in the DMT Console context.*

### Properties Not Applicable for DMT

*This section will be populated with properties that are not applicable in the DMT Console environment.*
