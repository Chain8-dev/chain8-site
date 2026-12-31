---
title: "Chain8:Reserve - Architecture (DDD)"
sidebar_label: "Architecture (DDD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-reserve/edit/main/DESIGN.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Reserve
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Reserve - Detailed Design Document

## 1. Scope & Context

```mermaid
graph TD
    Node[Chain8:Node] -->|Finalized exposure| Caller
    Custodian -->|Position evidence| Caller
    Caller -->|Supplied facts| Reserve[Chain8:Reserve]
```

```mermaid
graph TD
    subgraph Host[Caller process]
        Caller -->|Pin| Close
        Caller -->|Valuation| Close
        Close -->|Verdict| Caller
    end
```

The evaluator owns the comparison, not custody, block finality, scheduling or permission to mint. The context edges describe input provenance, not active connections.

The service exposes its HTTP handlers, schema, registration printer and
OpenAPI document in the standard layout. The close and valuation decision core
sits behind those handlers. The authenticated custodian interface remains an
open integration.

## 2. Runtime Architecture

```mermaid
graph TD
    subgraph Close
        Pin -->|Supply times par| Required
        Positions -->|Eligible and unencumbered| Sum
        Sum -->|Checked value| Compare
        Required -->|Circulating liability| Compare
        Compare -->|Verdict with evidence| Revisions
    end
```

```mermaid
sequenceDiagram
    Caller->>Close: new(pin)
    alt Invalid scope, empty eligibility or overflow
        Close-->>Caller: Invalid or Overflow
    else Valid exposure
        Close-->>Caller: Incomplete close
    end
```

Scope identifiers, day, cutoff, height, par and root must be nonzero. Currency consists of uppercase letters. The backing basis on a pinned close is one of `par`, `nav` or `quantity`. The eligible class set cannot contain zero. Both the required backing and the required backing plus reserved debt must fit the amount type. The `par` is the per-unit value on the asset's backing basis: par for a stablecoin, net asset value or spot value for another asset type ([asset types](https://github.com/Chain8-dev/chain8/blob/main/design/asset-types.md)).

```mermaid
sequenceDiagram
    Caller->>Close: record(pin, valuation)
    alt Different pin or valuation scope
        Close-->>Caller: Conflict
    else Identical latest valuation
        Close-->>Caller: Prior verdict without append
    else Invalid identifier, stale version, reused evidence or overflow
        Close-->>Caller: Error without append
    else New evidence
        Close-->>Caller: Append result and return verdict
    end
```

## 3. Data Model

```mermaid
erDiagram
    CLOSE ||--|| PIN : fixes
    PIN ||--|| SCOPE : identifies
    CLOSE ||--o{ REVISION : preserves
    REVISION ||--|| VALUATION : evaluates
    VALUATION ||--o{ POSITION : contains
    REVISION ||--|| VERDICT : records
    POSITION { int class int value boolean encumbered }
```

```mermaid
stateDiagram-v2
    [*] --> Incomplete
    Incomplete --> Breached: below par
    Incomplete --> Covered: at least par
    Breached --> Covered: correction covers par
    Covered --> Breached: correction below par
```

Each accepted revision can also leave the verdict class unchanged. A rejected
revision never replaces an accepted assessment. The service persists these
values in its own `reserve` schema, with tenant isolation on every table:

| Table | Purpose and visibility |
|---|---|
| `reserve.asset_types` | The asset-type rule row per `(env_id, asset_id)`: the type name, backing basis, redemption basis, mint evidence, income class and denomination the mechanism reads; env-scoped. The deployment profile seeds the classified types; an asset type is a row, not a code path |
| `reserve.classes` | An asset's reserve classes as named rows per `(env_id, asset_id, class_id)`: code, label and whether the class counts toward par coverage; env-scoped. The asset's eligible class set is derived from these rows, never sent by a caller |
| `reserve.closes` | Pinned exposure per `(env_id, asset_id, day)`: cutoff, currency, custody account, block height and root, supply, par (the per-unit value on the backing basis), backing basis, reserved claims and the eligible class list derived at pin time from `reserve.classes` |
| `reserve.positions` | Custodian positions for one evidence version: class, value and encumbered flag; env-scoped |
| `reserve.valuations` | Accepted valuation revisions per `(asset_id, day)` with version, evidence, eligible value, verdict, shortfall and headroom; unique per `(asset_id, day, evidence)` |
| `reserve.par_checks` | Recorded outcome per asset-day-version for audit and event alignment |
| `reserve.attestations` | Custodian attestation metadata: asset, day, evidence, digest and credential reference; env-scoped |
| `reserve.outbox` / `reserve.audit_journal` | Producer and audit spill tables; ENABLE and FORCE RLS, drained by the shell relay and audit pusher |

## 4. API Surface

| Route | Gate and behavior |
|---|---|
| `GET /v1/health` | None. Returns `status`, `service`, `version` and `build` |
| `GET /v1/par-checks?asset_id=&day=` | `chain8:reserve:checks:read`. Returns the latest accepted verdict, or `incomplete` with version zero when no valuation exists |
| `POST /v1/valuations` | `chain8:reserve:checks:write`. Locks the close row, recomputes eligible value from unencumbered positions in the close's eligible class set, derives shortfall or headroom, and inserts the valuation; a duplicate version returns 409. A position naming a class the asset has not registered is refused |
| `GET /v1/attestations/latest?asset_id=&day=` | `chain8:reserve:attestations:read`. Returns the latest evidence reference, credential reference and digest |
| `POST /v1/closes` | `chain8:reserve:checks:write`. Pins the immutable close for an asset-day from a finalized node close: cutoff, currency, account, height, 32-byte state root, supply, the per-unit value on the backing basis and the backing basis (`par`, `nav` or `quantity`), and reserved claims. The eligible class list is read from `reserve.classes`; an asset with no eligible class returns 422. An identical replay is accepted; different facts under the same asset-day return 409 |
| `POST /v1/attestations` | `chain8:reserve:checks:write`. Records a custodian attestation digest and credential reference; the credential value is never stored |
| `POST /v1/internal/schedules/run` | `chain8:reserve:schedules:write`. Internal Cron proxy-back entry for the daily per-asset backing check; reports incomplete closes for the tenant |

The enrolled service also serves the operator surface (SDUI,
[operator surface](#operator-surface)):

| Route | Gate and behavior |
|---|---|
| `GET /v1/admin/ui/{*page}` | Any reserve read scope. SDUI page definition for `overview`, `closes`, `valuations`, `classes`, `attestations`, `valuations/new`, `attestations/new` or `settings`; an unknown page returns 404. The route is a wildcard so nested two-segment page routes resolve |
| `GET /v1/admin/overview` | `chain8:reserve:checks:read`. Reserve posture counters: pinned closes, covered/breached/incomplete verdicts and attestations |
| `GET /v1/admin/closes`, `GET /v1/admin/valuations` | `chain8:reserve:checks:read`. Pinned closes (with the per-unit value and the backing basis) and recorded valuations with eligible value, verdict, shortfall and headroom |
| `GET /v1/admin/attestations` | `chain8:reserve:attestations:read`. Attestation rows with evidence reference, hex digest and credential reference; the credential value is never stored |
| `GET /v1/admin/classes` | `chain8:reserve:checks:read`. The asset's registered reserve classes with code, label and eligibility |
| `GET /v1/admin/settings` | `chain8:reserve:checks:read`. Read-only posture: environment, par-test contract and credential-reference rule |
| `POST /v1/admin/classes/seed` | `chain8:reserve:checks:write`. Applies the deployment reserve-class profile idempotently: a class already registered is left as the operator left it |
| `POST /v1/admin/valuations`, `POST /v1/admin/attestations` | `chain8:reserve:checks:write`. Form submissions record through the public handlers; eligible value is computed server-side from the supplied positions against the close's eligible class set. A valuation form supplies one position per line as `position_id,class_id,value[,encumbered]` |

### Operator surface

The console is a rendering host: the service defines its admin pages in
`src/admin_ui.rs`, the console paints them through the shared `Sentin8SduiPage`,
and the sidebar entries are published by `admin_ui` in the registration so
`vertical enroll` writes them. The daily backing test stays per asset at the
day-close block height - no operator page aggregates a cross-asset surplus -
and every data read is gated by the same Shield action as the public API. The
SDUI data endpoints are admin-relative (`/closes`); the renderer prepends
`/v1/admin` itself.

```mermaid
sequenceDiagram
    Caller->>Close: record(pin, valuation)
    Caller->>DB: SELECT close ... FOR UPDATE
    alt unknown close
        Close-->>Caller: 404
    else valid close
        Close->>Close: eligible = sum(unencumbered positions in classes)
        Close->>Close: required = supply * par
        alt eligible < required
            Close->>DB: insert breached with shortfall
        else eligible >= required
            Close->>DB: insert covered with headroom
        end
    end
```

### Request lifecycle - close pinning and valuation

```mermaid
sequenceDiagram
    participant N as Chain8:Node
    participant R as Chain8:Reserve
    participant DB as reserve schema
    N-->>R: finalized day close at height H
    R->>DB: INSERT reserve.closes ON CONFLICT DO NOTHING
    alt identical replay
        R-->>R: accept without change
    else different facts for same asset-day
        R-->>R: 409 conflict
    end
    R->>DB: SELECT close ... FOR UPDATE
    R->>R: sum unencumbered positions in eligible classes
    R->>R: compare eligible value with supply * par
    R->>DB: INSERT reserve.valuations (version, evidence, verdict)
```

A close is pinned once; a later correction must be a newer version with fresh
evidence and the same original pin. The verdict derivation is the same pure
function used by the core `Close::record`, so the database and the unit tests
agree on the breach and headroom figures.

The service emits `chain8:reserve:par:checked` and
`chain8:reserve:par:breached` through its local outbox; a missing or rejected
valuation remains incomplete and blocks issuance. The shell relay publishes
the outbox rows to Sentin8:Bus with the row id as the produce key.

## 5. Cross-Cutting Concerns

### Authentication and authorization

Every enrolled reserve route follows the platform pipeline: extract bearer or
workload certificate, verify via Sentin8:Auth, resolve tenant, apply the
feature gate, decide with Shield from live-resolved roles, set RLS context,
execute and emit audit. Bearer authentication wins; the workload certificate
is the fallback when no Authorization header is present. The daily close is
triggered by Sentin8:Cron with an M2M identity. An unresolved tenant is
rejected, never defaulted.

Reserve scopes are declared at enrollment: attestation read and check write,
plus any admin UI scope. The daily schedule is a certificate-bound workload.
No service mints a token, session or JWKS document.

### Tenant resolution and RLS

`env_id` is the tenant key. Every reserve table is ENABLE and FORCE RLS with
an explicit `env_id` filter and `set_tenant_context` awaited on the same
connection and transaction as the query. The role `chain8_reserve_service`
has no `BYPASSRLS` and owns only the `reserve` schema plus declared reads.
Platform UUIDs are not truncated into protocol environment numbers or asset
identifiers; an approved operator mapping resolves the signed scope before
dispatch.

### Idempotency and exactly-once effects

Expected close identity is environment, asset, day, cutoff and currency. A
duplicate request for the same close is idempotent and returns the same
result. A late statement with newer evidence appends a revision; the same
evidence is a replay; a lower version or reused evidence under different
values is refused. The outbox row id is the Bus produce key.

### Evidence and trust boundaries

The reserve receives supply at the pinned height from Chain8:Node and custody
positions from the qualified custodian or its approved evidence source. It
does not independently prove a custody balance; that provenance belongs to the
custodian interface and the approved credential reference. Credentials are
secret references; no credential value is stored in a reserve table, log or
artifact. An attestation response that does not bind the asset, account,
cutoff and evidence identity cannot be accepted as a valuation.

### Audit journaling and TLS

Every accepted valuation, breach, incomplete assessment and correction writes
the reserve domain row, `reserve.audit_journal` and `reserve.outbox` in one
transaction. A failed audit write aborts the domain transaction. The shell
pushes audit rows to Sentin8:Sys `POST /v1/audit`; a Sys outage delays
delivery without losing local intent. TLS is post-quantum exclusive via
`sentin8-tls`, and the service port is reached only through the platform
ingress.

### Health, scaling and observability

The shell provides `GET /v1/health` (no bearer) with `status`, `service`,
`version`, `build` and, when metrics are enabled, `active_connections`.
Captain probes it for placement and rolling replacement. A reserve process
can be healthy while a day is incomplete or breached; those are business
states reported by the backing check, not liveness failures. An incomplete or
breached close withholds issuance permission.

Captain owns process count and busy/idle scaling. Evaluations serialize per
asset, day and close version in PostgreSQL so two workers cannot append
conflicting revisions for the same close. API handlers are stateless between
requests. Database access uses the shared capped pool, defaulting to three
connections per process. Backpressure returns 503 before intake or 202 for an
accepted close evaluation; no unbounded queue is created.

The shell initializes tracing and error metrics, exports OpenTelemetry when
configured and publishes the reserve Stat property. Domain signals include
expected closes, incomplete closes, breaches, late corrections and evidence
age. Logs identify the tenant, asset, day and outcome, never credentials,
bearer tokens or unnecessary position detail.

### Drain and upgrade

`upgrade-instance` starts the replacement, waits for it to become active and
drains the old process through the traffic gauge. An accepted valuation or
correction is committed atomically with its audit and outbox intent; an
unrelayed outbox row remains for the next relay. A worker that stops during a
close leaves the original pin and any accepted revisions in the database for
the replacement to resume; no monetary state depends on process memory.

## 6. Failure Modes & Recovery

```mermaid
flowchart TD
    Incomplete -->|Late evidence| Evaluate
    Evaluate -->|Rejected first valuation| Incomplete
    Evaluate -->|Accepted| History
    History -->|Higher version and fresh evidence| Evaluate
    Crash["process crash"] -->|committed pin and revisions| Rebuild
    Rebuild -->|original pin| Evaluate
    Drain["upgrade-instance"] -->|"traffic gauge drain"| Rebuild
```

```mermaid
sequenceDiagram
    Caller->>Close: Reconstruct using original pin
    loop Accepted revisions in order
        Caller->>Close: record(original pin, revision)
        alt Rejected revision
            Close-->>Caller: Stop reconstruction and investigate
        else Matching evidence
            Close-->>Caller: Recomputed verdict
        end
    end
```

- **Missing supply or close.** The assessment is incomplete; issuance stays
  blocked and the missing close is recovered rather than replaced.
- **Custodian unavailable or evidence malformed.** No valuation is accepted;
  the prior state remains and issuance stays blocked.
- **Wrong cutoff, asset, account or currency.** The valuation is refused with
  conflict or invalid and does not change history.
- **Late correct evidence.** A higher version with fresh evidence appends a
  correction; the original pin and earlier revisions remain.
- **Reused evidence with different values.** Rejected as a conflict.
- **Process crash.** The committed pin, revisions, audit and outbox persist.
  Reconstruction requires the retained original inputs.
- **Pool saturation or policy misconfiguration.** Requests fail fast or the
  process refuses startup; no permissive fallback exists.
- **Outbox or Sys outage.** Rows stay local and drain on recovery; consumers
  deduplicate on the row id.

No automatic crash recovery, relay or dead-letter queue exists inside the
library. The enrolled service uses the platform outbox relay and Bus DLQ. A
missing day cannot be replaced by the next close.

## 7. Concurrency & Performance Model

```mermaid
graph LR
    Caller -->|Exclusive access| Close
    Close -->|Scan history| Revisions
    Close -->|Filter and sum| Positions
    Cron -->|serialized by asset and day| Close
    Close -->|pinned supply| Node["Chain8:Node"]
    Close -->|credential reference| Custody["Qualified custodian"]
```

The evaluator has no task queue, lock table or connection pool of its own.
One call scans prior evidence IDs and tests class membership per position.
Memory grows with accepted inventories. The enrolled service serializes
revisions per asset, day and close identity and reads the node supply at the
pinned height before accepting a valuation.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

Only unencumbered positions in the pinned eligible class set count. A shortfall
equals the required backing (supply times the pinned per-unit value on the
asset's declared basis) minus eligible value. Otherwise headroom equals excess
over the required backing less reserved claims, floored at zero. `Covered` does not
certify that every outstanding claim is backed. Missing evidence is
incomplete, never zero reserve and never covered. A correction cannot move the
pin. No unsafe code is used.

## 9. Testing Strategy

```mermaid
graph TD
    Browser[No browser interface] -->|Outside scope| Custody[No live custody test]
    Custody -->|Pinned fixtures| Unit[Late evidence and asset isolation]
    Integration[Enrolled reserve service, not yet present] -->|Pinned node and custodian fixtures| Unit
    E2E[UI-only BFF journeys, not yet present] -->|Operator views| Integration
```

`make test-reserve` exercises the original pin, corrections, same-evidence
idempotency, stale or conflicting evidence and independent asset assessment.
`make test-journal` verifies tenant isolation and restart-safe persistence of
the shared journal. It does not validate a custodian signature or prove that
the input inventory is complete. Browser E2E, when added, must use only the
browser and the BFF proxy.

## 10. Open Questions

Which evidence store retains every revision across restarts? How is one
custody account's exclusive allocation attested across independently evaluated
assets? Which authenticated custodian interface and credential reference
supply the positions? Which service entry point and registration printer
expose this core as the enrolled `chain8-reserve` binary? See
[settlement integrity](https://github.com/Chain8-dev/chain8/blob/main/design/settlement-integrity.md).
