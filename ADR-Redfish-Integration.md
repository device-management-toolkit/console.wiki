# ADR: Redfish Integration and Release Strategy

## Status : Proposed

## Context

Redfish functionality is currently developed in a forked repository and is planned to be shared with  customers for evaluation. Current Characteristics:

- Implementation represents a basic feature set of inventory and power management.
- Functionality is exposed via a redfish REST API.
- Redfish is not integrated into the Console UI.
- Validation is performed via `curl`-based API interaction or `DMTF redfish` tool.
- General Availability (GA) commitment depends on structured customer evaluation feedback.
- Executive guidance recommends isolating Redfish changes until evaluation is complete, while positioning Redfish as part of the official Console roadmap.

The integration strategy must balance:

- Executive roadmap signaling
- Architectural flexibility during evaluation
- Traceability between Console and Redfish validation states
- Long-term maintainability
- Controlled lifecycle governance

## Decision

Redfish prototype functionality will be merged into a dedicated upstream branch: **redfish-eval**

The `main` branch will remain the GA production line of the Console.

The forked repository will be retired after migration into the upstream evaluation branch.

Redfish will not be merged into `main` until explicit graduation criteria are satisfied and formally approved.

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

1. Redfish Changes Only (Same Console Base) : Increment interation.
2. Console Alignment Without Redfish Change : Update console version, keep iteration same. Examples:
    - v1.19.1-redfish.beta.1 [prototype release based on Console v1.19.1, beta phase, first iteration]
    - v1.19.1-redfish.beta.2  [prototype release based on Console v1.19.1, beta phase, second iteration with fixes or enhancements in redfish code]
    - v1.20.1-redfish.beta.2 [prototype release based on Console v1.20.1, beta phase, second iteration with only sync from main and no redfish code changes]
    - v1.20.1-redfish.beta.3 [prototype release based on Console v1.20.1, beta phase, third iteration with fixes or enhancements in redfish code]
3. Transition to GA**,  Upon GA approval:
    - `redfish-eval` is merged into `main`
    - Standard Console SemVer applies
    - No `redfish` suffix remains

### Redfish Prototype Release Artifacts

Prototype releases will include Console Full binaries along with UI only:

    - Linux ARM64 Console (Full)
    - Linux x64 Console (Full)
    - macOS ARM64 Console (Full)
    - Windows x64 Console (Full)

Headless variant expansion remains scoped to GA releases under `main`.

### Synchronization Policy (main → redfish-eval)

Synchronization from `main` into `redfish-eval` will be manual. ynchronization must occur when:

    1. Console features are required for Redfish evaluation.
    2. Console bug fixes impact Redfish functionality.
    3. A new Console GA release requires validation alignment.
    4. At least monthly to prevent excessive divergence.

### Graduation Criteria (GA Promotion Gate)

Redfish may be merged into `main` when all of the following are satisfied:

- Customer evaluation phase completed.
- Feedback incorporated and design stabilized.
- Product management GA authorization granted.