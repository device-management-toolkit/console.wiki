# ADR 0001: Centralize secret storage and harden admin credentials

Date: 2026-07-24
Related commit: 
Related issue: https://github.com/device-management-toolkit/console/issues/1067

## Status: Created

## Business Implications

High. This decision provides a supported, safer non-OAuth2 credential workflow and reduces plaintext credential exposure.

## Context

This ADR primarily addresses issue #1067: provide secure credential storage for Console deployments that do not use OAuth2.

Before this change, non-OAuth2 deployments could rely on plaintext values in config for required admin credentials, and credential handling logic was spread across startup/login paths.

Key problems:

* plaintext credentials could remain in config
* no first-class customer workflow for set/update/remove
* secret logic was not centralized

## Decision

Centralize admin secret handling in cmd/app/secret_store.go with keyring-first credential resolution:

1. OS keyring
2. `.env` file values
3. Environment variables
4. `config.yml`
5. Interactive prompt

Password handling:

* Store: convert plaintext password to bcrypt hash before persistence.
* Access: read hash from storage; plaintext is not retrieved.
* Compare: verify login input using bcrypt hash comparison.

Supported admin workflow:

* `--add-admin`
* `--remove-admin`
* `--show-admin`

The show operation returns username only.

If keyring write fails after interactive entry, Console warns and asks before writing fallback values to config.

Future direction: add remote secret store support (for example Vault) using the existing credentialStore abstraction.

```mermaid
flowchart TD
	A[Startup] --> B{Keyring creds?}
	B -->|Yes| C[Load username and hash]
	B -->|No| D[Fallback: .env -> env -> config -> prompt]
	D --> E[Normalize to bcrypt hash]
	C --> F[Runtime auth values]
	E --> F
	F --> G{Save to keyring ok?}
	G -->|Yes| H[Clear admin creds in config]
	G -->|No| I{User confirms config fallback?}
	I -->|Yes| J[Persist fallback to config]
	I -->|No| K[No persistence]

	L[Login] --> M[Read stored hash]
	M --> N[bcrypt compare]
	N --> O[Allow or reject]
```

## Consequences

* Secret handling is centralized in one module.
* Passwords are stored and verified as bcrypt hashes.
* Non-OAuth2 users get a supported set/update/remove workflow.
* Plaintext config dependency is reduced via keyring-first + config scrubbing.

Tradeoffs and limitations:

* Environments without a working keyring backend may still need optional config fallback.
* Legacy source fallback remains for compatibility.

## Questions Answered

* How are admin credentials protected at rest and during authentication?
* How does credential source priority work at startup?
* How does Console satisfy issue #1067 for non-OAuth2 secure credential storage and customer workflow?

## Issue 1067 Coverage

* Requirement 1 (secure storage/retrieval without OAuth2): addressed via keyring-first retrieval and runtime use.
* Requirement 2 (disable plaintext in config): addressed via config scrubbing after successful keyring writes and optional fallback confirmation.
* Requirement 3 (set/update/remove workflow): addressed via `--add-admin`, `--show-admin`, and `--remove-admin` commands.
* Requirement 4 (supported environments): implementation uses the existing cross-platform keyring abstraction already used by Console.

## Alternatives considered

### Keep plaintext admin credentials in config only

Rejected because it keeps passwords on disk in clear text and spreads secret handling across startup and login code.

### Prompt for credentials on every run

Rejected because it makes normal startup and automation unnecessarily cumbersome.

### Move all secret handling to a separate external service immediately

Rejected because the existing keystore integration already satisfies the near-term need and keeps the change smaller and lower risk.
