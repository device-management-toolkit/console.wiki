# 1. Support Intel Trusted Endpoint Provisioning (TEP) in rpc-go

Date: 2026-09-24

## Status

Proposed

## Context

Activating Intel AMT in Admin Control Mode (ACM) without physical touch requires the device to trust a provisioning certificate. Today that trust comes from OEM-configured root hashes and a DNS-suffix match, which many environments cannot satisfy. Starting with vPro platforms running CSME 18 and later (Panther Lake and backports), Intel offers Trusted Endpoint Provisioning (TEP). With TEP, a signed *ownership voucher* installs an owner credential into CSME. AMT then accepts that credential as a trust anchor when you activate it in ACM.

Establishing ownership is a multi-party exchange between the device and an Ownership Service:

1. rpc-go syncs the device's trusted time.
2. It requests a voucher from CSME.
3. The Ownership Service signs the voucher.
4. rpc-go installs the signed voucher.

Time sync comes first because CSME has no trusted clock of its own for TEP. Vouchers carry creation and expiry times, and the Ownership Service's certificates must be checked for validity and revocation. CSME can't do either against a clock that the host OS or a local attacker could set. Until time is set, CSME refuses to issue a voucher request. The time is set from OCSP responses for the Ownership Service's certificates, which are bound to a nonce that CSME issued. That gives CSME a fresh, signed source of time and the certificates' revocation status in one step. rpc-go only relays the nonce out and the OCSP responses back. It does not supply the time itself.

The device side must run on the device with administrator rights, through the CSME (HECI) interface, which is where rpc-go runs.

## Decision

rpc-go will support TEP, starting with the device-side primitives. The end-to-end flows will be built on top of them.

- **CSME primitives:** rpc-go implements the TEP commands on the existing UPID HECI client in `pkg/upid`. This covers capability and support discovery, reading ownership state, time sync, voucher request, install, update and remove. It also includes the related diagnostics needed to troubleshoot activation.
- **Exposure:** the commands are exposed to the rest of rpc-go through `amt.Interface`, like every other CSME call. They stay mockable, and callers never talk to HECI directly.
- **Transport only:** rpc-go only moves data. It does not verify certificate chains to an Intel root, and it does not interpret voucher contents or make trust decisions. Those belong to the Ownership Service and the management server. rpc-go returns the signed artifacts unchanged so they can be verified.
- **Testing:** unit tests use mocks. Opt-in hardware tests (`-tags amt`) exercise real firmware on TEP-capable devices. They never run in CI, and they avoid state-changing commands by default.
- **Phased delivery:** work lands as small, independently reviewable changes, in this order:
  1. CSME primitives and read-only discovery.
  2. State-changing commands and diagnostics.
  3. **Local flows:** TEP driven from rpc-go on the device, e.g. an `amtinfo` TEP section and local activation using a voucher.
  4. **RPS-orchestrated flows:** RPS drives the TEP exchange through rpc-go.
  5. **Console:** what's needed is evaluated once the local and RPS flows are working.

  The existing activation paths, including legacy RPS over ws/wss, stay unchanged until each phase deliberately extends them.

## Consequences/Outcomes

- rpc-go can take part in zero-touch ACM activation on TEP-capable vPro devices without OEM root hashes or DNS-suffix configuration.
- The server side needs an Ownership Service integration (OCSP responses and voucher signing). Local flows need a way to supply these artifacts. RPS needs matching support in the next phase, and Console's requirements are deferred until then.
- The opt-in hardware tests are the safeguard against changes in behavior across CSME versions and must be run on new platforms.
- The state-changing commands can alter device ownership. They need care in callers and in tests, and are never run automatically.
- `amt.Interface` grows, and mocks and test fakes must be kept in step.
- Future voucher types (for example, capability management on later platforms) should fit the same primitives with modest extension.
