# ADR: Centralize secret storage and harden admin credentials

Date: 2026-10-12

Related issue: https://github.com/device-management-toolkit/console/issues/1067

## Changes as per discussion closure 28/9/26 -> 5/10/202 (discussion archs + secs)
- KBPDF2 to be used instead of bcrypt
- UI should support to create new credential, credential revocation
- Feture branch to be used for full implementation

## Status: Proposed

## Context

Standalone (non-OAuth2) Console deployments stored the administrator
username, password, and JWT signing key in plaintext in `config.yml` or the
corresponding environment variables, and compared the submitted login
password with a plain `==`. There was no supported workflow to bootstrap
administrator credentials securely, no way to remove plaintext values from
`config.yml`, and secret handling was split across startup and login code.

This ADR covers, for deployments that do not use OAuth2/OIDC:

* first-run administrator credential bootstrap
* secure storage of those credentials in the OS keyring
* password hashing
* migration of any legacy plaintext `config.yml`/environment values
* a credential reset and recovery workflow

OAuth2/OIDC deployments are unaffected: when `AUTH_CLIENT_ID` is configured,
Console never loads or stores standalone admin credentials.

## Decision

### Authentication mode selection

OAuth2/OIDC takes precedence in every deployment topology. When
`AUTH_CLIENT_ID` is non-empty, Console uses the OAuth2/OIDC path and does not
load or use standalone admin credentials from the keyring, `.env`,
environment, or `config.yml`. This keeps an OAuth2 deployment deterministic
and prevents a standalone credential source from silently overriding its
configured identity provider.

### Administrator credential storage

This workflow applies only when `AUTH_CLIENT_ID` is empty. Credentials are
stored in the OS keyring using `github.com/zalando/go-keyring`, under the
dedicated service name `dmt-console`. Console maintains three logical
entries under that service:

* `admin-username`
* `admin-password-hash`
* `jwt-signing-key`

The existing encryption-key service (`device-management-toolkit`) is
unchanged and is not reused for administrator credentials.

The password is hashed with **PBKDF2-HMAC-SHA256** before storage. The
credential provider stores the username, PBKDF2 password hash, and JWT
signing key; it never stores the plaintext password.

PBKDF2-HMAC-SHA256 was chosen instead of bcrypt because this repository has
no existing bcrypt usage, so adopting it here would add a new non-stdlib
cryptographic dependency for a single feature. Go's standard library
provides `crypto/pbkdf2` directly. PBKDF2-HMAC-SHA256 with a modern
iteration count meets the same goal bcrypt would: the original password
cannot be recovered from the stored hash, and verification is deliberately
slow to resist offline guessing.

Hash format, implemented in `pkg/secrets/pbkdf2.go`:

```
$pbkdf2$<iterations>$<hex(salt)>$<hex(hash)>
```

* Algorithm: PBKDF2-HMAC-SHA256.
* Iterations: 600,000 (current OWASP minimum for PBKDF2-HMAC-SHA256).
* Salt: 16 random bytes, unique per hash.
* Hash: 32 bytes.
* Comparison: `crypto/subtle.ConstantTimeCompare`, to avoid leaking timing
  information about how much of the hash matched.

`GeneratePBKDF2Hash`, `VerifyPBKDF2Hash`, and `IsPBKDF2Hash` implement
generation, verification, and format detection.

Parsing rejects any hash whose iteration count falls outside
`[600,000, 10,000,000]`, not just `<= 0`:

* **Floor:** without it, a forged or corrupted hash with a low iteration
  count would be accepted and verified far more cheaply than the configured
  work factor intends.
* **Ceiling:** without it, an attacker-influenced value could force an
  arbitrarily expensive PBKDF2 computation on every login attempt — a
  CPU-exhaustion vector.

The OS keyring is user and session scoped:

| Operating system | Keyring backend through `github.com/zalando/go-keyring` |
| --- | --- |
| Windows | Windows Credential Manager |
| macOS | Keychain |
| Linux | Secret Service API, typically GNOME Keyring or KWallet |

### Delivery phases

**Phase 1 - Initial backend (implemented):** secure credential storage,
PBKDF2 generation and verification, legacy migration, standalone login
verification, CLI bootstrap, and `console -clean` recovery. This phase
provides the backend foundation without browser-based credential screens.

**Phase 2 - UI workflows (planned):** first-run credential setup, regular
standalone sign-in, and authenticated password change in the Console UI.
These workflows use the Phase 1 keyring and PBKDF2 backend. For UI-based
setup, the Phase 2 flow replaces the CLI credential display; only one
first-run bootstrap path may be active, and setup must be available only
when all required keyring entries are absent.

### Phase 1: Initial backend

#### Bootstrap and credential resolution

The backend checks the `dmt-console` keyring for the administrator username,
password hash, and JWT signing key. When all three entries are absent, the
Phase 1 CLI bootstrap generates a username, password, and signing key,
displays the generated values once to the operator, hashes the password with
PBKDF2, and stores the username, hash, and signing key. If only some entries
exist, startup fails with recovery guidance instead of overwriting them.

Legacy credential values are resolved from the keyring, `.env`, environment
variables, and `config.yml`; the migration flow below moves supported
plaintext values into the keyring and scrubs them from `config.yml`.

#### Legacy plaintext migration

When a legacy plaintext administrator password or JWT key is detected in
`config.yml` or environment configuration, Console hashes/stores the values
into the keyring and then scrubs the corresponding fields
(`auth.adminUsername`, `auth.adminPassword`, `auth.jwtKey`) from
`config.yml`. Unrelated configuration fields are never touched. `config.yml`
is scrubbed only after every keystore write succeeds; if any write fails,
Console rolls back the partial keystore writes and leaves `config.yml`
unchanged, reporting the error.

**Diagram: Phase 1 legacy plaintext migration**

```mermaid
flowchart TD
	A[Plaintext admin password or JWT key detected] --> B[Hash password with PBKDF2]
	B --> C[Write username, hash, and JWT key to keystore]
	C --> D{All writes succeeded}
	D -->|Yes| E[Scrub adminUsername, adminPassword, jwtKey from config.yml]
	E --> F[Continue startup]
	D -->|No| G[Roll back partial keystore writes]
	G --> H[Leave config.yml unchanged]
	H --> I[Report error]
```

#### Credential reset and recovery

An operator can stop Console and run `console -clean` to reset local
credential state. After explicit confirmation, the command removes
`admin-username`, `admin-password-hash`, and `jwt-signing-key` from the
`dmt-console` service, verifies all three entries are absent, and exits
without starting Console. An operator may also remove all three entries
manually from the OS keystore while Console is stopped.

If an entry cannot be removed, the command reports the error without
exposing secret values and exits with failure. The operator resolves the
keystore error and reruns `console -clean`. After successful cleanup, the
Phase 1 CLI bootstrap runs on the next start; after Phase 2 UI setup is
implemented, the UI presents its setup flow instead. Sessions signed with
the removed JWT key become invalid. This is the recovery path for forgotten
credentials, not the normal password-change workflow.

**Diagram: Phase 1 credential reset**

```mermaid
flowchart TD
	A[Operator runs console -clean] --> B{Confirm cleanup}
	B -->|No| C[Exit without changes]
	B -->|Yes| D[Remove each dmt-console entry]
	D --> E{All entries verified absent}
	E -->|No| F[Report error without exposing secrets]
	F --> G[Resolve keystore access and rerun clean]
	E -->|Yes| H[Exit successfully]
	H --> I[Next standalone startup]
	I --> J[Run the available first-run bootstrap]
```

#### Keystore failure handling

If the keystore is missing, locked, access is denied, or no supported
backend is available, Console reports an actionable CLI error and does not
fall back to writing or reading plaintext credentials.

#### Backend implementation

* `pkg/secrets/pbkdf2.go` — `GeneratePBKDF2Hash`, `VerifyPBKDF2Hash`,
  `IsPBKDF2Hash`, and `parsePBKDF2Hash` for hash generation, verification,
  format detection, and iteration-bound validation.
* `cmd/app/secret_store.go` — `credentialStore` over
  `security.NewKeyRingStorage("dmt-console")`; CLI bootstrap and `-clean`;
  credential resolution, hash normalization, and rollback on partial
  keyring writes.
* `internal/controller/httpapi/v1/login.go` — `handleBasicAuth` verifies
  submitted passwords against the stored PBKDF2 hash.

**Diagram: Phase 1 backend login verification**

```mermaid
flowchart TD
	A[Login submission] --> B["Load admin-password-hash: $pbkdf2$iterations$salt$hash"]
	B --> C[Parse iterations, salt, and hash]
	C --> D{Valid format and iterations within allowed bounds}
	D -->|No| G[Reject login]
	D -->|Yes| E[Compute PBKDF2 using submitted password and stored salt]
	E --> F{Constant-time comparison succeeds}
	F -->|Yes| H[Issue authenticated session]
	F -->|No| G
```

The salt is embedded as a hex-encoded field in the single
`admin-password-hash` value and is extracted by `parsePBKDF2Hash` during
verification.

### Phase 2: UI workflows

#### First-run standalone setup

When all three required keyring entries are absent, the UI presents a
one-time setup form for the operator to choose a username, password, and
password confirmation. The backend validates the input, hashes the password
with PBKDF2 using a fresh random salt, generates a cryptographically random
JWT signing key, and stores the username, hash, and signing key in the
`dmt-console` keyring. The plaintext password is never stored or logged.

The setup form is enabled only while all required entries are absent. The
backend must atomically claim first-run setup so concurrent requests cannot
create multiple administrators. Setup must be reachable only by the trusted
operator during initialization so an unauthenticated remote user cannot
claim the first administrator account. If the keyring is partial, Console
does not overwrite entries and instead gives recovery guidance. If any
keystore write fails, setup reports failure and does not claim credentials
were created.

**Diagram: Phase 2 first-run setup**

```mermaid
flowchart TD
  A[Console starts with AUTH_CLIENT_ID empty] --> B{Keystore state}
  B -->|All three values present| C[Show sign-in form]
  B -->|Partial values| D[Fail with recovery guidance]
  B -->|All values absent| E[Show one-time setup form]
  E --> F[Enter username, password, and confirmation]
  F --> G{Input valid and setup still unclaimed}
  G -->|No| E
  G -->|Yes| H[Hash password and generate JWT key]
  H --> I[Store username, hash, and JWT key]
  I --> J{All writes succeed}
  J -->|Yes| K[Clear plaintext values and show sign-in]
  J -->|No| L[Report setup failure]
```

#### Subsequent standalone sign-in

After setup, each standalone sign-in requires the operator to enter the
same username and password through the UI. The backend loads the username
and PBKDF2 hash from the keyring, verifies both credentials, and issues a
session only on success. It does not retrieve or display the plaintext
password. Incorrect usernames and passwords receive the same generic
authentication error.

**Diagram: Phase 2 standalone sign-in**

```mermaid
flowchart LR
  A[Enter username and password in UI] --> B[Load username and PBKDF2 hash from keyring]
  B --> C{Username matches and password hash verifies}
  C -->|Yes| D[Issue authenticated session]
  C -->|No| E[Reject with generic authentication error]
```

#### Authenticated password change and revocation

The standalone UI provides a **Change password** link. The form requires
the old password, the new password, and confirmation of the new password.
The backend verifies the old password against the stored PBKDF2 hash before
accepting the change. OAuth2/OIDC deployments do not show this flow; their
identity provider owns password changes.

After validating the new password, the backend generates a PBKDF2 hash with
a fresh random salt and a new JWT signing key. It stores both values in the
`dmt-console` keyring and never logs or persists plaintext password values.
Both keyring writes must succeed; otherwise the backend restores the
previous values and the old password remains valid. On success, the new key
revokes existing sessions and the administrator must sign in again with
the new password. The UI confirms the change without displaying or
returning secrets.

**Diagram: Phase 2 password change**

```mermaid
flowchart TD
  A[Administrator signs in] --> B[Select Change password]
  B --> C[Enter old password, new password, and confirmation]
  C --> D{Old password verifies and new values are valid}
  D -->|No| E[Reject and leave keyring unchanged]
  D -->|Yes| F[Hash new password and generate new JWT key]
  F --> G[Store new hash and JWT key]
  G --> H{Both keyring writes succeed}
  H -->|No| I[Restore old values and report failure]
  H -->|Yes| J[Revoke existing sessions and confirm]
  J --> K[Sign in again with new password]
```

There is no unauthenticated password-reset link. If the administrator has
forgotten the old password, Phase 2 provides no UI recovery flow. Stop
Console and remove all three keyring entries manually or run the Phase 1
`console -clean` command. The next startup runs the available first-run
bootstrap, and sessions signed with the removed JWT key become invalid.

**Diagram: Phase 2 forgotten-password recovery**

```mermaid
flowchart TD
  A[Cannot sign in] --> B[Stop Console]
  B --> C[Delete all three entries manually or run console -clean]
  C --> D{All entries absent}
  D -->|No| E[Resolve keystore issue; do not start with partial credentials]
  D -->|Yes| F[Restart Console]
  F --> G[Run the available first-run bootstrap]
  G --> H[Choose credentials through CLI or Phase 2 UI]
```

## Deferred work

* **Login rate limiting** (failed-attempt tracking, a janitor goroutine,
  reverse-proxy-aware client IP configuration, an OpenAPI 429 response,
  Postman collection updates) — PBKDF2's deliberate per-attempt CPU cost
  motivates adding this, but it is an independent change and is deferred to
  a separate PR.
* **Managed (Docker/Kubernetes) secret-file deployments** — a platform
  secret provider model for non-OAuth2 managed deployments, distinct from
  the local OS keystore described here. Deferred to a separate PR.
* **Phase 2 UI implementation and integration** — the planned standalone
  setup, sign-in, password-change, and forgotten-password workflows are
  specified above, but their UI integration is deferred to a future change.
  `console -clean` or manual removal of all three keystore entries remains
  the Phase 1 recovery path for forgotten credentials.

## Outcome expected

* Phase 2 first-run UI setup will let the operator choose a username and
  password when all required keystore values are absent; Console stores the
  username, PBKDF2 password hash, and generated JWT signing key. A partial
  credential state stops setup without overwriting existing values.
* Phase 2 standalone sign-in will require the operator to enter the same
  username and password in the UI; the backend verifies them against the
  keyring values.
* Console hashes the password with PBKDF2-HMAC-SHA256 and stores the
  username, hash, and JWT signing key in the `dmt-console` keystore;
  plaintext passwords are not retained.
* Phase 2 password change requires the old password. Successful changes
  replace the hash and JWT signing key, invalidating existing sessions.
  Forgotten credentials require deleting all three keyring entries and
  completing first-run setup again.
* The stored hash format is `$pbkdf2$<iterations>$<salt>$<hash>`; any
  tooling or documentation that assumes a different hash format must be
  updated.
* Local keystore entries are tied to the OS user/session and are not a
  shared source of truth across replicas.
* Running `console -clean` while Console is stopped resets all local
  credential entries and causes the next standalone startup to run
  Phase 1 CLI bootstrap or the Phase 2 UI setup when available; sessions
  using the old JWT key become invalid.
* Repeated failed logins are not throttled by Console itself until login
  rate limiting is added in a separate PR.

## Issue 1067 Coverage

1. **Support secure storage and retrieval of Console credentials for
   deployments without OAuth2.** Standalone deployments use the OS
   keystore, storing the username, PBKDF2 password hash, and JWT signing
   key outside `config.yml`. **Addressed.**
2. **Provide a way to disable plaintext storage of sensitive credentials in
   `config/config.yml`.** Migration scrubs the supported fields after
   successful keystore writes. **Addressed.**
3. **Provide a customer-usable workflow for setting, updating, and removing
  stored credentials.** Phase 2 first-run UI setup sets credentials; the
  authenticated password link changes a password when the old password is
  known; deleting all keyring entries (or running `console -clean`)
  recovers forgotten credentials through setup again. The UI workflow is a
  design target and implementation remains future work. **Partially
  addressed.**
4. **Support the deployment environments currently supported by Console.**
   This ADR covers standalone Windows, macOS, and Linux via the OS
   keystore. Managed (Docker/Kubernetes) secret-file deployments are
   deferred to a separate PR. **Partially addressed.**

------
## Ganesh Review Feedback - 10/14/2026

1. **How will existing binary deployments be migrated?**
Will credentials be moved from `config.yml` or the environment into the OS keyring only with the user's consent? Prompting or migrating credentials without the user's prior consent does not feel like the right design. What happens if they decline?

2. **Could the UI setup flow be delivered with the backend changes?** The UI is the primary way customers expect to set up and use Console, so it could let them create their credentials during first-run setup. Credentials should be printed to the CLI only for headless deployments, where no UI is available. Could the UI flow be included with the backend changes rather than deferred to a later phase?

3. **How will standalone Console be supported in Docker Compose?** The ADR says Console will fail to start if the OS keyring is unavailable, while Docker/Kubernetes secret-file support is deferred. Does this mean Docker Compose users will be unable to run Console with standalone authentication under this design? If not, how will Console access and persist their admin credentials? We have a customer using this deployment, and I want to make sure this change does not disrupt them.

4. **In my opinion, the `-clean` option is not needed at this point.** Users can delete credentials directly from the OS secret store. Adding a Console-managed recovery path gives us additional security responsibilities; we can revisit it if customers ask for it.

## Suggestion

One option is to add a configuration setting to enable or disable storing credentials in the OS credential manager, allowing users to keep using the existing config- or environment-based approach when the keyring is unavailable or unsuitable.

## Sudhir Review Feedback - 10/15/2026

1. In addition to Ganesh's feedback, you need to provided additional details on how the first-run standalone setup would work in both headless mode and UI mode of Console. Here's a proposal from me:

### Proposed first-run bootstrap approach

In Console implement a bootstrap service which gets used by both the headless mode and the UI. Access from UI is through setup REST API.

- The UI checks setup status, submits the chosen credentials over HTTPS, then uses Console's existing sign-in flow;
- The headless mode setup calls the same service directly without sending passwords over HTTP or echoing them.
- Only the console backend can accesses the credential provider.
- Serialize setup across processes, recheck the credential state under the lock, and report success only after durable storage; provider errors must not trigger a plaintext fallback.
- Specify the setup API in OpenAPI.

> Note : **Initial setup should be local-only:** expose its REST endpoint only on a loopback listener, not via the public listener or reverse proxy.

A proposed refinement, not a change to the current PBKDF2, JWT, or CLI decisions : Consider a single versioned record for both username + password to avoid partial writes.

To summarize
**Before local initialization**

- Local browser: setup form is available to an authorized operator i.e on local host.
- Remote browser: cannot connect through the default loopback-only listener. If a network-accessible HTTPS listener is explicitly enabled, remote setup requests return `403 SETUP_LOCAL_ONLY`; the proxy must not forward them to the loopback setup listener.
- Host-local CLI: initialization remains supported.

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Local UI
    participant API as Loopback setup API
    participant CLI as Headless CLI
    participant Service as Bootstrap service
    participant Store as Credential provider
    alt Local UI
        Operator->>UI: Enter credentials and bootstrap proof
        UI->>API: POST setup (loopback only)
        API->>Service: Initialize
    else Headless CLI
        Operator->>CLI: Enter credentials
        CLI->>Service: Initialize directly
    end
    Service->>Service: Authorize, lock, recheck setup state
    Service->>Store: Store PBKDF2 hash and signing key
    Store-->>Service: Success or error
    alt Local UI
        Service-->>API: Result
        API-->>UI: Success or failure (no secrets)
    else Headless CLI
        Service-->>CLI: Success or failure (no secrets)
    end
```

**After local initialization**

- Local browser: sign-in page replaces setup.
- Remote browser: sign-in is available only if remote administration is explicitly enabled over HTTPS.
- Setup: disabled while credentials exist; subsequent local initialization attempts return `409 SETUP_ALREADY_COMPLETED` (remote attempts remain `403 SETUP_LOCAL_ONLY`). An explicit, authorized credential reset is the only path back to first-run setup.

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Browser
    participant API as Console API
    participant Store as Credential provider
    Operator->>UI: Open Console after initialization
    alt Remote browser with default loopback-only listener
        UI-xAPI: Cannot connect
    else Local browser or remote administration enabled over HTTPS
        UI->>API: GET setup status
        API->>Store: Check credential state
        Store-->>API: Credentials present
        API-->>UI: Initialized, show sign-in, not setup
        Operator->>UI: Enter username and password
        UI->>API: POST /api/v1/authorize
        API->>Store: Verify username and PBKDF2 hash
        alt Valid credentials
            API-->>UI: Authenticated session
        else Invalid credentials
            API-->>UI: 401 Invalid credentials
        end
        opt Another initialization attempt
            alt Local request
                UI->>API: POST setup
                API-->>UI: 409 SETUP_ALREADY_COMPLETED
            else Remote request
                UI->>API: POST setup (network-accessible listener)
                API-->>UI: 403 SETUP_LOCAL_ONLY
            end
        end
    end
```
