Date: 2026-01

## Status

Accepted

## Context

To activate or deactivate a device, an operator must find the right rpc-go
build and hand-write a `config.yaml` with Console's endpoints, profile,
domain, and tenant. Both steps are manual and error-prone.

rpc-go builds are GitHub release assets. A browser cannot repackage them
because of CORS, and many Console deployments have restricted or no internet
access. Console calls GitHub unauthenticated, which is limited to 60 requests
per hour per source IP, and every listing and package build needs release
metadata.

The generated configuration targets rpc-go v3, which is not yet released.
rpc-go v2 uses a different contract. Console authenticates with its own JWTs
or, when `AUTH_CLIENT_ID` is set, with an OIDC provider; in OIDC mode it
accepts only provider-issued tokens. rpc-go cannot obtain a token from an
OAuth provider. A downloaded package leaves Console's control: it is
copied to devices, shares, and deployment tooling.

## Decision

We will add `GET /api/package/rpc-versions` and `POST /api/package` behind the
existing auth gate. Console does release discovery, extraction, config
generation, and token minting server-side and returns one zip holding the
rpc-go binary and `config.yaml`, scoped to the caller's tenant.

We will offer only the newest five rpc-go releases of major version 3 or
above, prereleases included, for Linux and Windows. We will not support v2.

We will resolve builds from a local directory (`RPC_LOCAL_DIR`) in preference
to GitHub, and cache what Console fetches from GitHub so that repeated
requests do not spend the rate limit. When `RPC_DISABLE_FETCH` is true,
Console never contacts GitHub, the cache is unused, and the local directory
is the only source; Console refuses to start without it.

We will recommend downloading packages with no embedded secrets
(`auth.mode = none`) and supplying credentials on the device is customer prerogative such setting ENV vars for activation. Embedding a
Console-minted token or a username and password remains available. Minted
tokens default to one hour and are capped by `RPC_MAX_TOKEN_TTL` (24 hours).

OAuth is out of scope. Download RPC ships as a preview feature until rpc-go
supports OAuth and rpc-go v3 is released.

## Consequences

Operators get a ready-to-run package from one same-origin request.

Air-gapped deployments are supported, but an operator must populate the local
directory by hand and owns the integrity of what is placed there. Because
local builds win, a site can pin or replace a build.

The cache keeps Console within GitHub's rate limit without holding a GitHub
credential, at the cost of new releases appearing only after it expires.

Until rpc-go v3 is released, the version list holds only prereleases or is
empty. Users on v2 get nothing from this feature.

Console deployments in OIDC mode cannot use generated packages until rpc-go
supports OAuth: the protected routes reject Console-signed tokens, whether
embedded in the package or obtained by rpc-go's username and password login.

A package with embedded credentials is a bearer secret in a file. The
recommended mode avoids that but adds a provisioning step per device. The
token lifetime cap bounds a leaked token; an embedded password has no bound.

When Console serves its generated self-signed certificate, packages set
`skip-cert-check`, so rpc-go does not verify the server.
