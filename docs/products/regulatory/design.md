---
title: "Chain8:Regulatory - Architecture (DDD)"
sidebar_label: "Architecture (DDD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-regulatory/edit/main/DESIGN.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Regulatory
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Regulatory - Detailed Design Document

## 1. Scope & Context

```mermaid
graph TD
    Node[Chain8:Node] -->|Finalized movements| Caller
    Reserve[Chain8:Reserve] -->|Valued closes| Caller
    Reviewer -->|Verified references and template| Caller
    Caller -->|Scoped inputs| Regulatory[Chain8:Regulatory]
```

```mermaid
graph TD
    subgraph Host[Caller process]
        Caller -->|Review inputs| Eligibility
        Caller -->|Period facts| Filing
        Caller -->|Calendar anchor| Clock
    end
```

These are input owners, not network dependencies. The library evaluates supplied data. It does not register an issuer, activate an asset, submit filings, send notices or erase records.

The service exposes its HTTP handlers, schema, registration printer and
OpenAPI document in the standard layout. The approval, filing, projection,
clock and retention decision core sits behind those handlers. External
submission and acknowledgment remain open.

## 2. Runtime Architecture

```mermaid
graph TD
    subgraph Reporting
        Scope -->|Exact match| Eligibility
        Scope -->|Period boundary| Filing
        Filing -->|Allowed metrics| PublicCopy
        Clock -->|Retention deadline| Retention[retention_elapsed]
    end
```

### Approval coverage

```mermaid
sequenceDiagram
    Caller->>Eligibility: eligible(scope, day, verified)
    alt Missing, expired, zero or wrong scope
        Eligibility-->>Caller: false
    else All classes covered through day
        Eligibility-->>Caller: true
    end
```

Require operator, issuer, registration, legal, custody, rail, signing, validator access and publication evidence. The expiry day is inclusive. Evidence authenticity and independence are caller obligations.

### Private schedule

```mermaid
sequenceDiagram
    Caller->>Filing: generate(scope, start, end, closes, events, accountant)
    alt Missing close, invalid evidence or non-increasing height
        Filing-->>Caller: None
    else Valid closed period
        Filing->>Filing: Deduplicate movements and sum resident units
        alt Conflicting ID, overflow or foreign scope
            Filing-->>Caller: None
        else Complete inputs
            Filing-->>Caller: Private schedule including breach count
        end
    end
```

The inclusive date range determines the exact number of distinct close keys. Every key must lie in range. Heights increase from a positive first height. Each close requires nonzero root, evidence and par, and a declared backing basis (`par`, `nav` or `quantity`). A breach is a day with reserve below checked supply times the pinned per-unit value on the asset's backing basis. Movement ID, residency and units must be positive. Only event-time residency matching the jurisdiction contributes to totals.

### Calendar decisions

```mermaid
sequenceDiagram
    Caller->>Clock: deadline(anchor)
    alt Calendar arithmetic exceeds range
        Clock-->>Caller: None
    else Representable day
        Clock-->>Caller: Trigger-relative or effective-day-relative date
    end
```

| Clock | Calculation |
|---|---|
| Incident, update, awareness | Anchor day |
| Complaint acknowledgment | Add the profile's `complaint_ack_days` |
| Complaint resolution | Add the profile's `complaint_resolution_days` |
| Fee notice | Subtract the profile's `fee_notice_days` |
| Standard change | Subtract the profile's `standard_change_days` |
| Data or location change | Subtract the profile's `data_change_days` / `location_change_days` |
| Annual and independent review | Add the profile's `annual_review_months` / `independent_review_months` |
| Retention | Add the profile's `retention_months` to cessation |

These are [rule profile](https://github.com/Chain8-dev/chain8/blob/main/design/stablecoin-regulatory-design.md) calculations, not legal determinations or scheduled jobs.

## 3. Data Model

```mermaid
erDiagram
    SCOPE ||--o{ MOVEMENT : bounds
    SCOPE ||--o{ APPROVAL : qualifies
    FILING ||--|{ CLOSE : retains
    FILING ||--o{ PUBLIC_COPY : projects
    MOVEMENT { int id date day int residency int units boolean redemption }
    CLOSE { int height string root int evidence int supply int par string basis int reserve }
```

```mermaid
stateDiagram-v2
    [*] --> Current
    Current --> Retained: cessation supplied
    Retained --> Held: legal hold
    Held --> Retained: hold released
    Retained --> Elapsed: strictly after deadline
```

The diagram represents a predicate over supplied facts. No cessation, an active
hold or an unrepresentable deadline yields false. No records are deleted. The
service persists these values in its own `regulatory` schema:

| Table | Purpose and visibility |
|---|---|
| `regulatory.jurisdictions` / `regulators` | Runtime jurisdiction and regulator registry, provisioned through the operator surface (the deployment regulatory profile), never hardcoded; env-scoped |
| `regulatory.rule_profiles` | Per-jurisdiction deadline profile (complaint clocks, notice windows, review cadence, retention horizon) per rule version; env-scoped; the only source of those windows |
| `regulatory.return_templates` | Approved return field set and captions in the jurisdiction's required languages per `(jurisdiction, asset, version)`; env-scoped |
| `regulatory.filing_obligations` | Active filing obligation per asset, jurisdiction, template and rule version |
| `regulatory.filing_runs` | Generated period run with dates, issued, redeemed, breaches, accountant reference, state and artifact reference; unique per `(asset, jurisdiction, period)` |
| `regulatory.incidents` | Incident notice with occurrence, description, impact, state and notification instant |
| `regulatory.significant_changes` | Change notice with category, effective day, due day from the jurisdiction profile, and state |
| `regulatory.policy_records` | Governance, risk, data-security and recovery policies with senior officer, summary, review and publication timestamps |
| `regulatory.complaints` | Complaint with receipt day, acknowledgment day, resolution day, outcome and corrective action |
| `regulatory.records` | Retention ledger with record class, cessation day, retain-until from the jurisdiction profile and hold flag |
| `regulatory.outbox` / `regulatory.audit_journal` | Producer and audit spill tables; ENABLE and FORCE RLS, drained by the shell relay and audit pusher |

## 4. API Surface

```mermaid
sequenceDiagram
    Caller->>Filing: publish(approved scope, allowed fields, template)
    alt Scope mismatch, empty set, different keys or blank caption
        Filing-->>Caller: None
    else Exact template
        Filing-->>Caller: PublicCopy with two captions per value
    end
```

`Issued`, `Redeemed` and `Breaches` are the only selectable fields. Caption
presence is checked, not the language or translation. The enrolled service
exposes these routes through the shell:

| Route | Gate and behavior |
|---|---|
| `GET /v1/health` | None. Returns `status`, `service`, `version` and `build` |
| `POST /v1/filings/{period}/generate` | `chain8:regulatory:filings:write`. Upserts a filing run per asset, jurisdiction and period; returns the run identity, state and totals. A malformed `period_start` or `period_end` is a 400 naming the field, never a database 500 |
| `POST /v1/filings/{id}/submit` | `chain8:regulatory:filings:write`. Marks a generated run as submitted with its artifact reference; an already submitted run returns 409 |
| `GET/POST /v1/incidents` | `chain8:regulatory:filings:read` / `chain8:regulatory:incidents:write`. Lists incidents or records one with occurrence, description and impact |
| `GET/POST /v1/changes` | `chain8:regulatory:filings:read` / `chain8:regulatory:changes:write`. Lists change notices or records one; the due day is computed from effective day and category (sixty days for data or location changes, seven otherwise) |
| `GET/POST /v1/complaints` | `chain8:regulatory:complaints:read` / `:write`. Lists complaints or records one with receipt day; `POST /v1/complaints/{id}/resolve` records resolution and corrective action |
| `GET/POST /v1/policies` | `chain8:regulatory:policies:read` / `:write`. Lists policy records or publishes a policy version with senior officer and summary |
| `GET/POST /v1/records` | `chain8:regulatory:records:read` / `:write`. Lists retention records or records a class with its cessation day and computes the five-year retain-until day |
| `POST /v1/records/{id}/hold` | `chain8:regulatory:records:write`. Places or releases a legal hold on a retention record |
| `POST /v1/internal/schedules/run` | `chain8:regulatory:schedules:write`. Internal Cron proxy-back entry; reports overdue complaints and other clock states for the tenant |

The enrolled service also serves the operator surface (SDUI,
[operator surface](#operator-surface)):

| Route | Gate and behavior |
|---|---|
| `GET /v1/admin/ui/{*page}` | Any regulatory read scope. SDUI page definition for `overview`, `filings`, `filings/new`, `incidents`, `incidents/new`, `changes`, `changes/new`, `complaints`, `complaints/new`, `policies`, `policies/new`, `records`, `records/new`, `registry` or `settings`; an unknown page returns 404. The route is a wildcard so nested two-segment page routes resolve |
| `GET /v1/admin/overview` | Any regulatory read scope. Posture counters: filing runs (total, submitted), open incidents, planned changes, open complaints and retention records |
| `GET /v1/admin/filings`, `GET /v1/admin/incidents`, `GET /v1/admin/changes`, `GET /v1/admin/complaints`, `GET /v1/admin/policies`, `GET /v1/admin/records` | The matching read scope. Row lists for each register |
| `GET /v1/admin/settings` | Any regulatory read scope. Read-only posture: environment, retention horizon and registry rule |
| `GET /v1/admin/registry/jurisdictions`, `GET /v1/admin/registry/rule-profiles` | `chain8:regulatory:filings:read`. Registered jurisdictions and their rule profiles |
| `POST /v1/admin/registry/seed` | `chain8:regulatory:filings:write`. Applies the deployment regulatory profile idempotently: jurisdictions, regulators, rule profiles, approved return templates and filing obligations; a row already registered is left as the operator left it |
| `POST /v1/admin/filings`, `POST /v1/admin/filings/{id}/submit` | `chain8:regulatory:filings:write`. Generate a filing run and submit a generated run through the public handlers |
| `POST /v1/admin/incidents`, `POST /v1/admin/changes`, `POST /v1/admin/complaints`, `POST /v1/admin/policies`, `POST /v1/admin/records` | The matching write scope. Record each entry through the public handler so the notice, complaint and retention clocks have one owner |
| `POST /v1/admin/records/{id}/hold`, `POST /v1/admin/records/{id}/release` | `chain8:regulatory:records:write`. Apply or release a legal hold through the public hold handler |

### Operator surface

The console is a rendering host: the service defines its admin pages in
`src/admin_ui.rs`, the console paints them through the shared `Sentin8SduiPage`,
and the sidebar entries are published by `admin_ui` in the registration so
`vertical enroll` writes them. Every write goes through the public handler, so
the notification, complaint and retention clocks and the five-year retention
horizon keep one owner; no operator page deletes a record. Every data read is
gated by the same Shield action as the public API and the operator surface
accepts no target environment from the caller. The SDUI data endpoints are
admin-relative (`/filings`); the renderer prepends `/v1/admin` itself.

### Request lifecycle - retention record and hold

```mermaid
sequenceDiagram
    participant O as Compliance operator
    participant R as Chain8:Regulatory
    participant DB as regulatory schema
    O->>R: POST /v1/records (asset, class, ceased_on)
    R->>R: verify identity and Shield gate
    R->>DB: BEGIN + set_tenant_context
    R->>DB: insert record with retain_until from the jurisdiction profile
    R-->>O: 200 with record identity and retain_until
    O->>R: POST /v1/records/{id}/hold (held)
    R->>DB: UPDATE held on the record
    R-->>O: 200 with hold state
```

`POST /v1/internal/schedules/run` is the Cron proxy-back entry for notice and
review clocks; it reports overdue complaints for the tenant and is idempotent
per schedule identity.

Generated filings, incidents, changes, complaints and policies are written to
`regulatory.outbox` for the shell relay; `publish` returns a public copy
without delivering it.

## 5. Cross-Cutting Concerns

### Authentication and authorization

Every enrolled regulatory route follows the platform pipeline: extract bearer
or workload certificate, verify via Sentin8:Auth, resolve tenant, apply the
feature gate, decide with Shield from live-resolved roles, set RLS context,
execute and emit audit. Bearer authentication wins; the workload certificate
is the fallback when no Authorization header is present. A delegated token
keeps the acting user in `act.sub`. An unresolved tenant is rejected.

Regulatory scopes are declared at enrollment: filing read and write, incident
write, change write, complaint write, policy read and write, and admin UI
where provided. Each action has its own authority; a holder filing a complaint
does not receive policy or filing administration. No service mints a token,
session or JWKS document.

### Tenant resolution and RLS

`env_id` is the tenant key. Every regulatory table is ENABLE and FORCE RLS
with an explicit `env_id` filter, and `set_tenant_context` is awaited on the
same connection and transaction as the query. The role
`chain8_regulatory_service` has no `BYPASSRLS` and owns only the `regulatory`
schema plus declared reads. Complaint rows are holder-scoped in addition to
tenant-scoped. Registry rows (rule profiles, jurisdictions,
return templates, obligations) are runtime data provisioned through the
operator surface, never code constants.

### Idempotency and exactly-once effects

A filing generation is serialized per scope and period. A duplicate movement
identity counts once; a conflicting duplicate disqualifies the schedule; a
duplicate close for the same period is idempotent. A notice or complaint
action carries its own stable identity. The outbox row id is the Bus produce
key, and consumers deduplicate on that key.

### Evidence and trust boundaries

Approval evidence is supplied by the issuer and operator with an explicit
reference and expiry. A rule version is an externally reviewed profile; the
service does not establish legal authority. The filing includes private
accountant and close evidence; the public projection can select only the
allowed metric fields and approved captions. Scope equality is not Shield
authorization, and a projection does not prove that a regulator accepted the
document. Submission status and acknowledgment remain external facts.

No private key or credential is accepted or stored. Filing artifacts are
stored by reference through Sentin8:Storage; the regulatory row holds the
reference, not the binary content.

### Audit journaling and TLS

Every accepted approval check, filing generation, notice, complaint action,
policy publication and retention change writes the regulatory domain row,
`regulatory.audit_journal` and `regulatory.outbox` in one transaction. A
failed audit write aborts the domain transaction. The shell pushes audit rows
to Sentin8:Sys `POST /v1/audit`; a Sys outage delays delivery without losing
local intent. TLS is post-quantum exclusive via `sentin8-tls`.

### Health, scaling and observability

The shell provides `GET /v1/health` (no bearer) with `status`, `service`,
`version`, `build` and, when metrics are enabled, `active_connections`.
Captain probes it for placement and rolling replacement. Domain readiness is
expressed by outcomes: an incomplete period blocks filing, a missing or
expired approval blocks activation, and an active legal hold prevents
retention disposal. Health does not claim those business conditions are met.

Captain owns process count and busy/idle scaling. Generation is serialized per
scope and period in PostgreSQL so two workers cannot produce conflicting
filings for the same period. Handlers are stateless between requests.
Database access uses the shared capped pool, defaulting to three connections
per process. Backpressure returns 503 before intake or 202 for accepted work;
no unbounded queue is created.

The shell initializes tracing and error metrics, exports OpenTelemetry when
configured and publishes the regulatory Stat property. Domain signals include
filing periods generated or blocked, notice deadlines, open complaints and
retention holds. Logs identify the tenant, asset, period and outcome, never
credentials, bearer tokens or unnecessary complaint detail.

### Drain and upgrade

`upgrade-instance` starts the replacement, waits for it to become active and
drains the old process through the traffic gauge. A generated filing, notice,
complaint action or retention state commits atomically with its audit and
outbox intent; unrelayed outbox rows survive for the next relay. A worker
stopping during generation leaves the retained period and original residency
for the replacement to regenerate; no monetary or filing state depends on
process memory.

## 6. Failure Modes & Recovery

```mermaid
flowchart TD
    Generate -->|Invalid period| Reject
    Reject -->|Obtain corrected source evidence| Generate
    Generate -->|Complete| Filing
    Crash["process crash"] -->|committed period and evidence| Regenerate
    Drain["upgrade-instance"] -->|"traffic gauge drain"| Regenerate
```

```mermaid
sequenceDiagram
    Caller->>Filing: Regenerate from retained period and original residency
    alt Missing evidence persists
        Filing-->>Caller: No schedule
    else Complete facts
        Filing-->>Caller: Recomputed private schedule
    end
    Caller->>Filing: publish(approved scope, allowed fields, template)
    alt Missing caption or wrong fields
        Filing-->>Caller: No public copy
    else Exact approved template
        Filing-->>Caller: Captions and values only
    end
```

- **Missing day or invalid close.** Generation rejects the period; no partial
  filing is produced and the missing period is recovered, not substituted.
- **Expired or missing approval.** Activation is blocked; the reason remains
  inspectable.
- **Conflicting duplicate movement.** The period is rejected rather than
  double-counted or silently corrected.
- **Conflicting rule version.** The scope mismatch rejects the filing.
- **Failed public projection.** The private schedule remains private and no
  substitute copy is returned.
- **Process crash.** Committed evidence, approvals, obligations and audit
  persist; regeneration uses the retained period and original residency.
- **External authority unavailable or acknowledgment absent.** The service
  records submission intent and never claims receipt it did not observe.
- **Retention hold or current evidence.** Expiry returns false; no deletion
  occurs.
- **Pool saturation or policy misconfiguration.** Requests fail fast or the
  process refuses startup.
- **Outbox or Sys outage.** Rows stay local and drain on recovery.

No automatic replay, dead-letter queue or submission receipt exists inside the
library. The enrolled service uses the platform outbox relay and Bus DLQ, and
external submission remains an owner-observed fact. Never substitute the
private schedule after a failed projection.

## 7. Concurrency & Performance Model

```mermaid
graph LR
    Caller -->|One synchronous generation| Filing
    Filing -->|Ordered iteration| Closes
    Filing -->|ID lookup per movement| Seen
    Worker -->|period serialization| Filing
    Filing -->|outbox row| Bus["Sentin8:Bus"]
```

Memory scales with period length and distinct movement IDs. Ordered lookups
grow logarithmically. The evaluator has no task queue, shared pool or cache;
the enrolled service serializes generation per scope and period in PostgreSQL
and uses the shared capped pool. Backpressure rejects an oversized or
incomplete period before acceptance rather than buffering it indefinitely.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

No inferred registration, mixed rule versions, unchecked monetary totals or
default disclosure. Breaches remain reportable. Duplicate movements count
once; conflicting duplicates disqualify a schedule. A missing day blocks
reporting. Private accountant evidence cannot be selected for disclosure. An
active hold or current evidence prevents retention expiry. The evaluator
contains no unsafe blocks.

## 9. Testing Strategy

```mermaid
graph TD
    Browser[No publication UI] -->|Not exercised| External[External submission]
    External -->|Local fixtures only| Unit[Approvals, filing, disclosure, clocks and holds]
    Integration[Enrolled regulatory service, not yet present] -->|Pinned period and approval fixtures| Unit
    E2E[UI-only BFF journeys, not yet present] -->|Compliance operator views| Integration
```

`make test-regulatory` checks decision behavior: approval coverage, complete
periods, event-time residency, duplicate handling, disclosure restrictions,
clocks and holds. `make test-journal` verifies tenant isolation and
restart-safe persistence of the shared journal. It cannot verify regulator
acceptance, real-world evidence provenance or delivery times. Browser E2E,
when added, must use only the browser and the BFF proxy.

## 10. Open Questions

How is movement completeness certified independently of close completeness?
Which authority binds the approved template to the exact private filing and
records receipt? Which authenticated evidence source supplies approvals and
translations per jurisdiction? Which service entry point and registration
printer expose this core as the enrolled `chain8-regulatory` binary, and how
will obligations, notices, complaints, policies and retention state persist
across restarts?
