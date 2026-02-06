# ADR: Redfish Integration and Release Strategy

## Status: Proposed

## Context

Redfish functionality is currently developed in a forked repository and is planned to be shared with customers for evaluation. Current state:

- Implementation represents a basic feature set of inventory and power management.
- Functionality is exposed via Redfish REST API aligning with DMTF 2025.Q3 release.
- Redfish is not integrated into the Console UI.
- Validation is performed via `curl`-based API interaction or `DMTF Redfish` tool.
- General Availability (GA) commitment depends on structured customer evaluation feedback.
- Executive guidance recommends isolating Redfish changes until evaluation is complete, while positioning Redfish as part of the official Console roadmap.

Goals:

- Executive roadmap signaling
- Architectural flexibility during evaluation
- Traceability between Console and Redfish validation states
- Long-term maintainability

## Decision

Decision:

- Merge the forked prototype into a dedicated upstream branch: `redfish-eval`.
- Keep `main` as the GA production line.
- Retire the fork after migration.
- Merge into `main` only after graduation criteria are satisfied and formally approved.

### Branching and Tagging Flow

#### Branch Structure

```ascii
main  ------------------------------------->  (GA Console Releases)
|                |                 |
|                |                 |
|                |                 |
+------ merge ----> redfish-eval ------------------> (Prototype Releases)
                    ^          ^           ^
                    |          |           |
            periodic sync    |      redfish changes
            from main        |
                        console bug fixes
```

#### Flow Description

1. `main` produces GA Console releases.
2. `redfish-eval` is manually synchronized from `main`.
3. Redfish-specific prototype changes occur only in `redfish-eval`.
4. Prototype releases are tagged from `redfish-eval`.
5. Upon GA approval, `redfish-eval` is merged into `main`.

### Release Versioning Strategy (SemVer-Aligned)

Redfish prototype releases must reflect:

- The Console version against which validation was performed
- Prototype maturity stage
- Incremental Redfish changes

### Tag Format

`v<console-version>-redfish.<phase>.<iteration>`

#### Versioning Rules

1. Redfish-only changes (same Console base): increment `iteration`.
2. Console sync only (no Redfish changes): update console version, keep `iteration`.

    | Version | Description |
    | --- | --- |
    | v1.19.1-redfish.beta.1 | First beta prototype on Console v1.19.1. |
    | v1.19.1-redfish.beta.2 | Second beta on Console v1.19.1 with Redfish fixes/enhancements. |
    | v1.20.1-redfish.beta.2 | Console sync to v1.20.1 with no Redfish changes (iteration unchanged). |
    | v1.20.1-redfish.beta.3 | Third beta on Console v1.20.1 with Redfish fixes/enhancements. |

3. Transition to GA: upon approval:
    - `redfish-eval` is merged into `main`
    - Standard Console SemVer applies
    - No `redfish` suffix remains

### Redfish Prototype Release Artifacts

Prototype releases will include full Console binaries (UI + backend):

- Linux ARM64 Console (Full)
- Linux x64 Console (Full)
- macOS ARM64 Console (Full)
- Windows x64 Console (Full)

Headless variant expansion remains scoped to GA releases under `main`.

### Synchronization Policy (main → redfish-eval)

Synchronization from `main` into `redfish-eval` will be manual. Synchronization must occur when:

- Console features are required for Redfish evaluation.
- Console bug fixes impact Redfish functionality.
- A new Console GA release requires validation alignment.
- At least monthly to prevent excessive divergence.

### Graduation Criteria (GA Promotion Gate)

Redfish may be merged into `main` when all of the following are satisfied:

- Customer evaluation phase completed.
- Feedback incorporated and design stabilized.
- Product management GA authorization granted.
