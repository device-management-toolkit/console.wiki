# Architecture: Centralize secret storage and harden admin credentials

**Related ADR:** [[ADR Centralize secret storage and harden admin credentials]]

**Date:** 2026-10-12

**Related issue:** https://github.com/device-management-toolkit/console/issues/1067

This document specifies the detailed architecture, implementation, and deployment
guidance for the decisions made in the ADR. See the ADR for the high-level
rationale and decision summary.

## Administrator credential storage: detailed specification

### OS keyring service name and entries

Credentials are stored under the dedicated service name `dmt-console` with two
logical entries:

* `admin-username` - the plaintext username (not sensitive in the same way as
  the password; however, it is part of the credential set and subject to the
  same keyring access controls).
* `admin-password-hash` - the PBKDF2 hash in the format specified below.

The existing encryption-key service (`device-management-toolkit`) is unchanged
and is not reused for administrator credentials.

### PBKDF2-HMAC-SHA256 hash format and bounds

**Hash format**, implemented in `pkg/secrets/pbkdf2.go`:

```
$pbkdf2-sha256$<iterations>$<base64(salt)>$<base64(hash)>
```

The literal `$pbkdf2-sha256$` prefix identifies the PBKDF2-HMAC-SHA256
variant; it is part of the stored format and must be validated during parsing.

**Field specifications:**

* **Algorithm:** PBKDF2-HMAC-SHA256.
* **Iterations:** 600,000 (current OWASP minimum for PBKDF2-HMAC-SHA256).
* **Salt:** 16 fresh bytes generated with `crypto/rand` for every new password
  hash, Base64-encoded. This applies to initial setup, password changes, and
  setup after recovery, even when the same password is set again. Previously
  stored salts must never be reused for a new hash. Random-generation errors
  abort the operation without replacing existing credentials.
* **Hash:** 32 bytes (256 bits), Base64-encoded.
* **Encoding:** Standard padded Base64 (`encoding/base64.StdEncoding`) for
  both fields. Parsing rejects invalid Base64 and decoded values that do not
  match the required salt and hash lengths.
* **Comparison:** `crypto/subtle.ConstantTimeCompare` during verification to
  avoid leaking timing information about how much of the hash matched.

**Iteration count bounds validation:**

Parsing rejects any hash whose iteration count falls outside `[600,000, 10,000,000]`:

* **Floor:** Without it, a forged or corrupted hash with a low iteration count
  would be accepted and verified far more cheaply than the configured work
  factor intends, weakening security.
* **Ceiling:** Without it, an attacker-influenced value could force an
  arbitrarily expensive PBKDF2 computation on every login attempt - a
  CPU-exhaustion vector.

**Functions**, implemented in `pkg/secrets/pbkdf2.go`:

* `GeneratePBKDF2Hash(password string) (string, error)` - generate a new hash
  from a plaintext password and a fresh `crypto/rand` salt; return an error
  if salt generation fails.
* `VerifyPBKDF2Hash(password, hash string) bool` - verify a submitted password
  against a stored hash.
* `IsPBKDF2Hash(hash string) bool` - detect whether a value uses the
  `$pbkdf2-sha256$` format.
* `parsePBKDF2Hash(hash string) (iterations, salt, hash []byte, error)` -
  internal parser that validates the format prefix, Base64 fields, decoded
  lengths, and iteration bounds.

## Phase 1: Initial backend

Phase 1 provides the backend foundation without browser-based credential screens.
Operator uses the CLI for first-run bootstrap when `AUTH_SECRET_BACKEND=keyring`.
Recovery is manual keyring deletion. The keyring and PBKDF2 backend are shared
with Phase 2 (UI workflows).

### Phase 1 first-run setup: CLI input

Phase 1 provides a temporary, simple CLI-based first-run setup until Phase 2 UI
is implemented. The operator enters credentials interactively via the CLI.

#### Startup credential resolution

On startup with `AUTH_SECRET_BACKEND=keyring`, the backend checks the
`dmt-console` keyring for both entries.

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

### Backend selection and keyring isolation

`AUTH_SECRET_BACKEND=config|keyring` selects where standalone credentials come
from. `config` is the default throughout v1.x; `keyring` is opt-in. The default
changes only in a future major release (see ADR Decisions 4 and 5).

When `AUTH_SECRET_BACKEND=keyring`:

* Console reads credentials from the `dmt-console` keyring only.
* Console does not read, import, or use admin credentials from `config.yml`,
  `.env`, or environment variables, and does not prompt to migrate them.
* Console never modifies or scrubs `config.yml`.
* There is no fallback to `config`, and `config` mode has no fallback to the
  keyring.

Operators who opt into the keyring should remove the old plaintext values from
`config.yml` and the environment themselves after first-run setup.

### Credential reset and recovery

To reset credentials and re-run first-run bootstrap, an operator must stop
Console and manually delete both keyring entries from the OS keystore.

**Manual deletion process:**

1. Stop Console.
2. Use OS-native tools to remove both `admin-username` and `admin-password-hash`
   entries from the `dmt-console` keyring:
   - **Windows:** Credential Manager (`Control Panel > User Accounts > Credential
     Manager > Manage Windows Credentials`; search for `dmt-console`)
   - **macOS:** Keychain Access (search for `dmt-console` and delete entries)
   - **Linux:** Secret Service tool (e.g., `secret-tool search service dmt-console`
     to list, then `secret-tool clear` with the same attributes to delete, or use
     your desktop keyring manager)

   TODO before implementation: confirm the exact entry names `go-keyring`
   creates on each OS (on Windows the target may be `dmt-console:<entry>`) and
   replace the above with verified commands.
3. Verify both entries are actually deleted.
4. Restart Console; the Phase 1 command-line bootstrap runs on the next start (in Phase 2, the
   bootstrap service).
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

When `AUTH_SECRET_BACKEND=keyring` and the keystore is missing,
locked, access is denied, or no supported backend is available, Console reports
an actionable CLI error and does not fall back to writing or reading plaintext
credentials.

Operators on platforms without a usable OS keyring (for example Docker Compose)
keep using `AUTH_SECRET_BACKEND=config`, the v1.x default, and do not rely on an
implicit fallback. See ADR Decision 4.

### Backend implementation files

* **`pkg/secrets/pbkdf2.go`** - `GeneratePBKDF2Hash`, `VerifyPBKDF2Hash`,
  `IsPBKDF2Hash`, and `parsePBKDF2Hash` for hash generation, verification,
  format detection, and iteration-bound validation.
* **`cmd/app/secret_store.go`** - `credentialStore` interface over
  `security.NewKeyRingStorage("dmt-console")`; CLI bootstrap, credential
  resolution, hash normalization, and rollback on partial keyring writes.
* **`internal/controller/httpapi/v1/login.go`** - `handleBasicAuth` verifies
  submitted passwords against the stored PBKDF2 hash.

### Phase 1 standalone login verification

**Login flow diagram:**

```mermaid
flowchart TD
	A[Login submission] --> B["Load admin-password-hash: $pbkdf2-sha256$iterations$salt$hash"]
	B --> C[Parse iterations, salt, and hash]
	C --> D{Valid format and iterations within allowed bounds}
	D -->|No| G[Reject login]
	D -->|Yes| E[Compute PBKDF2 using submitted password and stored salt]
	E --> F{Constant-time comparison succeeds}
	F -->|Yes| H[Issue authenticated session]
	F -->|No| G
```

**Implementation notes:**
- The salt is embedded as a Base64-encoded field in the single `admin-password-hash`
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

In Phase 2, first-run setup is upgraded from Phase 1's command-line input to a
**single bootstrap service** shared by Console in headless mode and Console with
the browser-based UI, rather than as two independent code paths. The Phase 1
command-line prompt for the first-time username and password is **removed** in
Phase 2.

**Architecture:**

* **UI workflow:** When no credentials are present, Console prints the complete
  local setup URI to its CLI, for example
  `https://localhost:<port>/setup#token=<setup-token>`, containing a short-lived,
  single-use token. When opening a browser locally, Console opens this same URI;
  otherwise the operator opens the printed URI. The setup page reads the token
  into memory and immediately removes the fragment using `history.replaceState`.
  The operator enters only the new username, password, and confirmation. The UI
  submits these credentials and the token together in the HTTPS request body.
  The backend validates the token
  and credentials before storing the username and password hash. There is no
  separate token-to-cookie step. On success, the UI shows confirmation, clears
  setup state, and returns to sign-in with the user logged out; no authenticated
  session is issued by setup. On failure, the UI shows an error. The token is
  not written to application logs or included in URL query parameters. The UI never talks to
  the credential provider directly.
* **Headless mode workflow:** Console in headless mode has no UI, so the
  operator, on the Console host, calls the same loopback setup REST API
  directly (for example with `curl`). The request body must come from a file or
  standard input (for example `curl --data @-`), not the command line, so the
  password does not appear in the process list or shell history, and the
  request body is never logged.
* **Single implementation:** Only the Console backend process can reach the
  credential provider. The setup REST API is a thin wrapper around the same
  bootstrap service for both the UI and headless mode, not a second
  implementation.
* **Serialization:** The bootstrap service serializes setup across processes: it
  acquires a lock, rechecks keyring state under that lock (to prevent races),
  and reports success only after the write is durable. Credential-provider
  errors are surfaced as setup failures; there is no plaintext fallback.
* **OpenAPI:** The setup API is specified in OpenAPI.
* **Storage:** Username and password hash are written to the keyring; no other
  credentials (e.g., signing keys) are stored here.
* **Token boundary:** The CLI token authorizes only initial browser setup and
  is invalidated on success or expiration. It is not an authenticated user
  session and does not replace loopback-only exposure. Headless setup continues
  to use the loopback API directly.
* **Setup URI handling:** The token belongs in the URL fragment, not the query
  string, so the initial HTTP request and access logs do not receive it. Keep
  it only in page memory, not browser storage, and clear it after setup or page
  exit. The complete URI is a secret; terminal capture, browser launch arguments,
  history, and extensions remain possible local exposure paths even when the
  fragment is removed promptly.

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
- When credentials are absent, Console prints the full setup URI with the token
  in its fragment and uses that URI when opening the local browser.
- The setup page reads the token into memory and removes the fragment from the
  address bar. No separate token entry is required.
- Operator enters the new username, password, and password confirmation.
- The form submits the credentials and token together to the loopback setup API.
- Success shows confirmation and returns to sign-in with the user logged out.
  Failure shows an error.

**Remote browser (via public network):**
- Cannot reach the default loopback-only listener.
- If a network-accessible HTTPS listener is explicitly enabled (non-default),
  remote setup requests receive `403 SETUP_LOCAL_ONLY`.
- The reverse proxy must not forward requests to the loopback setup listener.

**Console in headless mode (Phase 2):**
- The Phase 1 command-line username/password prompt no longer exists.
- The operator calls the loopback setup REST API from the Console host (for
  example with `curl`), supplying the username and password from a file or
  standard input.

**First-run setup flowchart**

```mermaid
flowchart TD
    A[Credentials are not initialized] --> B{Setup source}
    B -->|Local browser| C[Print full setup URI with token fragment to CLI]
    C --> U[Open URI locally; UI reads token and removes fragment]
    U --> D[Enter new username, password, and confirmation]
    D --> F[Submit credentials and token together]
    F --> G{Token and credentials valid}
    G -->|No| X[Reject setup request]
    G -->|Yes| H[Lock and recheck keyring state]
    B -->|Headless operator| V[POST credentials from file or stdin to loopback API]
    V --> H
    B -->|Remote request| R[Reject with 403 SETUP_LOCAL_ONLY]
    H --> K{Keyring entries both absent}
    K -->|No| L[Reject and provide recovery guidance]
    K -->|Yes| M[Store username and PBKDF2 hash]
    M --> N{Keyring write is durable}
    N -->|No| O[Report setup failure]
    N -->|Yes| P[Invalidate setup token and clear setup state]
    P --> Q[Show success; return to sign-in logged out]
```

**Sequence diagram: before local initialization**

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Local UI
    participant API as Loopback setup API
    participant Curl as Headless client (curl)
    participant Service as Bootstrap service
    participant Store as Credential provider
    alt Local UI
        Service-->>Operator: Print full local setup URI with token fragment
        Operator->>UI: Open printed URI or use Console-opened local browser
        UI->>UI: Read token into memory; remove fragment
        Operator->>UI: Enter new credentials and confirmation
        UI->>API: POST credentials and token together (loopback only)
    else Headless mode
        Operator->>Curl: Provide credentials (file or stdin)
        Curl->>API: POST setup (loopback only)
    end
    API->>Service: Validate credentials and UI token; initialize
    Service->>Service: Authorize, lock, recheck setup state
    Service->>Store: Store username and PBKDF2 hash
    Store-->>Service: Success or error
    Service-->>API: Result
    alt Local UI
        alt Setup succeeds
            Service->>Service: Invalidate setup token
            API-->>UI: Setup success (no authenticated session)
            UI-->>Operator: Show success; clear setup state; return to sign-in logged out
        else Setup fails
            API-->>UI: Setup error (no secrets)
            UI-->>Operator: Show error
        end
    else Headless mode
        API-->>Curl: Success or failure (no secrets)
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
4. On success: issue an authenticated session, coordinated with password changes
   so old credentials cannot produce a token that survives a change.
5. On failure: reject with generic "Invalid credentials" error (no distinction
   between username and password mismatches).
6. Plaintext password is never retrieved or displayed.

**Sign-in diagram:**

```mermaid
flowchart LR
  A[Enter username and password in UI] --> B[Load username and PBKDF2 hash from keyring]
  B --> C{Username matches and password hash verifies}
  C -->|Yes| D[Coordinate with password changes and issue authenticated session]
  C -->|No| E[Reject with generic authentication error]
```

**Authenticated request flow:**

```mermaid
flowchart TD
  A[Request with standalone JWT] --> B{JWT valid and not revoked}
  B -->|Yes| C[Continue authorization]
  B -->|No| D[Reject authentication]
  B -->|Revocation status unavailable| E[Fail closed and report error]
```

The revocation check applies even to otherwise valid, unexpired tokens. A
request already authorized and executing when revocation takes effect is not
necessarily cancelled.

### Authenticated password change and revocation

The standalone UI provides a **Change password** link (Phase 2 feature).

**Flow:**
1. Operator (already authenticated) selects **Change password**.
2. Form requires: old password, new password, new password confirmation.
3. Backend verifies the old password against the stored PBKDF2 hash.
4. If old password is invalid, reject and leave keyring unchanged.
5. If old password is valid, generate a new PBKDF2 hash with a fresh 16-byte
   salt from `crypto/rand`. If salt generation fails, report failure and leave
   the stored credentials unchanged.
6. Attempt to write the new hash to the keyring.
7. If the write fails, rollback (restore old hash) and report failure.
8. Revoke server-side all standalone JWTs issued under the old credentials,
   including the current session. Authentication must reject them even if they
   are unexpired or presented from another client.
9. Report success only when the password update and revocation are effective.
   If either operation fails, report the failure and fail closed; do not
   silently leave old tokens usable with the changed password. If the password
   was already changed, report that state and provide recovery guidance.
10. On success, clear the current session, confirm the change without
    displaying or returning secrets, and require sign-in with the new password.

Revocation must remain effective across restarts. Token issuance and password
changes must be coordinated so a concurrent sign-in using the old password
cannot produce a token that remains valid after the change. The implementation
mechanism for revocation is to be selected during Phase 2; clearing a browser
cookie alone is not sufficient. Requests already authorized and executing at
the time of revocation cannot be assumed to have been cancelled.

**Password change diagram:**

```mermaid
flowchart TD
  A[Administrator signs in] --> B[Select Change password]
  B --> C[Enter old password, new password, and confirmation]
  C --> D{Old password verifies and new values are valid}
  D -->|No| E[Reject and leave keyring unchanged]
  D -->|Yes| F[Hash new password with fresh crypto-random salt]
  F --> S{Salt generation and hashing succeed}
  S -->|No| E
  S -->|Yes| T[Coordinate password change with token issuance]
  T --> G[Store new hash to keyring]
  G --> H{Keyring write succeeds}
  H -->|No| I[Restore old hash and report failure]
  H -->|Yes| R[Revoke all old standalone JWTs server-side]
  R --> V{Revocation effective}
  V -->|No| W[Fail closed and report error with recovery guidance]
  V -->|Yes| J[Confirm change and clear current session]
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
5. Run the available first-run bootstrap (command-line prompt in Phase 1,
   bootstrap service via the UI or headless mode in Phase 2).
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
  G --> H[Choose credentials through the Phase 1 prompt or the Phase 2 bootstrap service]
```

## Deferred work

* **Dedicated managed secret-file provider** - a platform secret provider
  model for non-OAuth2 managed (Docker/Kubernetes) deployments, distinct
  from the local OS keystore described here. `AUTH_SECRET_BACKEND=config`
  (see the ADR) is the v1.x default, so these deployments are not broken on
  upgrade; the dedicated secret-file provider itself is
  deferred to a separate PR.
* **Phase 2 UI implementation and integration** - the planned standalone
  setup, sign-in, password-change, authenticated credential reset, and
  forgotten-password workflows are specified above, but their UI integration is
  deferred to a future change. Manual removal of both keystore entries remains
  the Phase 1 recovery path for forgotten credentials until Phase 2 ships.
