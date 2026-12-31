---
title: "Chain8:Issuer - Architecture (DDD)"
sidebar_label: "Architecture (DDD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-issuer/edit/main/DESIGN.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Issuer
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Issuer - Detailed Design Document

## 1. Scope & Context

```mermaid
graph TD
    Bank8 -->|Owner facts via caller| Caller
    Node[Chain8:Node] -->|Final burn via caller| Caller
    Caller -->|Verified inputs| Issuer[Chain8:Issuer]
    Issuer -->|Decision only| Caller
```

```mermaid
graph TD
    subgraph Host[Caller process]
        Caller -->|Protocol terms| Claim
        Caller -->|Bank UUIDs and decimals| Bank[bank]
    end
```

The caller owns authentication, evidence acquisition and durable dispatch. No network edge, database table or event subscription belongs to this library.

The service exposes its HTTP handlers, schema, registration printer and
OpenAPI document in the standard layout. The funding, redemption and Bank8
evidence decision core sits behind those handlers. Asynchronous owner workers
and the live Bank8 lookup contract remain open.

## 2. Runtime Architecture

```mermaid
graph TD
    subgraph Issuer
        Claim -->|Exact comparison| Instruction
        Transfer -->|Expected clearing accounts| Leg
        Leg -->|Check batch and line| Posting
    end
```

### Funding

```mermaid
sequenceDiagram
    Caller->>Leg: confirmed(expected posting, header, lines)
    alt Accepted complete batch with one matching line
        Leg-->>Caller: Confirmed credit
    else Wrong account, amount, currency or status
        Leg-->>Caller: Reject evidence
    end
```

`Leg::confirmed` requires non-nil posting and line IDs, distinct non-nil accounts, a positive exact amount, uppercase denomination and a parseable completion timestamp. `Instruction::matched_posting` separately requires a nonzero protocol posting and equality of all terms. Neither check consumes the funding reference; the node enforces uniqueness.

### Redemption

```mermaid
sequenceDiagram
    Caller->>Claim: request(terms, currency, intake day, calendar)
    alt Unsupported route or missing day
        Claim-->>Caller: None
    else Complete calendar
        Claim-->>Caller: Requested with original due day
        Caller->>Claim: burned(height, terms)
        alt Matching nonzero height
            Caller->>Claim: dispatch()
            Claim-->>Caller: Original instruction, now Reconciling
        else Conflicting evidence
            Claim-->>Caller: false, no transition
        end
    end
```

Count eligible dates strictly after intake. Missing calendar entries and date overflow fail intake. `escalate` compares the supplied day to the original due day even before a burn.

## 3. Data Model

```mermaid
erDiagram
    CLAIM ||--|| INSTRUCTION : retains
    CLAIM ||--|| PHASE : occupies
    CLAIM { date due int burn }
    INSTRUCTION { int environment int asset int reference int source int beneficiary string currency int minor }
```

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Ready: matching burn
    Ready --> Reconciling: dispatch
    Reconciling --> Reconciling: unknown or mismatch
    Reconciling --> Ready: exact ConfirmedUnpaid
    Reconciling --> Settled: exact Settled posting
    Settled --> [*]
```

These are also the in-memory decision values used by the service. The service
persists them in its own `issuer` schema, with tenant isolation on every table:

| Table | Purpose and visibility |
|---|---|
| `issuer.requests` | Durable intake for mint and redemption, with `idempotency_key`, `payload_digest`, kind, asset, actor, payload and state; env-scoped and unique per `(env_id, kind, idempotency_key)` |
| `issuer.claims` | Redemption claim projection: immutable terms (amount, fee, reference currency, payout basis), due day, burn height, payout reference, phase and settlement reference; env-scoped and holder-scoped. Currency, payout basis (`par`, `nav`, `in_kind` or `none`) and fee come from the projection body, never a fixed currency |
| `issuer.payouts` | Payout dispatch record with scheme, transfer ID, posting ID, amount, currency and status (`pending`, `posted`, `failed`, `cleared`); env-scoped |
| `issuer.funding` | Verified or rejected bank funding evidence with posting reference and evidence JSON; env-scoped |
| `issuer.mint_receipts` | One receipt per `(env_id, asset_id, posting_ref)` recording the committed block height; env-scoped |
| `issuer.daily_limits` | Per-asset, per-day limit with reason, disclosure reference and active flag; env-scoped |
| `issuer.outbox` / `issuer.audit_journal` | Producer and audit spill tables; ENABLE and FORCE RLS, drained by the shell relay and audit pusher |

Repeating the same burn height and terms returns success without resetting the
phase. A different height fails. `issuer.requests` enforces idempotent intake,
and `issuer.claims` records the immutable payout terms used for every lookup.

## 4. API Surface

The enrolled service exposes these routes through the shell, each gated by
Shield and the named scope:

| Route | Gate and behavior |
|---|---|
| `GET /v1/health` | None. Returns `status`, `service`, `version` and `build` |
| `POST /v1/redemptions` | `chain8:issuer:redemptions:write`. Requires `idempotency-key`; hashes the request body; inserts `issuer.requests`; returns 202 with `request_id` or 409 on a different replay |
| `POST /v1/mints` | `chain8:issuer:mints:write`. Same durable-intake contract for a mint request |
| `GET /v1/requests/{id}` | `chain8:issuer:requests:read`. Returns the stored request kind, asset, actor, payload, state and error code |
| `GET /v1/claims/{id}` | `chain8:issuer:requests:read`. Returns claim terms, fee, the redemption basis (`par`, `nav`, `in_kind` or `none`), reference currency, due day and phase |
| `POST /v1/daily-limits` | `chain8:issuer:limits:write`. Upserts a per-asset, per-day limit with reason and disclosure reference. A malformed `day` is a 400 naming the field, never a database 500 |
| `GET /v1/daily-limits` | `chain8:issuer:requests:read`. Reads the recorded limit state for an asset-day, or 404 |

The enrolled service also serves the operator surface (SDUI,
[operator surface](#operator-surface)):

| Route | Gate and behavior |
|---|---|
| `GET /v1/admin/ui/{*page}` | `chain8:issuer:requests:read`. SDUI page definition for `overview`, `requests`, `mints/new`, `redemptions/new`, `claims`, `funding`, `limits`, `limits/new` or `settings`; an unknown page returns 404. The route is a wildcard so nested two-segment page routes resolve |
| `GET /v1/admin/overview` | `chain8:issuer:requests:read`. Issuance posture counters: requests per kind, open/reconciling/settled claims and verified funding |
| `GET /v1/admin/requests`, `GET /v1/admin/claims`, `GET /v1/admin/funding`, `GET /v1/admin/limits` | `chain8:issuer:requests:read`. Intake requests, redemption claims, funding references and daily limits |
| `GET /v1/admin/settings` | `chain8:issuer:requests:read`. Read-only posture: environment and the signing boundary |
| `POST /v1/admin/mints`, `POST /v1/admin/redemptions` | `chain8:issuer:mints:write` / `:redemptions:write`. Form submissions record through the public intake handlers and redirect to the requests page; the idempotency key is carried on the forwarded request |
| `POST /v1/admin/claims/{id}/dispatch`, `POST /v1/admin/claims/{id}/settle`, `POST /v1/admin/claims/{id}/unpaid` | `chain8:issuer:redemptions:write`. Row actions delegate to the public dispatch and reconcile handlers |
| `POST /v1/admin/limits` | `chain8:issuer:limits:write`. Upserts a daily limit through the public handler |

### Operator surface

The console is a rendering host: the service defines its admin pages in
`src/admin_ui.rs`, the console paints them through the shared `Sentin8SduiPage`,
and the sidebar entries are published by `admin_ui` in the registration so
`vertical enroll` writes them. Mint and redemption forms submit through the
public intake handlers, so the idempotency and fee-cap rules are enforced in
exactly one place; every data read is gated by the same Shield action as the
public API and the operator surface accepts no target environment from the
caller. The SDUI data endpoints are admin-relative (`/requests`); the renderer
prepends `/v1/admin` itself.
| `POST /v1/funding` | `chain8:issuer:mints:write`. Records a verified or rejected bank funding reference and posting identity |
| `POST /v1/mint-receipts` | `chain8:issuer:mints:write`. Records one receipt per asset and posting reference, reporting a replay on exact redelivery |
| `POST /v1/claims` | `chain8:issuer:redemptions:write`. Projects a finalized burn into `issuer.claims` with its original due day, payout reference, fee, payout basis and the asset's reference currency; an existing claim is returned without changing its phase. The reference currency is at least three uppercase letters; the payout basis must be `par`, `nav`, `in_kind` or `none` |
| `POST /v1/claims/{id}/dispatch` | `chain8:issuer:redemptions:write`. Locks the claim row and moves `ready` to `reconciling` exactly once, returning the payout reference; any other phase returns 409 |
| `POST /v1/claims/{id}/reconcile` | `chain8:issuer:redemptions:write`. Applies `settled` with a posting reference, `unpaid` back to `ready`, or `unknown` leaving the claim reconciling; a settled claim cannot reopen |
| `POST /v1/internal/schedules/run` | `chain8:issuer:schedules:write`. Internal Cron proxy-back entry for claim dispatch and reconciliation work |

```mermaid
sequenceDiagram
    Caller->>Transfer: new(terms, env, payer, payee, scheme, scale)
    alt Invalid identifiers, terms or scale
        Transfer-->>Caller: None
    else Valid request
        Transfer-->>Caller: Serializable body with stable key
        Caller->>Transfer: clearing_posting(response, clearing, posting, lines)
        alt Matching posted transfer and accepted credit
            Transfer-->>Caller: Clearing posting UUID
        else Missing or conflicting evidence
            Transfer-->>Caller: None
        end
    end
```

### Request lifecycle - claim dispatch and reconciliation

```mermaid
sequenceDiagram
    participant N as Chain8:Node
    participant I as Chain8:Issuer
    participant DB as issuer schema
    participant P as Bank8:Payments
    N-->>I: finalized burn event
    I->>DB: insert issuer.claims when absent (original due day)
    I->>DB: SELECT claim ... FOR UPDATE
    alt phase is ready
        I->>DB: UPDATE phase = reconciling
        I-->>P: POST /v1/transfers with immutable idempotency key
        alt response lost or status uncertain
            I->>P: lookup by original transfer key
            P-->>I: settled or confirmed unpaid
        end
    else phase is reconciling
        I-->>I: no second dispatch - query original terms
    end
```

A claim moves only through `requested`, `ready`, `reconciling` and `settled`.
`dispatch` requires `ready`, takes a row lock and moves the phase exactly once.
`reconcile` with `unpaid` returns the claim to `ready`, `settled` closes it, and
`unknown` leaves it reconciling; a settled claim cannot reopen.

The service emits domain events through its local outbox: mint requested and
completed, redemption requested, settled and failed, and daily-limit changed.
The shell relay publishes them to Sentin8:Bus with the row id as the produce
key. The inbound bank and node events listed in `BUSINESS.md` are registered at
enrollment.

### Bank8 owner contract

`POST /v1/transfers` uses an immutable tenant, asset and claim key. Bind
payee, payer account, scheme, currency and exact decimal amount. A posted
transfer without a posting ID is unresolved. A failed transfer can follow
a ledger timeout and is not proof of nonpayment. Match the posting ID,
completed accepted batch and sole posted instruction from the ledger's
posting and instructions endpoints. For issuance the credit goes to the
issuer funding account. For payment it goes to the scheme clearing account,
not directly to the holder. A clearing posting is not beneficiary receipt.
Retain UUIDs intact; never truncate them to obtain protocol references.

The body uses `payee_id`, `from_account_id`, `amount`, `currency`, `scheme` and `idempotency_key`. The key is `chain8:redeem:{env}:{environment}:{asset}:{reference}`. The expected batch is `payments-transfer-{transfer_id}`. Both status fields on the ledger side must be `accepted`. The caller must bind the response to its request; matching amounts alone cannot identify a claim.

## 5. Cross-Cutting Concerns

### Authentication and authorization

Every enrolled issuer route follows the platform pipeline: extract bearer or
workload certificate, verify via Sentin8:Auth, resolve tenant, apply the
feature gate, decide with Shield against live-resolved roles, set RLS context,
execute and emit audit. Bearer authentication wins; the workload certificate
is the fallback when no Authorization header is present. Cron and Bank8
verification workers present a certificate and no bearer. A delegated token
carries the acting user in `act.sub`. An unresolved tenant is rejected.

Issuer scopes are declared at enrollment, including mint request, request
read, redemption request and daily-limit write. A user requesting redemption
is authorized for their own tenant and operation; an issuer operator managing
limits or funding requires the matching operator role. No Chain8 service mints
a token, session or JWKS document.

### Tenant resolution and RLS

`env_id` is the tenant key. Every issuer table is ENABLE and FORCE RLS with
an explicit `env_id` filter, and `set_tenant_context` is awaited on the same
connection and transaction as the query. The role `chain8_issuer_service` has
no `BYPASSRLS` and owns only the `issuer` schema plus declared reads. A holder's
claim rows are holder-scoped in addition to tenant-scoped. Platform UUIDs are
not truncated into protocol environment numbers; an approved operator mapping
resolves the signed environment and asset before dispatch.

### Idempotency and exactly-once effects

Intake commits the request, payload digest, audit intent and outbox intent
before returning 202. Identical retries return the same request identity;
conflicting payloads under the same key return 409. Dispatch intent is
persisted before the transfer is sent. A claim in `Reconciling` cannot be
dispatched again; only an exact confirmed-unpaid result returns it to `Ready`.
The Bank8 transfer uses an immutable claim-scoped idempotency key. A funding
posting is matched once and consumed once by the node; the issuer does not
consume it early.

### Evidence and trust boundaries

The issuer accepts Bank8 posting and instruction facts, business calendar
dates and node finality evidence as inputs. It does not independently prove
that a bank record is authentic; that provenance comes from the owner API and
the platform workload certificate. A clearing credit proves value left the
issuer's account and reached the scheme clearing account; it does not prove
the beneficiary received it. The issuer records the distinction instead of
settling on a clearing credit alone.

No private key or credential is accepted or stored. A signing material
reference is a key identity at the platform signing boundary, `sentin8:keys`,
which produces the ML-DSA-65 authority signature over the canonical operation
bytes and never returns key material; the reference never appears in a table,
log or artifact.

### Audit journaling and TLS

Every request intake, state transition and payout result writes the domain
row, `issuer.audit_journal` and `issuer.outbox` in one transaction. A failed
audit write aborts the domain transaction. The shell pushes audit rows to
Sentin8:Sys `POST /v1/audit`; a Sys outage delays delivery without dropping
the local intent. TLS is post-quantum exclusive via `sentin8-tls`; Sentin8:BFF
forwards user requests and preserves the authenticated context.

### Health, scaling and observability

The shell provides `GET /v1/health` (no bearer) with `status`, `service`,
`version`, `build` and, when metrics are enabled, `active_connections`.
Captain probes it for placement and rolling replacement. Domain readiness is
expressed by claim state: an unresolved payout keeps a claim open, a missing
calendar blocks intake, a missing burn blocks dispatch and a missing funding
match blocks mint. Health never claims those business conditions are met.

Captain owns process count and busy/idle scaling. Intake handlers are
stateless between requests because the request and digest are committed before
the 202. Workers serialize per claim: only one worker moves a claim from
`Ready` to `Reconciling`, and `Settled` is terminal. A worker that crashes
after persisting dispatch but before sending leaves the claim reconciling, so
the replacement queries the original claim identity instead of blindly
retrying. Database access uses the shared capped pool, defaulting to three
connections per process.

The shell initializes tracing and error metrics, exports OpenTelemetry when
configured and publishes the issuer Stat property. Domain signals include open
claims, oldest unpaid claim, due-day breaches, uncertain payouts,
reconciliation outcomes and funding evidence rejections. Logs identify the
tenant, claim and outcome, never credentials, bearer tokens or unnecessary
holder details.

### Drain and upgrade

`upgrade-instance` starts the replacement, waits for it to become active and
drains the old process through the traffic gauge. During drain, intake commits
or rolls back atomically, a persisted dispatch is never lost, and a claim that
was already reconciling remains reconciling for the replacement to inspect.
The outbox row survives unrelayed for the next relay. No monetary decision
relies only on process memory.

## 6. Failure Modes & Recovery

```mermaid
flowchart TD
    Unknown -->|Original terms| Lookup
    Lookup -->|Inconclusive| Unknown
    Lookup -->|Exact unpaid| Ready
    Lookup -->|Exact settled| Settled
    Crash["worker crash before dispatch"] -->|persisted claim remains Ready| Dispatch
    Crash2["worker crash after dispatch"] -->|persisted phase Reconciling| Lookup
    Drain["upgrade-instance"] -->|"traffic gauge drain"| Resume["replacement resumes from database state"]
```

```mermaid
sequenceDiagram
    Caller->>Claim: lookup() while Reconciling
    Claim-->>Caller: Original instruction
    Caller->>Claim: reconcile(owner outcome)
    alt Timeout or mismatched terms
        Claim-->>Caller: Remain Reconciling
    else Definitive matching result
        Claim-->>Caller: Ready or Settled
    end
```

- **Lost response.** The claim stays `Reconciling`; the worker looks up the
  immutable original terms and retries only after an exact confirmed-unpaid
  result.
- **Process crash after dispatch is persisted.** The replacement sees
  `Reconciling` and queries; it does not send a second transfer.
- **Process crash before dispatch is persisted.** The claim remains `Ready`
  and a worker may dispatch once.
- **Missing burn or mismatched evidence.** The claim stays `Requested` and no
  payout is authorized.
- **Missing funding.** Mint is held for reconciliation; the node never sees a
  mint without a verified settled credit and reserve evidence.
- **Calendar gap or overflow.** Intake rejects; a missing business day is
  never guessed.
- **Settled claim receives late negative evidence.** The claim stays settled.
- **Bank or Node outage.** Requests are held or retried with the same
  idempotency key; no partial dispatch state becomes terminal.
- **Pool saturation.** Bounded work queues or fails fast; no unbounded
  connection or queue growth.
- **Policy or port misconfigured.** The shell refuses startup; no permissive
  fallback exists.
- **Outbox relay outage.** Rows remain unrelayed and drain on recovery;
  consumers deduplicate on the row id.

`lookup` returns original terms, not a bank query. The library has no local
retry timer, relay or dead-letter queue; the enrolled service uses Sentin8:Cron
for timing and the platform outbox relay for events.

## 7. Concurrency & Performance Model

```mermaid
graph LR
    Caller -->|Intake, persist, 202| Intake["issuer.requests"]
    Worker -->|Exclusive claim state| Claim
    Claim -->|Ordered date lookups| Calendar
    Worker -->|Idempotent transfer| Bank["Bank8:Payments"]
    Bank -->|Owner lookup| Worker
    Worker -->|Outbox event| Bus["Sentin8:Bus"]
```

The implementation has no worker, connection pool or queue. Calendar work
grows with elapsed dates, not only eligible days. Exclusive access to a claim
protects one instance; competing instances are prevented by the persisted
claim phase, the dispatch guard and the immutable Bank8 idempotency key.

The enrolled service runs intake synchronously for durable acceptance and
returns 202; Bank8 and Node verification run outside the request path. Backpressure
is explicit: when intake cannot persist, the request returns 503 before
acceptance. No unbounded in-memory queue holds a claim.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

No default currency, zero amount, self-payment, mismatched terms or blind
retry. `Settled` cannot reopen. A clearing credit is not beneficiary receipt.
A due day never resets. A burn and a funding posting are each consumed once.
No unsafe blocks are present in the decision code.

## 9. Testing Strategy

```mermaid
graph TD
    E2E[UI-only BFF journeys, not yet present] -->|Operator and holder flows| Integration[Enrolled service integration, not yet present]
    Integration -->|Live Bank8 owner test, not yet present| Unit[Funding, clearing, calendar and lost responses]
    JournalDB[Isolated PostgreSQL journal] -->|Tenant and restart checks| Unit
```

`make test-issuer` verifies exact terms, missing posting IDs, failed transfers,
wrong clearing accounts, deadline preservation and retry decisions.
`make test-journal` verifies tenant isolation and restart-safe persistence of
the shared journal. It does not prove recovery from unpersisted host memory or
a live Bank8 response. Browser E2E, when added, must use only the browser and
the BFF proxy.

## 10. Open Questions

Which authenticated lookup resolves a lost transfer response without a
transfer UUID? Which evidence proves beneficiary receipt for each scheme?
Which registry binds protocol references to owner UUIDs and the authoritative
business calendar? Which service entry point and registration printer expose
this core as the enrolled `chain8-issuer` binary, and how will claim state,
dispatch intent and reconciliation evidence persist across restarts? See
[settlement integrity](https://github.com/Chain8-dev/chain8/blob/main/design/settlement-integrity.md).
