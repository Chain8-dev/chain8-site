---
title: "Chain8:Admin - Architecture (DDD)"
sidebar_label: "Architecture (DDD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-admin/edit/main/DESIGN.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Admin
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Admin - Detailed Design Document

Overview-level material lives in `README.md`; the business view lives in
`BUSINESS.md`.

## 1. Scope & Context

**What Admin owns:** the staff-only console presentation layer; the
`Chain8Context` state holder; the per-service BFF clients; the hash-router
shell and sidebar; the SDUI rendering host that paints each service's
published admin pages; the one app-owned page (tenant and session settings);
the app listing (`service-registration.json`).

**What Admin does NOT own (delegates):** staff identity (Sentin8:Auth);
session/token custody, tenant resolution and CSRF (Sentin8:BFF); protocol
validity and state (Chain8:Node, Chain8:Reserve, Chain8:Regulatory);
issuance and redemption decisions (Chain8:Issuer); protocol signatures
(Sentin8:Keys); authorization decisions (Shield inside each service).

```mermaid
graph TD
    OP[Operator browser] --> AD[Chain8:Admin app]
    AD -->|"staff session cookie + CSRF"| BFF[Sentin8:BFF]
    BFF -->|"SDUI pages + admin data"| NODE[chain8-node]
    BFF -->|"SDUI pages + admin data"| ISS[chain8-issuer]
    BFF -->|"SDUI pages + admin data"| RES[chain8-reserve]
    BFF -->|"SDUI pages + admin data"| REG[chain8-regulatory]
    BFF -->|key registry read| KEYS[sentin8-keys]
```

## 2. Runtime Architecture

```mermaid
graph TD
    subgraph App["Admin process (web build)"]
        MAIN["main.dart<br/>bootstrap + theme"] --> CTX["Chain8Context<br/>runtime context + auth + clients"]
        CTX --> AUTH["BffAuthProvider<br/>staff session"]
        CTX --> SVC["Chain8Services<br/>BffApiClient per service"]
        SHELL["Chain8Shell<br/>hash router + sidebar"] --> BRAND["SidebarBrand<br/>tenant logo + app name"]
        SHELL --> MENU["UserMenu<br/>signed-in operator + sign-out"]
        SHELL --> SDUI["Chain8SduiPage<br/>paints one service page"]
        SHELL --> SET["SettingsPage<br/>tenant + app posture"]
        SDUI --> SVC
    end
```

**Bootstrap.** `main.dart` calls `fetchRuntimeContext` against the app's own
origin so the TLS proxy injects the instance hostname. A successful response
provides the auth domain, BFF domain and branding; a failure renders an
explicit bootstrap error page (fail closed). The theme is built from the
tenant branding when present.

**Session.** `Chain8Context` builds a `BffAuthProvider` for the instance BFF,
registers the browser redirect callback, and calls `init()` to read the
existing BFF session. A signed-out operator sees a sign-in page whose button
redirects to the BFF login route; a signed-in operator sees the shell.

**Service clients.** Four `BffApiClient` instances, one per Chain8 service
subdomain (`chain8-node`, `chain8-issuer`, `chain8-reserve`,
`chain8-regulatory`), carry the CSRF token and correlation id and target
`{bff}/proxy/{service}/...`. The app never constructs a direct service URL.

**SDUI host.** A hash route `#/{service}/{page}` resolves to one service
subdomain and one admin page route. `Chain8SduiPage` fetches the page
definition (`GET /v1/admin/ui/{page}`), paints it through the shared
`Sentin8SduiPage`, and follows admin-relative navigation back onto the console
routes. The table widgets fetch `{BFF}/proxy/{service}/v1/admin{data_endpoint}`
and the forms post to the definition's submit endpoint; the app compiles no
page definition and no data query.

**Route handling.** The shell renders every hash route itself (it reads
`location.hash` on start and listens to `hashchange`), so a browser route
change must not push a second page. The root `MaterialApp` therefore declares
`onGenerateRoute`, returning a route that keeps the requested settings: without
it Flutter's Router asks `onGenerateRoute`/`onUnknownRoute` for the pushed name,
gets null, and throws `Null check operator used on a null value`; a route with
no name makes Flutter report `/` back to the engine, which resets the address
bar and drops the hash the operator navigated to.

## 3. Data Model

The app holds no persistent data. Its in-memory state is:

| State | Contents |
|---|---|
| `AppRuntimeContext` | tenant org, environment, auth domain, BFF domain, branding, theme mode |
| `AuthState` | loaded flag, signed-in user, scopes, CSRF token |
| `Chain8Services` | the four BFF clients and their base URL |
| SDUI page cache | the shared renderer's fetched page definitions (per service, per page) |
| form state | the shared renderer's in-flight field values |

No token, secret or key material is stored. The browser holds the BFF session
cookie as an HttpOnly cookie; the app cannot read it and does not need to.

## 4. API Surface

The app calls these endpoints through the BFF proxy. Each request is
authorized by the service's Shield policy from the session scopes; a refusal
is shown as the service's error.

| Call | Service | Request |
|---|---|---|
| Page definition | each service | `GET /v1/admin/ui/{page}` |
| Table data | each service | `GET /v1/admin{data_endpoint}` (e.g. `/assets`) |
| Form / row action | each service | the definition's submit endpoint or row-action endpoint (e.g. `POST /v1/admin/operations`) |
| Service health | node, issuer, reserve, regulatory | `GET /v1/health` |
| Settings | app | runtime context and session scopes |

The operator surface is defined and documented by each service (node, issuer,
reserve, regulatory `DESIGN.md` §4); the app consumes the definitions and adds
nothing.

### Request lifecycle - a signed-in operator action

```mermaid
sequenceDiagram
    participant O as Operator browser
    participant A as Chain8:Admin
    participant B as Sentin8:BFF
    participant S as Chain8 service
    O->>A: open console
    A->>B: GET /v1/app/runtime/context (own origin)
    A->>B: GET /auth/session
    alt signed in
        B-->>A: user, scopes, CSRF token
        O->>A: open a page and submit a query
        A->>B: GET /proxy/{service}/v1/...
        B->>S: request with user token, tenant context
        alt allowed by Shield
            S-->>B: 200 result
            B-->>A: 200 result
            A-->>O: render result
        else denied
            S-->>B: 403
            B-->>A: 403
            A-->>O: readable refusal
        end
    else signed out
        A-->>O: sign-in page
    end
```

## 5. Cross-Cutting Concerns

### Authentication and authorization

The app authenticates only through the BFF session: sign-in redirects to
`{bff}/auth/login`, sign-out calls `{bff}/auth/sign-out`, and every mutation
carries the session CSRF token. The app performs no policy decision: each
Chain8 service runs Shield step 5 from live-resolved roles and the app renders
the outcome.

### Tenant resolution and branding

The tenant is resolved by the BFF from the request hostname; the app never
selects an environment. Branding (logo, colours, theme mode) comes from the
runtime context.

### Idempotency and failure handling

Reads are safe to repeat. A mutation submitted through an SDUI form is handled
by the owning service's admin handler, which delegates to its public intake
handler; that handler generates and enforces the idempotency key for issuer
mint and redemption, so a retry shows the replay rather than creating a
duplicate. A request failure is rendered with the service message and never
retried silently.

### Keys and signing

The app never handles protocol keys. When an operator asks a service to sign
an operation, the service asks the platform signing boundary, `sentin8:keys`,
through the platform workload identity - the app never holds a key or calls
the boundary directly.

### Telemetry and logs

The app logs no token, secret or key material. It reports the correlation id
on each call so a service log line can be tied back to the operator action.

## 6. Failure Modes & Recovery

- **Bootstrap failure.** An explicit error page shows the failure; the app does
  not render a half-initialised console.
- **Signed-out session.** The sign-in page is shown; the operator signs in
  through the BFF.
- **Refused scope.** The page shows the service refusal; no client-side bypass
  exists.
- **Service unavailable.** The page shows the error; the operator can retry the
  read.
- **Lost response on a mutation.** The operator retries with the same
  idempotency key (or re-reads the entity) and sees the original outcome.
- **Restart or reload.** All state is re-derived from the runtime context and
  the BFF session; there is no local cache to corrupt.

## 7. Concurrency & Performance Model

The app is a stateless browser client: each page loads its own data on open
and on explicit submit, with no background polling beyond the overview health
read. No shared mutable state crosses pages beyond the session. Performance is
bounded by the BFF and the owning service; the app does not aggregate across
services beyond the overview health tiles.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

- No token, secret or private key is stored, read or logged by the app.
- Every call rides the BFF proxy; the browser never reaches a service host
  directly.
- Every mutation carries the session CSRF token.
- The app makes no authorization decision and no business-rule validation as
  the authority.
- A failed bootstrap fails closed.
- Insecure defaults rejected: a token in local storage, a direct service
  fetch, a password form in the app, and a client-side "allow" that omits the
  service gate. No unsafe code exists in a Dart web client.

## 9. Testing Strategy

```mermaid
graph TD
    Unit["Widget test<br/>theme + shell render"] --> Analyze["make lint<br/>flutter analyze"]
    Analyze --> Build["make build<br/>web bundle in build/web"]
    Build --> E2E["chain8-e2e<br/>Playwright operator journeys over BFF"]
```

- `make lint` runs the analyzer over the app.
- `make test` runs the widget tests (theme and shell render under the shared
  theme).
- `make build` produces `build/web`, which the app listing points at.
- `chain8-e2e` drives the deployed app through the browser and BFF only; it
  asserts the operator surface loads on the tenant origin and the tenant canary
  is refused.

## 10. Open Questions

- How the sidebar discovers each service's published pages at runtime: the
  platform's enrolled-services listing sits behind the `sys` service, which
  the application BFF blocks, so the sidebar carries the page tree compiled
  until a console-safe listing exists. The service registration remains the
  source of truth for every page definition and data endpoint.
- Whether a separate holder-facing app is built, and which operator views it
  shares.
- Which multi-party role assignment model each deployment uses beyond the
  declared listing roles.

