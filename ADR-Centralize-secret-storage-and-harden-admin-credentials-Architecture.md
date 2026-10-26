# Architecture: Centralize secret storage and harden admin credentials

**Related ADR:** [ADR-Centralize-secret-storage-and-harden-admin-credentials.md](ADR-Centralize-secret-storage-and-harden-admin-credentials.md)

**Date:** 2026-10-12

**Related issue:** https://github.com/device-management-toolkit/console/issues/1067

This document specifies the detailed architecture, implementation, and deployment
guidance for the decisions made in the ADR. See the ADR for the high-level
rationale and decision summary.

## Administrator credential storage: detailed specification

### OS keyring service name and entries

Credentials are stored under the dedicated service name `dmt-console` with two
logical entries:

* `admin-username` — the plaintext username (not sensitive in the same way as
  the password; however, it is part of the credential set and subject to the
  same keyring access controls).
* `admin-password-hash` — the PBKDF2 hash in the format specified below.

The existing encryption-key service (`device-management-toolkit`) is unchanged
and is not reused for administrator credentials.

### PBKDF2-HMAC-SHA256 hash format and bounds

**Hash format**, implemented in `pkg/secrets/pbkdf2.go`:

```
$pbkdf2$<iterations>$<hex(salt)>$<hex(hash)>
```

**Field specifications:**

* **Algorithm:** PBKDF2-HMAC-SHA256.
* **Iterations:** 600,000 (current OWASP minimum for PBKDF2-HMAC-SHA256).
* **Salt:** 16 random bytes, unique per hash, hex-encoded.
* **Hash:** 32 bytes (256 bits), hex-encoded.
* **Comparison:** `crypto/subtle.ConstantTimeCompare` during verification to
  avoid leaking timing information about how much of the hash matched.

**Iteration count bounds validation:**

Parsing rejects any hash whose iteration count falls outside `[600,000, 10,000,000]`:

* **Floor:** Without it, a forged or corrupted hash with a low iteration count
  would be accepted and verified far more cheaply than the configured work
  factor intends, weakening security.
* **Ceiling:** Without it, an attacker-influenced value could force an
  arbitrarily expensive PBKDF2 computation on every login attempt — a
  CPU-exhaustion vector.

**Functions**, implemented in `pkg/secrets/pbkdf2.go`:

* `GeneratePBKDF2Hash(password string) (string, error)` — generate a new hash
  from a plaintext password.
* `VerifyPBKDF2Hash(password, hash string) bool` — verify a submitted password
  against a stored hash.
* `IsPBKDF2Hash(hash string) bool` — detect whether a value is in PBKDF2 format.
* `parsePBKDF2Hash(hash string) (iterations, salt, hash []byte, error)` —
  internal parser with bounds validation.

## Phase 1: Initial backend

Phase 1 provides the backend foundation without browser-based credential screens.
Operator uses the CLI for first-run bootstrap and password recovery. The
keyring and PBKDF2 backend are shared with Phase 2 (UI workflows).

### Phase 1 first-run setup: CLI input

Phase 1 provides a temporary, simple CLI-based first-run setup until Phase 2 UI
is implemented. The operator enters credentials interactively via the CLI.

#### Startup credential resolution

On startup, the backend checks the `dmt-console` keyring for both entries.

**Case 1: Both entries are absent (fresh deployment)**

The CLI bootstrap prompts the operator to enter credentials:

1. **Username prompt:** "Enter administrator username:" (with validation for
   allowed characters, length constraints)
2. **Password prompt:** "Enter password:" (with password masking/hidden input)
3. **Password confirmation prompt:** "Confirm password:" (with password masking)

Console validates the input:
- Username: non-empty, valid characters
- Password: meets minimum length requirement (e.g., 8+ characters)
- Password confirmation matches the entered password

Then Console:
1. Hashes the password with PBKDF2.
2. Stores the username and hash in the keyring.
3. Begins serving requests and is ready for login.

**Case 2: Both entries are present (already initialized)**

Bootstrap loads them from the keyring and proceeds to login verification.

**Case 3: Only some entries are present (partial/corrupted state)**

Startup fails with recovery guidance instead of overwriting them. The operator
must resolve the partial keyring state (e.g., via manual OS keyring deletion)
before restarting.

#### Legacy credentials resolution

Legacy credential values are resolved from (in order): keyring, `.env` file,
environment variables, `config.yml`. See "Legacy plaintext migration" below.

### Legacy plaintext migration

When a legacy plaintext administrator password or JWT key is detected in
`config.yml` or environment configuration (and `AUTH_SECRET_BACKEND` is
`keyring`), Console does not migrate it automatically.

**Interactive/TTY startup:**
Console prints what was detected and what will change, and requires an explicit
`y/N` confirmation before migrating. Only on confirmation does Console:
1. Hash the password with PBKDF2 (with a fresh random salt).
2. Write username and hash to the keyring.
3. Scrub the corresponding fields (`auth.adminUsername`, `auth.adminPassword`)
   from `config.yml`.

Declining the prompt leaves `config.yml` and the keyring untouched; Console does
not start standalone auth from a half-migrated state.

**Unattended/service-managed startup (no TTY):**
Console does not prompt and does not migrate silently. Startup fails with
guidance to either:
- Run Console interactively once to confirm migration interactively, or
- Pass an explicit `-confirm-legacy-migration` flag (the non-interactive
  equivalent of the same confirmation).

**Rollback on partial failure:**
`config.yml` is scrubbed only after every keystore write succeeds. If any
keystore write fails, Console rolls back the partial keystore writes and leaves
`config.yml` unchanged, reporting the error. Unrelated configuration fields are
never touched.

**Migration flow diagram:**

```mermaid
flowchart TD
	A[Plaintext admin password detected] --> B{Confirmed interactively or via -confirm-legacy-migration}
	B -->|No / non-TTY without flag| Z[Fail startup with migration guidance]
	B -->|Yes| C[Hash password with PBKDF2]
	C --> D[Write username and hash to keystore]
	D --> E{All writes succeeded}
	E -->|Yes| F[Scrub adminUsername, adminPassword from config.yml]
	F --> G[Continue startup]
	E -->|No| H[Roll back partial keystore writes]
	H --> I[Leave config.yml unchanged]
	I --> J[Report error]
```

### Credential reset and recovery

To reset credentials and re-run first-run bootstrap, an operator must stop
Console and manually delete both keyring entries from the OS keystore.

**Manual deletion process:**

1. Stop Console.
2. Use OS-native tools to remove both `admin-username` and `admin-password-hash`
   entries from the `dmt-console` keyring:
   - **Windows:** Credential Manager (`Control Panel > User Accounts > Credential
     Manager > Manage Windows Credentials` or `cmdkey /delete:dmt-console`)
   - **macOS:** Keychain Access (search for `dmt-console` and delete entries)
   - **Linux:** Secret Service tool (e.g., `secret-tool search service dmt-console`
     and delete manually, or use your desktop keyring manager)
3. Verify both entries are actually deleted.
4. Restart Console; the Phase 1 CLI bootstrap runs on the next start.
5. After Phase 2 UI is implemented, the operator can use authenticated credential
   reset from within the UI instead of manual keyring deletion.

This is the recovery path for forgotten credentials or credential resets, not the
normal password-change workflow.

**Reset flow diagram:**

```mermaid
flowchart TD
	A[Operator manually deletes keyring entries] --> B{Both entries verified absent}
	B -->|No| C[Retry or use OS keyring tools]
	C --> B
	B -->|Yes| D[Restart Console]
	D --> E[Run the available first-run bootstrap]
```

### Keystore failure handling

When `AUTH_SECRET_BACKEND=keyring` (the default) and the keystore is missing,
locked, access is denied, or no supported backend is available, Console reports
an actionable CLI error and does not fall back to writing or reading plaintext
credentials.

Operators on platforms without a usable OS keyring (for example Docker Compose)
must explicitly opt into `AUTH_SECRET_BACKEND=config` rather than relying on an
implicit fallback. See "Secret backend selection" in the ADR.

### Backend implementation files

* **`pkg/secrets/pbkdf2.go`** — `GeneratePBKDF2Hash`, `VerifyPBKDF2Hash`,
  `IsPBKDF2Hash`, and `parsePBKDF2Hash` for hash generation, verification,
  format detection, and iteration-bound validation.
* **`cmd/app/secret_store.go`** — `credentialStore` interface over
  `security.NewKeyRingStorage("dmt-console")`; CLI bootstrap, credential
  resolution, hash normalization, and rollback on partial keyring writes.
* **`internal/controller/httpapi/v1/login.go`** — `handleBasicAuth` verifies
  submitted passwords against the stored PBKDF2 hash.

### Phase 1 standalone login verification

**Login flow diagram:**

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

**Implementation notes:**
- The salt is embedded as a hex-encoded field in the single `admin-password-hash`
  value and is extracted by `parsePBKDF2Hash` during verification.
- `handleBasicAuth` receives the plaintext submitted password, extracts the salt
  from the stored hash, recomputes the PBKDF2 hash with the same iterations and
  salt, and compares using `crypto/subtle.ConstantTimeCompare`.
- The plaintext submitted password is never logged or stored.

## Phase 2: UI workflows

Phase 2 adds browser-based credential management: first-run setup form, 
standalone sign-in form, and authenticated password-change form. All workflows 
use the Phase 1 keyring and PBKDF2 backend.

### Phase 2 first-run setup: unified bootstrap service

In Phase 2, first-run setup is upgraded from Phase 1's simple CLI generation to a
**single bootstrap service** shared by both the headless CLI and the
browser-based UI, rather than as two independent code paths. Phase 1 CLI
continues to work alongside the Phase 2 bootstrap service.

**Architecture:**

* **UI workflow:** The UI checks setup status via a REST endpoint, submits the
  chosen username/password over HTTPS to a setup API, and then uses Console's
  existing sign-in flow to establish a session. The UI never talks to the
  credential provider directly.
* **CLI workflow (Phase 1):** Headless/CLI setup calls the bootstrap service
  in-process, without sending the password over HTTP or echoing it to the
  terminal/logs.
* **Single implementation:** Only the Console backend process can reach the
  credential provider. The setup REST API is a thin wrapper around the same
  bootstrap service the CLI uses, not a second implementation.
* **Serialization:** The bootstrap service serializes setup across processes: it
  acquires a lock, rechecks keyring state under that lock (to prevent races),
  and reports success only after the write is durable. Credential-provider
  errors are surfaced as setup failures; there is no plaintext fallback.
* **OpenAPI:** The setup API is specified in OpenAPI.
* **Storage:** Username and password hash are written to the keyring; no other
  credentials (e.g., signing keys) are stored here.

**Security property: loopback-only during initialization:**

The setup REST endpoint is exposed **only on a loopback listener** (`127.0.0.1`,
`::1`), never on the public listener or through a reverse proxy. This prevents
an unauthenticated remote user from claiming the first administrator account via
network access.

**Storage refinement (implementation detail for Phase 2):**

As a proposed refinement, the username and password hash can be written as a 
single versioned record instead of two independent keyring entries, to avoid a 
partial-write state between them. This is an open implementation detail to 
validate during Phase 2, not a storage-format decision made by this ADR. The 
current design stores them as separate entries; Phase 2 implementation may 
consolidate them.

#### Bootstrap service: before local initialization

**State:** Keyring entries for username and password hash are both absent.
The system is waiting for credential provisioning.

**Local browser (via loopback):**
- Setup form is available to an operator connecting via `localhost` or `127.0.0.1`.
- Operator enters username, password, and password confirmation.
- Form is submitted to the loopback setup API endpoint.

**Remote browser (via public network):**
- Cannot reach the default loopback-only listener.
- If a network-accessible HTTPS listener is explicitly enabled (non-default),
  remote setup requests receive `403 SETUP_LOCAL_ONLY`.
- The reverse proxy must not forward requests to the loopback setup listener.

**Host-local CLI (Phase 1 or Phase 2 headless mode):**
- Initialization remains supported as in Phase 1.
- Operator provides credentials via CLI prompt.

**Sequence diagram: before local initialization**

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
    Service->>Store: Store username and PBKDF2 hash
    Store-->>Service: Success or error
    alt Local UI
        Service-->>API: Result
        API-->>UI: Success or failure (no secrets)
    else Headless CLI
        Service-->>CLI: Success or failure (no secrets)
    end
```

#### Bootstrap service: after local initialization

**State:** Keyring entries for username and password hash are both present.
The system is initialized and ready for sign-in.

**Local browser (via loopback):**
- The sign-in page replaces setup.
- Operator enters the username and password that were provisioned during setup.

**Remote browser (via public network):**
- Sign-in is available only if remote administration is explicitly enabled over
  HTTPS (non-default configuration).

**Setup is disabled:**
- Subsequent local initialization attempts (same local browser) receive
  `409 SETUP_ALREADY_COMPLETED`.
- Subsequent remote initialization attempts receive `403 SETUP_LOCAL_ONLY`
  (regardless of whether setup is complete).
- An explicit, authorized credential reset via Phase 2 UI, or manual keyring
  removal) is the only path back to first-run setup.

**Sequence diagram: after local initialization**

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

**Partial keyring state handling:**
If the keyring is partial (only one of the two entries present), Console does
not overwrite entries and instead gives recovery guidance, consistent with Phase
1 bootstrap behavior.

### Subsequent standalone sign-in

After setup, each standalone sign-in requires the operator to enter the username
and password through the UI (Phase 2).

**Sign-in flow:**
1. Operator enters username and password in the UI.
2. Backend loads the username and PBKDF2 hash from the keyring.
3. Backend verifies both: username match and PBKDF2 hash verification.
4. On success: issue authenticated session.
5. On failure: reject with generic "Invalid credentials" error (no distinction
   between username and password mismatches).
6. Plaintext password is never retrieved or displayed.

**Sign-in diagram:**

```mermaid
flowchart LR
  A[Enter username and password in UI] --> B[Load username and PBKDF2 hash from keyring]
  B --> C{Username matches and password hash verifies}
  C -->|Yes| D[Issue authenticated session]
  C -->|No| E[Reject with generic authentication error]
```

### Authenticated password change and revocation

The standalone UI provides a **Change password** link (Phase 2 feature).

**Flow:**
1. Operator (already authenticated) selects **Change password**.
2. Form requires: old password, new password, new password confirmation.
3. Backend verifies the old password against the stored PBKDF2 hash.
4. If old password is invalid, reject and leave keyring unchanged.
5. If old password is valid, generate a new PBKDF2 hash with a fresh random
   salt.
6. Attempt to write the new hash to the keyring.
7. If the write fails, rollback (restore old hash) and report failure.
8. If the write succeeds:
   - Operator must sign in again with the new password.
   - UI confirms the change without displaying or returning secrets.

**Password change diagram:**

```mermaid
flowchart TD
  A[Administrator signs in] --> B[Select Change password]
  B --> C[Enter old password, new password, and confirmation]
  C --> D{Old password verifies and new values are valid}
  D -->|No| E[Reject and leave keyring unchanged]
  D -->|Yes| F[Hash new password with fresh salt]
  F --> G[Store new hash to keyring]
  G --> H{Keyring write succeeds}
  H -->|No| I[Restore old hash and report failure]
  H -->|Yes| J[Confirm change]
  J --> K[Sign in again with new password]
```

**OAuth2/OIDC note:** OAuth2/OIDC deployments do not show this flow; their
identity provider owns password changes.

### Forgotten password recovery

There is no unauthenticated password-reset link. If the administrator has
forgotten the old password, Phase 2 provides no UI recovery flow.

**Recovery path:**
1. Stop Console.
2. Delete both keyring entries manually using OS keyring tools (see credential
   reset section above for OS-specific instructions).
3. Verify both entries are actually absent.
4. Restart Console.
5. Run the available first-run bootstrap (CLI in Phase 1, UI or CLI in Phase 2).
6. Choose credentials.

**Forgotten password recovery diagram:**

```mermaid
flowchart TD
  A[Cannot sign in] --> B[Stop Console]
  B --> C[Delete both entries manually from OS keyring]
  C --> D{Both entries absent}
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
* **Dedicated managed secret-file provider** — a platform secret provider
  model for non-OAuth2 managed (Docker/Kubernetes) deployments, distinct
  from the local OS keystore described here. `AUTH_SECRET_BACKEND=config`
  (see the ADR) is an interim, explicitly-opt-in bridge so these deployments are
  not broken on upgrade; the dedicated secret-file provider itself is
  deferred to a separate PR.
* **Phase 2 UI implementation and integration** — the planned standalone
  setup, sign-in, password-change, authenticated credential reset, and
  forgotten-password workflows are specified above, but their UI integration is
  deferred to a future change. Manual removal of both keystore entries remains
  the Phase 1 recovery path for forgotten credentials until Phase 2 ships.
