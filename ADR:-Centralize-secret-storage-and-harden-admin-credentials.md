# ADR: Centralize secret storage and harden admin credentials

Date: 2026-07-24

Related issue: https://github.com/device-management-toolkit/console/issues/1067

## Status: Proposed

## Business Implications

High. This decision provides a supported, safer non-OAuth2 credential workflow, reduces plaintext credential exposure, and prevents a shared or predefined JWT signing key from being deployed accidentally.

## Context

Issue #1067 requires secure credential storage and a customer-usable workflow for Console deployments that do not use OAuth2. Before this change, standalone deployments can rely on plaintext admin values in configuration, and credential handling is split across startup and login paths.

Key problems:

* plaintext credentials can remain in `config.yml`
* no first-class workflow exists to add, remove, inspect, or change the standalone administrator credentials
* secret logic is not centralized
* a predefined JWT key is unsafe, and JWT-key lifecycle differs between a single instance and replicated deployments

This ADR separates the work into three phases so the CLI workflow can ship before the user-interface and federation work. It is a target design: the current Console code already uses `github.com/zalando/go-keyring` for the local encryption key with service name `device-management-toolkit`; the `dmt-console` admin-secret store and the new CLI options described below extend that pattern.

## Decision

### Authentication mode selection

OAuth2/OIDC takes precedence in every deployment topology, including standalone. When `AUTH_CLIENT_ID` is non-empty, Console uses the OAuth2/OIDC path and does not load or use standalone admin credentials from the keyring, `.env`, environment, `config.yml`, or first-run enrollment flow. This makes an OAuth2 deployment deterministic and prevents a local credential source from silently overriding its configured identity provider.

### Phase 1: CLI enrollment and secure local storage

Phase 1 applies only when `AUTH_CLIENT_ID` is empty. For that standalone local-authentication mode, `console run` prompts on an interactive terminal for an administrator login ID and password when no standalone credential is available. It must not echo the password. Automated deployments provide credentials through the documented source hierarchy or create them before starting Console.

Supported commands:

* `console run` - initialize an administrator interactively when standalone credentials are absent
* `console --add-admin` - add or replace the standalone administrator login ID and password
* `console --remove-admin` - remove the stored standalone administrator credentials after confirmation
* `console --change-admin-password` - replace the administrator password after identity/authorization checks appropriate to the CLI context
* `console --show-admin` - show the login ID only; never show a password or password hash

Admin credentials use a dedicated keyring service name, `dmt-console`. The password is stored only as a bcrypt hash; the username and hash are separate named keyring entries. The existing encryption-key service (`device-management-toolkit`) remains unchanged and is not reused for administrator credentials.

| Operating system | Keyring backend through `github.com/zalando/go-keyring` | Operational consideration |
| --- | --- | --- |
| Windows | Windows Credential Manager | Operators can view or remove entries with Credential Manager. |
| macOS | Keychain | Operators can view or remove entries with Keychain Access. |
| Linux | Secret Service API, typically GNOME Keyring or KWallet | A Secret Service provider and an unlocked user session are required; no file-based keyring fallback is enabled by default. |

The package is cross-platform, but the OS keyring is user and session scoped. It is therefore suitable for an interactive standalone installation, not as the shared source of truth for replicas or headless cloud workloads.

**Diagram: Standalone credential enrollment and migration**

```mermaid
flowchart TD
	A[console run] --> B{AUTH_CLIENT_ID configured}
	B -->|Yes| C[Start OAuth2 OIDC mode]
	B -->|No| D[Read username and password hash from keyring]
	D --> E{Credentials found}
	E -->|Yes| F[Start standalone login]
	E -->|No| G[Prompt for login ID and password]
	G --> H[Create bcrypt password hash]
	H --> I[Store username and hash in dmt-console keyring]
	I --> J{Keyring write succeeded}
	J -->|Yes| K[Scrub admin credentials from config]
	K --> F
	J -->|No| L[Explain unlock or permission remediation]
	L --> M{Plaintext config fallback confirmed}
	M -->|Yes| N[Persist fallback with warning]
	M -->|No| O[Do not persist credentials]
```

For standalone credential resolution, the source priority is:

1. `dmt-console` OS keyring
2. `.env` values
3. environment variables
4. `config.yml`
5. interactive prompt, only on an interactive terminal

After a successful keyring write, Console removes `auth.adminUsername` and `auth.adminPassword` from `config.yml`. `auth.jwtKey` is governed separately by the JWT-key policy below and is not moved to the local admin keyring. Other configuration values, including `auth.clientId`, `auth.issuer`, and UI OAuth settings, are not scrubbed because they are not administrator credentials.

When the keyring is locked, access is denied, or no supported backend is available, Console must report that condition clearly and identify the remediation: unlock the keyring/session, grant the process access, or configure a supported shared secret store for cloud deployments. Console must not silently write plaintext. A plaintext `config.yml` fallback is permitted only after an explicit interactive confirmation and logs a warning on every startup while such values remain. Non-interactive runs fail with an actionable error instead of writing plaintext.

Password hashing is an additional security control beyond the explicit wording of issue #1067. bcrypt protects stored passwords if a keyring export, backup, or configuration fallback is disclosed, since the original password cannot be recovered from the hash. It also supports slow, salted offline-verification resistance. The tradeoffs are that bcrypt hashes cannot be displayed or recovered, verification consumes deliberate CPU time, and a hash does not prevent online guessing; rate limiting and audit logging remain necessary.

**Diagram: Standalone password verification**

```mermaid
flowchart TD
	A[Standalone login submission] --> B[Load password hash from runtime credential store]
	B --> C{bcrypt comparison succeeds?}
	C -->|Yes| D[Issue authenticated session]
	C -->|No| E[Reject login and record failed attempt]
	F[Plaintext password] --> G[bcrypt hash during add or change]
	G --> H[Persist hash only]
```

### JWT signing-key policy

Console must never ship or accept a known, predefined `AUTH_JWT_KEY` such as a sample/default value. `IN_DOCKER_RUN` is a proposed explicit deployment-mode environment variable passed by Docker Compose or other deployment tooling. It distinguishes a local standalone process from a managed deployment; it must not itself contain a secret and must not be used as a security boundary.

* Standalone (`IN_DOCKER_RUN` unset or false): generate a new cryptographically random JWT signing key in memory at each Console start. All sessions are invalidated on restart. The key is never written to `config.yml`, the OS keyring, logs, or environment.
* Docker Compose (`IN_DOCKER_RUN=true`): a one-time pre-init job generates a random key when absent and stores it in a restricted persistent secret file or Docker secret. Console and Kong receive the same key through their runtime secret mounts. Recreating a Console container does not invalidate sessions while the secret persists.
* Kubernetes/cloud/enterprise (`IN_DOCKER_RUN=true` plus the platform deployment configuration): use a Kubernetes `Secret` created or rotated by a well-defined initialization mechanism, such as a Helm hook/job or an external-secret controller. Mount or inject the identical key into every Console replica and Kong. Do not generate keys independently in application pods.

**Diagram: JWT key lifecycle by deployment topology**

```mermaid
flowchart TD
	A[Deployment starts] --> B{Standalone?}
	B -->|Yes| C[Generate random JWT key in memory]
	C --> D[Start one Console instance]
	B -->|No| E{Docker Compose?}
	E -->|Yes| F[Pre-init creates random key once]
	F --> G[Persist as restricted Compose secret]
	G --> H[Mount same key in Console and Kong]
	E -->|No| I[Kubernetes or cloud]
	I --> J[Helm init job or external-secret controller]
	J --> K[Create or rotate Kubernetes Secret]
	K --> L[Inject same key into all replicas and Kong]
```

**Diagram: Shared JWT key distribution and validation**

```mermaid
sequenceDiagram
	autonumber
	participant Init as Compose pre-init / K8s init job
	participant Secret as Secret storage
	participant Console as Console replicas
	participant Kong as Kong
	participant User

	Init->>Secret: Read JWT key
	alt Key absent
		Init->>Init: Generate cryptographically random key
		Init->>Secret: Store with restricted access
	end
	Secret-->>Console: Inject same JWT key
	Secret-->>Kong: Inject same JWT key
	User->>Console: Authenticate
	Console->>Console: Sign JWT
	User->>Kong: Call protected API with JWT
	Kong->>Kong: Validate with same JWT key
```

Key rotation must be an explicit maintenance operation. For the initial implementation, rotating the shared key invalidates active sessions and rolls Console and Kong together. A later enhancement can support overlapping key IDs to permit gradual rotation.

### Phase 2: first-login and password-management UI

Phase 2 adds a web UI for standalone deployments. It follows the first-run pattern used by Nginx Proxy Manager: when no standalone administrator exists, Console exposes only a setup route and requires the user to create the first administrator. The setup route is disabled permanently after successful enrollment.

The UI provides password change, password reset, and account deletion. A password reset can use the current password from an authenticated session instead of an OTP. A reset or account deletion is authorized only after one of these verification methods succeeds:

* a short-lived, single-use, rate-limited OTP delivered to the registered email address or mobile number
* the current password from an authenticated session
* controlled redeployment recovery when neither the registered contact method nor the current password is available

OTP values are stored only as hashes. Email/SMS configuration and delivery failures must be handled before the OTP route is enabled. Redeployment recovery is a break-glass operator procedure that replaces the local administrator credentials during deployment; it is not an unauthenticated web-UI action. The UI must require explicit confirmation before deletion and must prevent deletion of the final administrator account unless the operator uses the redeployment recovery procedure.

**Diagram: First administrator setup**

```mermaid
sequenceDiagram
	autonumber
	actor User
	participant UI as Console Web UI
	participant API as Console API
	participant Store as Credential store

	User->>UI: Open Console
	UI->>API: Check standalone enrollment state
	API-->>UI: Setup-only state
	User->>UI: Create login ID and password
	UI->>API: Submit first administrator
	API->>Store: Store login ID and bcrypt hash
	API-->>UI: Disable setup route and sign in
```

**Diagram: Password reset authorization**

```mermaid
flowchart TD
	A[User requests password reset] --> B{Current password verified}
	B -->|Yes| E[Set new password]
	B -->|No| C{Email or mobile OTP verified}
	C -->|Yes| E
	C -->|No| D[Use controlled redeployment recovery]
	D --> F[Replace local administrator credentials]
	E --> G[Store new bcrypt password hash]
```

**Diagram: Account deletion authorization**

```mermaid
flowchart TD
	A[User requests account deletion] --> B{Current password verified}
	B -->|Yes| E[Confirm deletion and remove account]
	B -->|No| C{Email or mobile OTP verified}
	C -->|Yes| E
	C -->|No| D[Use controlled redeployment recovery]
	D --> F[Replace local administrator credentials]
```

### Phase 3: external identity providers and registration

Phase 3 adds supported OIDC social and enterprise providers, initially Google and Facebook where deployment policy permits, alongside the standard local account flow. This provides single sign-on and lets the identity provider handle recovery for federated users. New registration is explicit and policy-controlled; it does not automatically grant administrator access. Console maps approved identity-provider claims or administrator approvals to Console roles.

**Diagram: Local and external identity provider sign-in**

```mermaid
flowchart LR
	A[User] --> B{Authentication choice}
	B --> C[Local Console account]
	C --> D[Password or OTP recovery]
	B --> E[Google, Facebook, or enterprise OIDC]
	E --> F[Identity provider authentication]
	F --> G[Validate issuer, audience, and claims]
	G --> H[Map approved user to Console role]
	D --> I[Console session]
	H --> I
```

## Consequences

* Console automatically migrates plaintext administrator values from an existing standalone installation to the keyring, then scrubs them from `config.yml` after a successful write. If the keyring is unavailable, plaintext fallback remains only where an operator explicitly accepts its risk.
* Local keyring entries are tied to the OS user/session, so headless and replicated deployments require the deployment platform's shared secret mechanism.
* A standalone restart invalidates sessions by design; shared deployment key rotation invalidates sessions until a future key-ID rotation design is available.
* Password recovery depends on configured email or SMS delivery, abuse controls, and privacy approval. Federated providers also depend on product policy and configured OIDC clients.

## Issue 1067 Coverage

* Requirement 1 (secure storage/retrieval without OAuth2): Phase 1 adds keyring-first standalone credential storage and retrieval.
* Requirement 2 (disable plaintext in config): successful keyring writes scrub `auth.adminUsername` and `auth.adminPassword`; plaintext fallback requires confirmation and warning.
* Requirement 3 (set/update/remove workflow): Phase 1 supplies add, remove, password-change, show-login-ID, and interactive initialization workflows.
* Requirement 4 (supported environments): Phase 1 uses the existing cross-platform `zalando/go-keyring` integration pattern; shared deployments use their deployment platform's secret store.

## Alternatives Considered

### Keep plaintext admin credentials in config only

Rejected because it keeps passwords on disk in clear text and spreads secret handling across startup and login code.

### Prompt for credentials on every run

Rejected because it makes normal startup and automation unnecessarily cumbersome.

### Manage administrator credentials only with native OS utilities

Rejected as the primary workflow. Windows Credential Manager and macOS Keychain Access remain useful for inspection, recovery, and removal, but they do not give Console a portable first-run flow, consistent validation, config scrubbing, or a usable headless/cloud workflow. Console CLI/UI workflows own the application behavior; native utilities remain an operator escape hatch.

### Persist a static JWT key in source, a sample configuration, or every pod

Rejected because a known key allows token forgery, while a different key per pod breaks session validation across replicas. The selected deployment-specific lifecycle provides either deliberate ephemeral behavior or a single shared secret.

### Move all secrets to an external secret service immediately

Rejected for Phase 1 because the existing keyring integration can deliver the standalone workflow with less change. Remote secret-store support remains the intended path for shared and cloud deployments.
