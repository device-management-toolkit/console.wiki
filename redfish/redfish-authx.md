# Redfish Authorization and Authentication support in DMT Console

## Table of Contents

1. [Requirements Overview](#requirements-overview)
   - [Authentication and Authorization Support Publication](#authentication-and-authorization-support-publication)
2. [Redfish HTTP Basic Authentication Design](#redfish-http-basic-authentication-design)
   - [1. Authentication Support Advertisement](#1-authentication-support-advertisement)
   - [2. Redfish OpenAPI HTTP Basic Authentication Implementation Workflow](#2-redfish-openapi-http-basic-authentication-implementation-workflow)
   - [3. Redfish HTTP Basic Authentication Integration Points](#3-redfish-http-basic-authentication-integration-points)
   - [4. Configuration Structure](#4-configuration-structure)
   - [5. Authentication Sequence Flow](#5-authentication-sequence-flow)
3. [Future Support](#3-future-support)
   - [1. Overview of DMT Support for JWT](#1-overview-of-dmt-support-for-jwt)
   - [2. Current Login Flow (Configuration-Based Authentication)](#2-current-login-flow-configuration-based-authentication)

## Requirements Overview

Redfish Authentication and Authorization requires compliance with the DMTF Redfish Specification, specifically sections on Authentication and Authorization as described below:

1. [DSP0266 - 13.3 Authentication](<https://redfish.dmtf.org/schemas/DSP0266_1.15.1.html#authentication>)
1. [DSP0266 - 13.4 Authorization](<https://redfish.dmtf.org/schemas/DSP0266_1.15.1.html#authorization>)

Below is a quick summary of what the Redfish Specification mentions w.r.t Authentication:

1. The service shall support both HTTP Basic authentication and session-login authentication via the Redfish session service
1. All communication for authentication (and presumably management) shall use TLS (i.e., HTTPS) when using Basic authentication or session creation.
1. The service shall not use HTTP cookies for authentication of standard operations (GET/POST/PUT/PATCH/DELETE).
1. For session login: the client issues a POST to the Sessions collection URI (e.g., /redfish/v1/SessionService/Sessions) over HTTPS, with credentials in the body. Then the service returns a session token (typically returned in X-Auth-Token header) and that token is used in subsequent requests.
1. When using Basic authentication, support connections that conform to TLS/HTTPS.

Below is a quick summary of what the Redfish Specification mentions w.r.t Authorization:

1. Authorization is composed of a privilege model (users → roles → privileges) and an operation-to-privilege mapping (which operations require which privileges)
1. Privilege Model:
    - Authorization is role-based — users → roles → privileges.
    - Roles (e.g., Administrator, Operator, ReadOnly) define AssignedPrivileges and optional OemPrivileges.
    - Roles may be standard, OEM-defined, or restricted to limit privilege escalation.
1. Operation-to-Privilege Mapping:
    - Each REST operation (GET, POST, PATCH, DELETE, etc.) is authorized based on required privileges defined in a Privilege Registry.
    - Supports property overrides, subordinate overrides, and URI-specific overrides for fine-grained control.
    - Privilege checks use logical AND/OR combinations as specified per operation.
1. OAuth2 Support (Optional):
    - Bearer tokens can convey roles/privileges via scope claims (Redfish.Role.<RoleId>, Redfish.Privilege.<PrivilegeId>).
1. Compliance: Services must enforce least-privilege access and prevent privilege escalation across all authorization paths.

### Authentication and Authorization Support Publication

1. Discovery via Service Root :  The service's Service Root (/redfish/v1/) resource shall advertise authentication and session capabilities through its links. It typically contains:
    - Links/Sessions → points to the SessionService or directly to the Sessions Collection (/redfish/v1/SessionService/Sessions).
    - AccountService → points to where user and role management is defined (/redfish/v1/AccountService).

1. Session Service : The SessionService resource (/redfish/v1/SessionService) describes:
    - Whether session-based authentication is supported (ServiceEnabled property).
    - The maximum number of sessions allowed (SessionTimeout, MaxConcurrentSessions).
    - Link to the Sessions Collection, where clients can create a session by POSTing credentials.

    ```json
    Example:

    {
    "@odata.id": "/redfish/v1/SessionService",
    "Id": "SessionService",
    "ServiceEnabled": true,
    "SessionTimeout": 600,
    "Sessions": { "@odata.id": "/redfish/v1/SessionService/Sessions" }
    }
    ```

1. Supported Authentication Mechanisms: The Redfish service shall support HTTP Basic authentication and Redfish session-based login (per DSP0266 §13.3). If OAuth 2.0 is supported, this is advertised under:
    - /redfish/v1/AccountService/Oem/ or
    - /redfish/v1/AccountService/ExternalAccountProviders/
    which may include OAuth2 configuration endpoints and token service references.

1. Authorization Support Publication is done through the AccountService and Role Resources. The AccountService (/redfish/v1/AccountService) resource publishes:
   - Supported roles (Roles collection link).
   - Supported privileges for each role (AssignedPrivileges, OemPrivileges).
   - Authentication mode and external providers (if any).
   - Each Role resource describes:

    {
    "Id": "Administrator",
    "AssignedPrivileges": ["Login", "ConfigureManager", "ConfigureUsers", "ConfigureComponents", "ConfigureSelf"],
    "IsPredefined": true
    }

1. Privilege Registry:  The Privilege Registry is a published JSON schema (often under /redfish/v1/Registries/PrivilegeRegistry) that defines:
   - Which privileges are required for each resource type and HTTP operation.
   - Property-level and URI-specific overrides.
   - Logical privilege combinations (AND/OR).
   - This makes authorization self-describing, allowing clients and management tools to query and understand access requirements dynamically.

1. OAuth 2.0 Publication (if supported) is exposed through:
   - /redfish/v1/AccountService/OAuth2 (lists supported grant types, token URLs, scopes, etc.)
   - /redfish/v1/AccountService/ExternalAccountProviders (for linking external identity sources).

## Redfish HTTP Basic Authentication Design

The DMT Console Redfish Component implements **HTTP Basic Authentication** per [RFC 7617](https://tools.ietf.org/html/rfc7617) and DMTF Redfish Specification DSP0266 §13.3.

### 1. Authentication Support Advertisement

Redfish Basic Authentication is advertised through the OpenAPI specification using standard security schemes.

**Security Scheme Definition**:

```yaml
BasicAuth:
  type: http
  scheme: basic
  description: HTTP Basic Authentication for Redfish API
```

**Endpoint-Level Security**:

- **Public Endpoints**: Service root (`/redfish/v1/`) and metadata (`/redfish/v1/$metadata`) - No authentication required (DMTF compliance)
- **Protected Endpoints**: All other `/redfish/v1/*` resources - Basic Auth required

**Design Rationale**: This approach ensures DMTF Redfish specification compliance where the service root must be publicly accessible for service discovery.

### 2. Redfish OpenAPI HTTP Basic Authentication Implementation Workflow

 ```mermaid
graph LR
    A[Redfish OpenAPI<br/>Schemas] --> B[Schema Merge<br/>Process]
    B --> C[Security<br/>Injection]
    C --> D[Code<br/>Generation]
    D --> E[Auth-Ready<br/>Server]
```

**Workflow Steps**:

1. **Schema Consolidation**: Multiple Redfish OpenAPI YAML files are merged into a unified specification
2. **Security Enhancement**: BasicAuth security scheme is injected into the OpenAPI specification
   - Adds BasicAuth definition to security schemes
   - Applies security requirements to protected endpoints
   - Marks public endpoints with no authentication
3. **Code Generation**: Authentication-aware server code is generated from the enhanced specification

### 3. Redfish HTTP Basic Authentication Integration Points

```mermaid
graph TD
    A[DMT Console Redfish Module Initialization] --> C[HTTP Basic Auth Middleware<br/>Registration]
    C --> D{Endpoint<br/>Classification}
    D -->|Public| E[Direct Access<br/>No Auth]
    D -->|Protected| F[BasicAuth<br/>Middleware]

    F --> G{Validation}
    G -->|Valid| H[Process Request]
    G -->|Invalid| I[401 Unauthorized]
```

- **Component-Level Integration**: Authentication middleware is registered at the Redfish Component level, not globally
- **Route-Specific Application**: Middleware is selectively applied based on endpoint classification
- **Isolation Principle**: Redfish authentication remains independent from other DMT Console services

**Key Design Benefit**: This ensures Redfish endpoints use Basic Authentication while other services can use different authentication mechanisms (e.g., JWT) without cross-contamination.

### 4. Configuration Structure

Redfish HTTP Basic Authentication Credentials use the existing DMT Console Configurations

```yaml
auth:
  disabled: "false/true"
  adminUsername: <DMT Console Admin Username>
  adminPassword: <DMT Console Admin Password>

```

### 5. Authentication Sequence Flow

**Complete Authentication Flow**:

```mermaid
sequenceDiagram
    participant Client as Redfish Client
    participant Auth as Auth Middleware
    participant Service as Redfish Service

    Note over Client,Service: Scenario 1: Public Endpoint Access
    Client->>Auth: GET /redfish/v1/<br/>(no credentials)
    Auth->>Auth: Check endpoint classification
    Note over Auth: Public endpoint detected
    Auth->>Service: Forward request
    Service-->>Client: 200 OK<br/>Service Root JSON

    Note over Client,Service: Scenario 2: Protected Endpoint - Valid Credentials
    Client->>Auth: GET /redfish/v1/Systems (Authorization: Basic <credentials>)
    Auth->>Auth: Check endpoint classification
    Note over Auth: Protected endpoint
    Auth->>Auth: Extract & validate credentials (constant-time comparison)
    Note over Auth: Credentials valid
    Auth->>Service: Forward request
    Service-->>Client: 200 OK Systems Collection JSON

    Note over Client,Service: Scenario 3: Protected Endpoint - Invalid Credentials
    Client->>Auth: GET /redfish/v1/Systems<br/>(Authorization: Basic <invalid>)
    Auth->>Auth: Check endpoint classification
    Note over Auth: Protected endpoint
    Auth->>Auth: Extract & validate credentials
    Note over Auth: Credentials invalid
    Auth-->>Client: 401 Unauthorized DMTF Error Format
```

**Flow Characteristics**:

- **Public Endpoint Handling**: Service root and metadata are immediately accessible without authentication
- **Protected Endpoint Handling**: All other endpoints require valid Basic Auth credentials
- **Security Validation**: Constant-time comparison prevents timing attacks
- **DMTF Compliance**: Error responses follow Redfish specification format

## 3. Future Support

**Planned Enhancements**:

1. The JWT Based Authentication supported by DMT Console to be made available through the Redfish Sessions and Redfish Account Service
2. The Authorization Support through Redfish

### 1. Overview of DMT Support for JWT

The DMT Console implements a unified, simple authentication architecture using configuration-based credentials and JWT tokens for all client types as shown below:

```text
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Browsers  │    │   API Clients   │    │ Other  Clients  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │ JWT Token (Authorization: Bearer)
                                 ▼
               ┌─────────────────────────────────────┐
               │         Authentication Layer        │
               │    ┌───────────────────────────┐    │
               │    │      JWT Validator        │    │
               │    │   (config.yml creds)      │    │
               │    └───────────────────────────┘    │
               └─────────────────────────────────────┘
                                 │
                                 ▼
               ┌─────────────────────────────────────────────┐
               │         Protected Resources                 │
               │  • Web UI          • Redfish APIs(future)   │
               │  • REST APIs       • Device Mgmt            │
               └─────────────────────────────────────────────┘
```

### 2. Current Login Flow (Configuration-Based Authentication)

```mermaid
sequenceDiagram
    participant Client as Web/API Client
    participant Gateway as Auth Gateway
    participant Config as Configuration
    participant JWT as JWT Service
    participant Protected as Protected Resource

    Client->>Gateway: 1. POST /api/v1/authorize {username, password}
    Gateway->>Config: 2. Check adminUsername/adminPassword
    Config-->>Gateway: 3. Credentials validated
    Gateway->>JWT: 4. Generate JWT token
    JWT-->>Gateway: 5. Signed JWT token
    Gateway-->>Client: 6. 200 OK {token: "eyJhbGc..."}

    Note over Client,Gateway: Subsequent authenticated requests
    Client->>Gateway: 7. GET /api/v1/devices (Authorization: Bearer eyJhbGc...)
    Gateway->>JWT: 8. Validate JWT token
    JWT-->>Gateway: 9. Token valid
    Gateway->>Protected: 10. Forward request
    Protected-->>Gateway: 11. Response
    Gateway-->>Client: 12. 200 OK {response}
```

**Current Implementation Notes:**

- No user database table exists
- Single admin user from configuration: `auth.adminUserName` and `auth.adminPassword`
- Same JWT token used for both web UI and API access
- No session management - stateless JWT only