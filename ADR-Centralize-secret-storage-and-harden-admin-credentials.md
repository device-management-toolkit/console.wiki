# ADR: Centralize secret storage and harden admin credentials

Date: 2026-10-12

Related issue: https://github.com/device-management-toolkit/console/issues/1067

Related architecture: [ADR-Centralize-secret-storage-and-harden-admin-credentials-Architecture.md](ADR-Centralize-secret-storage-and-harden-admin-credentials-Architecture.md)

## Status: Accepted

## Context

Standalone (non-OAuth2) Console deployments stored the administrator
username, password, and JWT signing key in plaintext in `config.yml` or the
corresponding environment variables, and compared the submitted login
password with a plain `==`. 

This ADR covers, for deployments that do not use OAuth2/OIDC:

* first-run administrator credential bootstrap locally
* secure storage of those credentials in the OS keyring
* password hashing
* migration of any legacy plaintext `config.yml`/environment values
* a credential reset and recovery workflow

OAuth2/OIDC deployments are unaffected: when `AUTH_CLIENT_ID` is configured,
Console never loads or stores standalone admin credentials.

## Decisions

### 1. Authentication mode precedence

**Decision:** OAuth2/OIDC takes absolute precedence. When `AUTH_CLIENT_ID` is
non-empty, Console uses the OAuth2/OIDC path and ignores all standalone
credential sources and settings (keyring, config, `AUTH_SECRET_BACKEND`).

**Rationale:** Prevents silent override of configured identity providers and
keeps OAuth2 deployments deterministic.

### 2. Primary credential storage: OS keyring

**Decision:** Credentials are stored in the OS keyring via
`github.com/zalando/go-keyring` under the service name `dmt-console`, with
two entries: `admin-username`, `admin-password-hash`.

**Rationale:** OS keyring is user/session-scoped, OS-native, and does not
require new external dependencies. Keeps credentials out of `config.yml` and
separates secret storage from configuration files.

**Supported keyrings:**
- Windows: Credential Manager
- macOS: Keychain
- Linux: Secret Service API (GNOME Keyring, KWallet)

### 3. Password hashing: PBKDF2-HMAC-SHA256

**Decision:** Passwords are hashed with PBKDF2-HMAC-SHA256 (600,000 iterations,
16-byte salt, 32-byte hash) before storage in the keyring.

**Rationale:** Go stdlib provides `crypto/pbkdf2` without additional
dependencies. PBKDF2 with current OWASP iteration count matches bcrypt's
security goals (one-way hashing, deliberately slow verification) while avoiding
a new cryptographic dependency. The stored hash is never the plaintext password.

### 4. Managed deployments fallback: `AUTH_SECRET_BACKEND` setting

**Decision:** Console supports `AUTH_SECRET_BACKEND=keyring|config`:
- `keyring` (default): use OS keyring.
- `config`: keep using `config.yml`/environment for credentials (reduced security
  bridge for deployments without usable OS keyrings).

**Rationale:** Docker Compose and similar managed deployments have no usable OS
keyring. This setting lets them avoid breaking on upgrade while a dedicated
secret-file provider is deferred to a future PR. The `config` mode is logged as
reduced-security and explicitly opt-in.

### 5. Legacy plaintext migration: explicit operator confirmation

**Decision:** When legacy plaintext credentials are detected and
`AUTH_SECRET_BACKEND=keyring`, Console requires explicit confirmation before
migrating:
- Interactive startup: `y/N` prompt.
- Unattended startup: `-confirm-legacy-migration` flag required, or startup fails.

**Rationale:** Prevents silent destructive changes to `config.yml`. Requires an
auditable operator action for every migration.

### 6. Credential recovery: manual keyring deletion

**Decision:** To reset credentials and re-run first-run bootstrap, operators must
manually delete both keyring entries (`admin-username` and `admin-password-hash`)
from the OS keyring using OS-native tools.

**Rationale:** Avoids maintaining Console-managed recovery tooling during Phase 1.
Phase 2 UI provides authenticated credential reset for operators who prefer a
managed path. Manual keyring deletion is straightforward in all supported OS
environments.

### 7. Phase 1 first-run setup: simple CLI input (temporary)

**Decision:** Phase 1 (before Phase 2 UI) uses a simple CLI-based setup: on
first startup with no credentials, Console prompts the operator to enter a
username and password via interactive CLI input. Console validates the input,
hashes the password with PBKDF2, and stores both in the keyring.

**Rationale:** Gets first-run initialization working without waiting for Phase 2
UI. Minimal implementation surface. Operator chooses their own credentials
directly during first startup.

### 8. Phase 2 first-run setup: unified bootstrap service

**Decision:** Phase 2 first-run setup uses a single bootstrap service shared by
headless CLI and UI:
- CLI calls the service directly.
- UI submits credentials over HTTPS to a loopback-only setup REST API backed by
  the same service.
- Setup is serialized with locking and recheck-before-write.
- Setup endpoint is exposed only on loopback, never on the public listener or
  through a reverse proxy.

**Rationale:** Single implementation avoids code duplication and ensures
consistency. Loopback-only endpoint prevents remote unauthenticated users from
claiming the first admin account. Locking prevents concurrent setup races.

## Consequences

* Credentials migrate from plaintext only after explicit operator confirmation.
* The stored hash format is `$pbkdf2$<iterations>$<salt>$<hash>`.
* Docker Compose deployments can opt into `AUTH_SECRET_BACKEND=config` for an
  interim bridge.
* Phase 1 first-run setup prompts operator to enter username and password via
  interactive CLI input on first startup (no auto-generation).
* Phase 2 first-run setup is reachable from the UI via a loopback-only REST API;
  the CLI continues to work; remote requests receive `403 SETUP_LOCAL_ONLY` or
  `409 SETUP_ALREADY_COMPLETED`.
* Username and password hash are the only credentials stored in the keyring.
* Local keystore entries are not shared across replicas.
* Repeated failed logins are not throttled by Console until login rate limiting
  ships in a separate PR.

## Phases

**Phase 1 (planned):** Backend credential storage, PBKDF2 generation/verification,
CLI bootstrap, legacy migration, and standalone login
verification. No browser-based credential screens.

**Phase 2 (planned, design specified):** First-run setup form, standalone sign-in
form, authenticated password-change form. Uses the Phase 1 keyring and PBKDF2
backend. Detailed design is in the
[Architecture document](ADR-Centralize-secret-storage-and-harden-admin-credentials-Architecture.md#phase-2-ui-workflows).

## Issue 1067 Coverage

1. **Support secure storage and retrieval of Console credentials for
   deployments without OAuth2.** Standalone deployments use the OS keyring.
   **Addressed.**
2. **Provide a way to disable plaintext storage of sensitive credentials in
   `config/config.yml`.** Migration scrubs plaintext fields after explicit
   operator confirmation and successful keystore writes. **Addressed.**
3. **Provide a customer-usable workflow for setting, updating, and removing
  stored credentials.** Phase 2 first-run setup, authenticated password change,
  and authenticated credential reset are designed. Phase 1 recovery requires
  manual OS keyring deletion. The UI workflow is a design target; implementation
  is future work. **Partially addressed.**
4. **Support the deployment environments currently supported by Console.**
   Windows, macOS, and Linux via OS keyring are covered. Docker/Kubernetes
   managed deployments can use `AUTH_SECRET_BACKEND=config` as an interim
   bridge; a dedicated secret-file provider is deferred. **Partially addressed.**

## Review feedback resolution

Resolutions for [Ganesh's review feedback (10/14/2026)](#ganesh-review-feedback---10142026)
and [Sudhir's review feedback (10/15/2026)](#sudhir-review-feedback---10152026):

1. **Migration consent (Ganesh #1).** Adopted — migration now requires explicit
   confirmation (interactive `y/N` or `-confirm-legacy-migration` flag).
2. **UI setup delivered with the backend (Ganesh #2).** Not adopted — Phase 2 UI
   remains deferred. The Phase 2 design is now fully specified (Sudhir #1), so no
   architectural decisions remain open.
3. **Docker Compose / managed deployments (Ganesh #3).** Adopted — new
   `AUTH_SECRET_BACKEND=keyring|config` setting lets managed deployments
   continue using `config.yml` as a reduced-security interim bridge.
4. **Drop `console -clean` (Ganesh #4).** Adopted — Operators manually delete
   keyring entries using OS-native tools; Phase 2 UI provides authenticated
   credential reset.
5. **Headless vs. UI bootstrap detail (Sudhir #1).** Adopted in full — a shared
   bootstrap service, loopback-only setup API, locking with recheck-before-write,
   `403 SETUP_LOCAL_ONLY` / `409 SETUP_ALREADY_COMPLETED` responses. The
   single-versioned-record storage refinement is an open implementation detail
   for Phase 2.

## Suggestions

* **Make the `config` backend loud, not just logged.** Consider surfacing the
  reduced-security mode in a `/healthz`-style status field or the UI admin
  screen so it stays visible after startup.
* **Give the confirmation flag blast-radius-matching docs.**
  `-confirm-legacy-migration` is destructive (scrubs `config.yml`). Document it
  clearly as a credential-affecting flag that requires explicit operator action.
* **Add an explicit regression test for the 403/409 contract.** Require a test
  that a request arriving via the public listener (even if path-identical to the
  setup endpoint) is rejected — this is a security property, not just a routing
  detail.

------
## Ganesh Review Feedback - 10/14/2026

1. **How will existing binary deployments be migrated?**
Will credentials be moved from `config.yml` or the environment into the OS keyring only with the user's consent? Prompting or migrating credentials without the user's prior consent does not feel like the right design. What happens if they decline?

> **Resolved 10/21/2026:** Migration now requires explicit operator
> confirmation instead of running automatically. See Decision #5 above.

2. **Could the UI setup flow be delivered with the backend changes?** The UI is the primary way customers expect to set up and use Console, so it could let them create their credentials during first-run setup. Credentials should be printed to the CLI only for headless deployments, where no UI is available. Could the UI flow be included with the backend changes rather than deferred to a later phase?

> **Not adopted (10/21/2026):** Phase 2 UI remains deferred. The Phase 2 UI
> *design* is now fully specified (see Sudhir #1 below) so no architectural
> decisions remain open for implementation.

3. **How will standalone Console be supported in Docker Compose?** The ADR says Console will fail to start if the OS keyring is unavailable, while Docker/Kubernetes secret-file support is deferred. Does this mean Docker Compose users will be unable to run Console with standalone authentication under this design? If not, how will Console access and persist their admin credentials? We have a customer using this deployment, and I want to make sure this change does not disrupt them.

> **Resolved 10/21/2026:** Added `AUTH_SECRET_BACKEND=keyring|config` setting
> (Decision #4 above). Docker Compose deployments can opt into `config` mode
> and keep running with a reduced-security warning until the dedicated
> secret-file provider ships.

4. **In my opinion, the `-clean` option is not needed at this point.** Users can delete credentials directly from the OS secret store. Adding a Console-managed recovery path gives us additional security responsibilities; we can revisit it if customers ask for it.

> **Adopted (10/26/2026):** `console -clean` is not implemented. Operators
> manually delete both keyring entries using OS-native tools. Phase 2 UI provides
> authenticated credential reset for a more user-friendly path.

## Sudhir Review Feedback - 10/15/2026

1. In addition to Ganesh's feedback, you need to provided additional details on how the first-run standalone setup would work in both headless mode and UI mode of Console. Here's a proposal from me:

> **Adopted 10/21/2026, in full** (Decision #7 above). The bootstrap-service
> design, loopback-only setup REST API, locking with recheck-before-write, and
> explicit `403 SETUP_LOCAL_ONLY` / `409 SETUP_ALREADY_COMPLETED` responses are
> now the specified Phase 2 design. All detailed specifications, sequence
> diagrams, and implementation references are in the
> [Architecture document](ADR-Centralize-secret-storage-and-harden-admin-credentials-Architecture.md#phase-2-ui-workflows).

### Proposed first-run bootstrap approach

See the [Architecture document](ADR-Centralize-secret-storage-and-harden-admin-credentials-Architecture.md#phase-2-ui-workflows)
for the full specification of this proposal, including both sequence diagrams
(before and after local initialization).


## Ganesh feedback - 10/26/2026

Thanks for updating the ADR. I have an idea: keep `AUTH_SECRET_BACKEND=config` as the default throughout v1.x, and change the default only after the keyring backend and UI setup are fully implemented.

The perks I see are:

- Existing customers keep the behavior they already rely on, without a forced change or credential migration during v1.x.
- Customers using Docker Compose or other managed deployments can continue using config or environment credentials when an OS keyring is unavailable.
- Customers can opt into keyring while the team completes the backend and UI setup, before keyring becomes the default for everyone.

1. **Keep `AUTH_SECRET_BACKEND=config` as the default throughout v1.x.**

   Customers can opt into `keyring`. Make it the default only with a future major release, such as Console v2, coordinated with the installer release and accompanied by advance notice and migration guidance.

2. **Keep keyring mode isolated to the keyring.**

   When `AUTH_SECRET_BACKEND=keyring` is selected, Console should check the keyring only. It should not read, import, or use credentials from `config.yml` or environment variables, and should not prompt customers to migrate those values. Avoiding fallback and migration logic reduces checks and code paths, making the behavior simpler and more predictable while leaving existing credentials untouched.

   When required keyring entries are absent, use first-run credential setup in the UI. Since UI setup is deferred to Phase 2 and keyring is not yet in production or preview, continue the backend work with `config` as the v1.x default. Document the temporary Phase 1 setup path for customers who opt into keyring before the UI is available.

3. **Coordinate the default change with major-version release planning.**

   Use Engineering Sync to determine the timing and coordinate Console with the installer. If discovery and the rpc-go download feature are ready, include them with the security improvements in the v2 upgrade. This gives customers a clear, coordinated upgrade with multiple improvements.
