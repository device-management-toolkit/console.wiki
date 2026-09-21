# ADR: Centralize secret storage and harden admin credentials

Date: 2026-07-24

Related issue: https://github.com/device-management-toolkit/console/issues/1067

## Status: Proposed

## Context

Issue #1067 requires secure credential storage and a customer-usable workflow for Console deployments that do not use OAuth2. Before this change, standalone deployments can rely on plaintext admin values in configuration, and credential handling is split across startup and login paths.

Key problems:

* plaintext credentials can remain in `config.yml`
* no workflow exists to bootstrap administrator credentials securely
* secret logic is not centralized
* password storage must be separated from authentication-mode and deployment concerns

This ADR covers first-run administrator credential bootstrap, legacy configuration migration, and secure credential storage for deployments that use standalone authentication. Local installations use the OS keystore. Managed non-OAuth2 deployments use their platform secret mechanism instead of the local keystore.

## Decision

### Authentication mode selection

OAuth2/OIDC takes precedence in every deployment topology, including standalone. When `AUTH_CLIENT_ID` is non-empty, Console uses the OAuth2/OIDC path and does not load or use standalone admin credentials from the keyring, `.env`, environment, or `config.yml`. This makes an OAuth2 deployment deterministic and prevents a standalone credential source from silently overriding its configured identity provider.

### Administrator credential bootstrap and storage

This workflow applies only when `AUTH_CLIENT_ID` is empty. It provides a one-time interactive CLI bootstrap for initial enrollment and legacy credential migration and provides `console -clean` for local credential-store reset and recovery. Password revocation is not performed by the CLI; it is reserved for a future authenticated UI workflow outside this ADR.

The password is hashed with bcrypt before storage. The credential provider stores the username, bcrypt password hash, and JWT signing key; it never stores the plaintext password. OAuth2/OIDC cloud deployments do not store a Console username and password. Managed non-OAuth2 deployments store the same logical values in their platform secret mechanism rather than an OS keystore.

The selected keystore integration is `github.com/zalando/go-keyring`, using the dedicated service name `dmt-console`. Console maintains three logical entries under that service: `admin-username`, `admin-password-hash`, and `jwt-signing-key`. The existing encryption-key service (`device-management-toolkit`) remains unchanged and is not reused for administrator credentials.

| Operating system | Keyring backend through `github.com/zalando/go-keyring` | Operational consideration |
| --- | --- | --- |
| Windows | Windows Credential Manager | Operators can view or remove entries with Credential Manager. |
| macOS | Keychain | Operators can view or remove entries with Keychain Access. |
| Linux | Secret Service API, typically GNOME Keyring or KWallet | A Secret Service provider and an unlocked user session are required. A file-based fallback is intentionally excluded because Console would need to own file encryption, key protection, and permissions, weakening the OS-keystore trust boundary. |

The package is cross-platform, but the OS keyring is user and session scoped. It is therefore suitable for local standalone installations, not as the shared source of truth for replicas or headless workloads.

### Deployment environment coverage

Console uses a credential-provider abstraction with the same logical values in every non-OAuth2 environment: `admin-username`, `admin-password-hash`, and `jwt-signing-key`.

| Deployment environment | Secure credential provider | Customer workflow |
| --- | --- | --- |
| Standalone Windows | Windows Credential Manager through `zalando/go-keyring` | Use first-run bootstrap, migration, or `console -clean`. |
| Standalone macOS | Keychain through `zalando/go-keyring` | Use first-run bootstrap, migration, or `console -clean`. |
| Standalone Linux desktop | Secret Service through `zalando/go-keyring` | Use first-run bootstrap, migration, or `console -clean`. |
| Docker or headless Linux | Read-only mounted secret files | Provision the three files before startup; update or remove them through Docker Secrets, Vault Agent, or equivalent deployment tooling and restart Console. |
| Kubernetes or enterprise platform | Read-only mounted secret files | Provision one shared secret through Kubernetes Secrets, an external-secret controller, Vault Agent, or equivalent deployment tooling and perform a coordinated rollout. |

Managed deployments do not use the interactive CLI bootstrap or the local `dmt-console` OS keystore. Console selects the managed provider when the three documented secret-file paths are configured; otherwise it selects the local OS keystore. Configuring only some paths is an error, and managed secret files take precedence over standalone environment or `config.yml` values. Deployment tooling uses a Console-provided non-interactive credential-generation command to accept or generate the administrator password, write only its bcrypt hash, generate the JWT key with a cryptographically secure random source, and populate the three mounted files. Console retrieves the values from those read-only files at runtime. Missing or partial managed credentials stop startup with remediation guidance; Console never falls back to `config.yml`.

OAuth2/OIDC still takes precedence. When `AUTH_CLIENT_ID` is non-empty, neither the local nor managed standalone credential provider is loaded.

The one-time Console CLI bootstrap is the supported workflow for initial enrollment. The `console -clean` command is the supported local reset and recovery workflow. It deletes the complete local credential state but is not an authenticated password-revocation operation. Operators may alternatively inspect or remove the underlying entries with native OS tools, but those tools do not provide Console validation or ensure that all related entries are removed together.

**Diagram: First-run standalone credential bootstrap**

```mermaid
flowchart TD
	A[Console starts] --> B{AUTH_CLIENT_ID configured}
	B -->|Yes| C[Use OAuth2 OIDC mode]
	B -->|No| N{Managed secret paths configured}
	N -->|Yes| O{Managed credential set complete}
	O -->|Yes| E[Continue startup]
	O -->|No| M[Stop with recovery guidance]
	N -->|No| D{Local credential state}
	D -->|Complete| E[Continue startup]
	D -->|All absent| F[Set username to standalone]
	D -->|Partial| M[Stop with recovery guidance]
	F --> G[Generate random password and JWT key]
	G --> H[Display values once in CLI]
	H --> I[Ask operator to copy values]
	I --> J[Wait for any key press]
	J --> K[Hash password with bcrypt]
	K --> L[Store username password hash and JWT key in dmt-console keystore]
	L --> E
```

Keycloak/OAuth2/OIDC takes precedence whenever `AUTH_CLIENT_ID` is non-empty. In that mode, Console does not load or use standalone administrator credentials from the keystore, `.env`, environment variables, or `config.yml`; environment credentials must not override the configured identity provider.

### First-run standalone bootstrap

On first standalone startup, Console checks the `dmt-console` keystore for the administrator username, bcrypt password hash, and JWT signing key. If all three values are absent, Console performs the following bootstrap sequence:

1. Set the administrator username to `standalone`.
2. Generate a cryptographically random password and a cryptographically random JWT signing key.
3. Display the username, plaintext password, and JWT key once on the interactive CLI with a warning that they are sensitive.
4. Ask the operator to copy and retain the values for future reference.
5. Pause until the operator presses a key to acknowledge that the values have been recorded.
6. Hash the password with bcrypt and store the username, bcrypt hash, and JWT key in the `dmt-console` keystore.
7. Clear the plaintext values from application memory where practical and continue Console startup.

**Diagram: First-run operator acknowledgement and persistence**

```mermaid
sequenceDiagram
	autonumber
	participant Operator
	participant Console
	participant KeyStore as OS dmt-console keystore

	Console->>Console: Generate standalone username, password, and JWT key
	Console-->>Operator: Display credentials once with sensitive-data warning
	Console-->>Operator: Ask operator to copy credentials
	Operator->>Console: Press any key to acknowledge
	Console->>Console: Hash password with bcrypt
	Console->>KeyStore: Store username, password hash, and JWT key
	alt Storage succeeds
		KeyStore-->>Console: Confirm writes
		Console->>Console: Clear plaintext values and continue startup
	else Storage fails
		KeyStore-->>Console: Return error
		Console-->>Operator: Show remediation and stop startup
	end
```

The generated plaintext password and JWT key must not be written to logs, shell history, `config.yml`, `.env`, or environment variables. The bootstrap output is a deliberate one-time secret display and must not be available through a later show command. If only some required keystore values exist, Console does not regenerate or overwrite any value; it fails with recovery guidance. If no interactive terminal is attached, or the keystore write fails, Console fails with an actionable error and does not continue with partially persisted credentials.

For standalone deployments, the startup CLI is the supported bootstrap and migration path in this phase. Administrator passwords and JWT keys should not remain in plaintext in `config.yml`, `.env`, or environment variables. When an operator explicitly confirms migration of legacy values, `auth.adminUsername` is stored in the `dmt-console` keystore, `auth.adminPassword` is converted to a bcrypt hash and stored in the same keystore, and `auth.jwtKey` is stored as the JWT signing key. Only after all required writes succeed are `auth.adminUsername`, `auth.adminPassword`, and `auth.jwtKey` automatically scrubbed from `config.yml`; unrelated configuration fields are never deleted.

When a legacy plaintext administrator password or JWT key is detected in `config.yml`, Console prints a warning and gives the operator 10 seconds to choose one of these actions:

1. **Ignore for now:** keep `config.yml` unchanged and continue startup. Console prints the warning again on every startup until the plaintext values are migrated or removed.
2. **Move to keystore:** store `auth.adminUsername`, the bcrypt hash of `auth.adminPassword`, and `auth.jwtKey` in the `dmt-console` keystore, then automatically remove those fields from `config.yml`.

If the operator does not respond within 10 seconds, Console selects **Ignore for now**, leaves `config.yml` unchanged, and continues startup.

**Diagram: Legacy plaintext credential handling**

```mermaid
flowchart TD
	A[Console detects plaintext password or JWT key in config.yml] --> B[Print warning and start 10 second timer]
	B --> C{Operator choice before timeout}
	C -->|Ignore for now| D[Keep config.yml unchanged]
	C -->|No response after 10 seconds| D
	D --> E[Continue startup with plaintext credentials]
	E --> F[Warn again on next startup]
	C -->|Move to keystore| G[Hash auth.adminPassword with bcrypt]
	G --> H[Write username password hash and JWT key to dmt-console]
	H --> I{All writes succeeded}
	I -->|Yes| J[Remove adminUsername adminPassword and jwtKey from config.yml]
	J --> M[Continue startup without plaintext warning]
	I -->|No| K[Roll back partial keystore writes]
	K --> L[Keep config.yml unchanged]
	L --> N[Report error and remediation]
```

The confirmation prompt never prints the password, password hash, or JWT key. Console scrubs `config.yml` only after every keystore write succeeds. If a write fails, Console rolls back any partial keystore writes, leaves the original configuration unchanged, and reports the error. The migration must not leave a partial keystore state or partially scrub `config.yml`.

If the keystore is missing, locked, access is denied, or no supported backend is available, Console reports on the CLI: `Unable to access the OS keyring. Unlock the keyring or sign in to the desktop session, verify this user has access, then retry.` The message may include the underlying error, but never credentials. Console must not silently write plaintext credentials as a fallback. Managed deployments report an equivalent provider-specific error and fail startup instead of falling back to plaintext configuration.

### Credential reset and recovery

An operator can stop the running Console instance and rerun Console with `console -clean` to reset the local credential state for recovery. After explicit confirmation, the command removes these entries from the `dmt-console` service:

* `admin-username`
* `admin-password-hash`
* `jwt-signing-key`

The command attempts to remove every entry, reports the result for each entry by name, verifies that all three entries are absent, and exits without starting Console. An entry that is already absent is treated as successfully cleaned, making `console -clean` safe to rerun after a partial failure. If an entry remains, the command reports the underlying error without exposing secret values and returns a failure. The operator must resolve the keystore error and rerun `console -clean`; normal startup must not proceed while any partial credential state remains.

After all three entries are removed, the next standalone Console start detects that all credentials are absent and runs the first-time bootstrap to generate a new password and JWT key. This `console -clean` followed by restart is a recovery reset that replaces the complete standalone credential set; it is not the password-revocation workflow. Sessions signed with the old JWT key become invalid when Console starts with the newly generated key. Operators must stop the existing Console process before cleanup because a running process may retain the old key in memory.

Password revocation, including authorization checks and revoking a password without resetting the complete local credential state, will be provided only through a future authenticated UI workflow and is outside this ADR.

As an alternative, an operator can manually remove the three `dmt-console` entries using Windows Credential Manager, macOS Keychain Access, or an OS-provided Linux Secret Service management tool. One Linux example is `secret-tool`, an external command-line utility from the libsecret project; it is not a Console utility, and Console does not provide or maintain it. The operator must remove all three entries; removing only some entries leaves a partial state, and Console stops with recovery guidance on the next startup.

**Diagram: Credential cleanup and re-enrollment**

```mermaid
flowchart TD
	A[Operator runs console -clean] --> B{Confirm cleanup}
	B -->|No| C[Exit without changes]
	B -->|Yes| D[Remove each dmt-console entry]
	D --> E{All entries verified absent}
	E -->|No| F[Report errors and stop]
	F --> G[Resolve keystore access and rerun clean]
	E -->|Yes| H[Exit successfully]
	H --> I[Next standalone startup]
	I --> J[Run first-time bootstrap]
```

Password hashing is an additional security control beyond the explicit wording of issue #1067. bcrypt protects stored passwords if a keyring export, backup, or configuration fallback is disclosed, since the original password cannot be recovered from the hash. It also supports slow, salted offline-verification resistance. The tradeoffs are that bcrypt hashes cannot be displayed or recovered, verification consumes deliberate CPU time, and a hash does not prevent online guessing; rate limiting and audit logging remain necessary.

**Security note:** an actor with the same OS credential-store access as Console can replace stored values. This risk is inherent to that access level and must be controlled through OS account and keyring permissions.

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

For local standalone authentication, if the JWT signing key is absent during first-run bootstrap, Console generates a cryptographically random key, displays it once with the generated administrator credentials, and stores it in the `dmt-console` keystore. Subsequent starts load the same key from the keystore. Local rotation uses `console -clean` followed by restart.

For managed non-OAuth2 deployments, deployment tooling generates the JWT key with a cryptographically secure random source and stores it in the shared platform secret provider before Console starts. Rotation replaces the shared value and performs a coordinated rollout of Console and any component that validates its JWTs. Rotating the key invalidates existing sessions.

### Customer workflow

**Local standalone installation**

1. Start Console and complete the first-run acknowledgement, or confirm migration when legacy plaintext values are detected.
2. Retain the one-time generated login credentials in an operator-approved password manager.
3. Run Console normally; it retrieves the stored values from the OS keystore.
4. To reset the complete credential set for recovery, stop Console, run `console -clean`, and start Console again to complete a new bootstrap.

**Managed non-OAuth2 deployment**

1. Run the Console-provided non-interactive credential-generation command to create `admin-username`, `admin-password-hash`, and `jwt-signing-key` without writing plaintext credentials to disk.
2. Mount or inject the values through the configured read-only secret provider; do not place them in `config.yml`.
3. To update the username or password, rerun the generation command, replace the affected mounted value, and restart or roll out Console.
4. To rotate the JWT key, replace it in the shared provider and perform a coordinated rollout; existing sessions become invalid.
5. To reset managed credentials for recovery, stop Console and remove all three values from the provider. Console must not restart until a complete replacement set is provisioned.

**OAuth2/OIDC deployment**

1. Configure `AUTH_CLIENT_ID` and the identity-provider settings.
2. Manage user credentials and their lifecycle in the identity provider; Console does not load standalone credential values.

## Consequences

* First-run standalone bootstrap generates the `standalone` username, a random password, and a random JWT signing key when all required values are absent; a partial credential state stops startup without overwriting existing values.
* The generated values are displayed once in the CLI and startup pauses until the operator acknowledges that they have been copied.
* Console hashes the password with bcrypt and stores the username, bcrypt hash, and JWT signing key in the `dmt-console` keystore; plaintext passwords are not retained.
* Local keystore entries are tied to the OS user/session and are not a shared source of truth for managed deployments; managed non-OAuth2 deployments use their platform secret provider.
* Standalone JWT sessions remain valid across restarts while the keystore entry persists. Local or managed JWT rotation invalidates existing sessions.
* Running `console -clean` while Console is stopped resets all local Console credential entries and causes the next standalone startup to run first-time bootstrap; sessions using the old JWT key are invalid after startup with the newly generated key. Password revocation remains outside this ADR.

## Issue 1067 Coverage

These statuses measure the decisions documented in this ADR against the complete upstream issue scope and acceptance criteria. They do not assess implementation progress or treat deferred and excluded deployment paths as covered.

### Scope

1. **Support secure storage and retrieval of Console credentials for deployments without OAuth2.** Local deployments use the OS keystore; managed deployments use their platform secret provider. Both store the username, bcrypt password hash, and JWT signing key outside `config.yml`. **[Addressed - 2026-09-18]**
2. **Provide a way to disable plaintext storage of sensitive credentials in `config/config.yml`.** Local migration scrubs the supported fields after successful keystore writes. Managed deployments provision the values directly through their secret provider and do not fall back to `config.yml`. **[Addressed - 2026-09-18]**
3. **Provide a customer-usable workflow for setting, updating, and removing stored credentials.** First-run bootstrap sets credentials and `console -clean` resets the complete local credential state for recovery. Password revocation and authenticated credential updates are reserved for a future UI workflow outside this ADR. **[Partially Addressed - 2026-09-18]**
4. **Support the deployment environments currently supported by Console.** This ADR defines OS-keystore workflows for standalone Windows, macOS, and Linux and platform-secret workflows for Docker, headless, Kubernetes, cloud, and enterprise deployments. **[Addressed - 2026-09-18]**

### Acceptance criteria

1. **A customer can run Console without OAuth2 and without storing required sensitive credentials in plaintext in `config/config.yml`.** Local deployments use the OS keystore and managed deployments use their platform secret provider. **[Addressed - 2026-09-18]**
2. **Console can retrieve required credentials from a secure storage mechanism at runtime.** Console retrieves credentials from the selected OS-keystore or managed-provider implementation. **[Addressed - 2026-09-18]**
3. **Customers can set, update, and rotate stored credentials through a supported workflow.** Initial setting and complete recovery reset are defined, but authenticated password update and revocation are reserved for a future UI workflow. **[Partially Addressed - 2026-09-18]**
4. **Customers can disable plaintext credential usage in `config/config.yml` for supported sensitive values.** Local migration removes the fields after successful writes, and managed deployments provision the values directly through their secret provider. **[Addressed - 2026-09-18]**
5. **The feature is documented from a customer workflow perspective.** This ADR documents provisioning, runtime retrieval, migration, reset, and failure handling. Password revocation is reserved for a future UI workflow. **[Partially Addressed - 2026-09-18]**

------
## Review Feedback (sudhir 30-july 2026)

1. For the OS key ring please mention that what mechanism you would be using across different OSes. For example, on Windows you would be using the Windows Credential Manager, on MacOS you would be using the Keychain, and on Linux you would be using the Secret Service API (or a fallback like a file-based keyring if the Secret Service API is not available). This ensures that users understand how their credentials are being stored securely across different platforms. **[Addressed - 2026-09-18]**
2. Password handling as bcrypt is needed requirement w.r.t security but the issue https://github.com/device-management-toolkit/console/issues/1067 does not explicitly mention it. It would be good to clarify that this is an additional security measure being implemented to enhance the protection of admin credentials. **[Addressed - 2026-09-18]**
3. When using OS key ring please capture the go package that would be used for keyring integration. The well known one is https://github.com/zalando/go-keyring or are there any other packages that you are considering? This will help in understanding the implementation details and any potential limitations or considerations with the chosen package. **[Addressed - 2026-09-18]**
4. Mention the service-name that would be used for storing the credentials in the OS key ring (ex: dmt-console). This is important for users to know how to identify and manage their stored credentials within the keyring. **[Addressed - 2026-09-18]**
5. Alternatives to this requirement "Provide a customer-usable workflow for setting, updating, and removing stored credentials. This will need some brainstorming" are not captured. In the current ADR you are proposing additional flags to console for the workflow. Have your consider the utilities provided by OS to manage these credentials? For example, on Windows, users can manage their credentials through the Credential Manager, and on MacOS, users can manage their credentials through the Keychain Access application. It would be good to mention these alternatives and how they compare to the proposed workflow in terms of usability and security. **[Addressed - 2026-09-18]**
6. In the current decision logic you always take the credentials from keycloak if they are present and ignore the environment variables. Its good to clarify and capture this expectation. **[Addressed - 2026-09-18]**
7. Capture which configurations from config.yaml are moved into the keyring and also scrubbed after successful keyring writes. This will help users understand which sensitive information is being removed from the configuration file to enhance security. **[Addressed - 2026-09-18]**
8. Capture whether you would print a warning or a get a confirmation from the user when the credentials are stored in plain text in config.yaml. **[Addressed - 2026-09-18]**
9. Are they scenarios to be handled when the keyring is locked/permission is denied and need to put a message to user to unlock the keyring? This is important to ensure that users are aware of any issues with accessing their stored credentials and can take appropriate action. **[Addressed - 2026-09-18]**