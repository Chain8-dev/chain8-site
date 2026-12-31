---
title: "Chain8:Node - Architecture (DDD)"
sidebar_label: "Architecture (DDD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-node/edit/main/DESIGN.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Node
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Node - Detailed Design Document

## 1. Scope & Context

```mermaid
graph TD
    Authorities[Issuer and reserve authorities] -->|Signed evidence| Caller
    Holder -->|Signed instructions| Caller
    Caller -->|Ordered block and votes| Node[Chain8:Node]
    Node -->|Certified tip or error| Caller
```

```mermaid
graph TD
    subgraph Host[Validator process]
        Chain -->|Execute| State
        Chain -->|Check membership| Committee
    end
    Chain -->|Intent and signing contract| VoteProvider
```

The node owns protocol decisions. Peer networking, authenticated operator access, bank evidence collection, durable history and signing keys are outside this library.

The service exposes its HTTP handlers, schema, registration printer and
OpenAPI document in the standard layout. The execution, certificate and voting
core sits behind those handlers. Durable block storage and peer transport
remain open.

## 2. Runtime Architecture

```mermaid
graph TD
    subgraph Execution
        Signed -->|Command and signatures| Apply[State.apply]
        Apply -->|Checked transitions| Candidate
        Candidate -->|Canonical state root| Header
    end
    subgraph Finality
        Header -->|Block identity| Vote[Chain.vote]
        Header -->|Recomputed identity| Commit[Chain.commit]
        Commit -->|Weighted signatures| Committee
    end
```

### Candidate execution

```mermaid
sequenceDiagram
    Caller->>State: execute(ordered block)
    State->>Candidate: Copy state and increment height
    loop Each signed command
        Candidate->>Candidate: Verify scope, sequence, authority and action
    end
    alt Any failure or overflow
        State-->>Caller: Error, original state unchanged
    else Complete block
        State-->>Caller: Replace candidate state and return root
    end
```

The state machine evaluates a candidate history, not a finality certificate.
Genesis binds the chain, environment, registry and trusted public keys.
The signed payload covers the complete typed command, actor, sequence,
rule version, chain, environment and expiry. Reject stale or repeated
commands. Ordered maps and fixed integer units define canonical state.
Reject an invalid block without advancing its height or consuming evidence.

The reserve authority signs time-bounded backing limits and confirmations
of reconciled payouts. It attests the matching custody debit. The issuer
attests the settled credit and authorizes the redemption receipt. Neither
can substitute for holder authorization. These attestations are trust
inputs, not independent evidence of external settlement. Keep bank and
identity details outside the state, using opaque references only.

See [settlement integrity](https://github.com/Chain8-dev/chain8/blob/main/design/settlement-integrity.md) sections 2-6.

### Lifecycle controls

```mermaid
stateDiagram-v2
    [*] --> Unadmitted
    Unadmitted --> Denied: deny
    Unadmitted --> Active: admit
    Active --> Frozen: freeze
    Frozen --> Active: unfreeze
    Active --> Closed: no balance or open debt
    Frozen --> Closed: no balance or open debt
```

Denial records an issuer decision against an unadmitted holder. Closing
an admitted account requires zero balances and no unsettled debt in the
tenant. Neither operation changes supply. Enforce one holder per entity
and one entity per holder across assets.

```mermaid
sequenceDiagram
    Caller->>State: Reserve-signed DayClose
    alt Skipped day, non-increasing cutoff or later same-asset operation
        State-->>Caller: Reject block
    else Valid marker
        State->>State: Pin exposure and expire backing limit
        Caller->>State: Valuation for closed day
        alt Wrong day, cutoff or height
            State-->>Caller: Reject valuation
        else Matching pin and valid revision
            State-->>Caller: Updated backing facts
        end
    end
```

The reserve authority closes successive calendar ordinals in increasing
cutoff order. A close is the last operation for that asset in its block.
It pins supply and unsettled debt, invalidates the previous snapshot and
requires the next valuation to sign the matching day, cutoff and height.
An external calendar worker is responsible for proposing the close.

### Certified history

```mermaid
sequenceDiagram
    Caller->>Chain: commit(round, block, successor, votes)
    Chain->>State: Re-execute against finalized parent
    Chain->>Committee: Verify distinct precommits
    alt Invalid block, duplicate, wrong signature or insufficient weight
        Chain-->>Caller: Reject without tip change
    else Quorum
        Chain-->>Caller: Advance tip and apply successor for next height
    end
```

`Chain` owns the finalized execution state. The block identity binds chain, tenant,
height, parent, current epoch and validator set, optional successor
set, ordered signed messages and resulting execution root. Votes bind the round separately, so the same candidate can be proposed again. Require distinct
ML-DSA-65 precommits exceeding two thirds of configured weight. Only the
current quorum can authorize a successor set; activation is at the next
height. Recompute the proposal locally on commit, including on restart.
The certificate verifier consumes votes; it is not a validator signer.

### Validator voting

```mermaid
sequenceDiagram
    Caller->>Chain: vote(round, block, successor, step)
    Chain->>VoteProvider: Resolve member and recover position and lock
    Chain->>Committee: Check required prevote proof
    alt Stale position or insufficient proof
        Chain-->>Caller: Refuse vote
    else Allowed vote
        Chain->>VoteProvider: Compare and persist intent
        alt Storage failure
            Chain-->>Caller: Stop before signing
        else Durable intent
            Chain->>VoteProvider: Sign domain-separated bytes
            Chain-->>Caller: Verified member vote or signing error
        end
    end
```

For each locally executed candidate, authenticate prevotes separately from
precommits. A conflicting prevote requires a proof for that candidate from
a round strictly after the lock and before the proposal round. A precommit
requires a current-round prevote quorum. Abstention and timeout never clear
a lock. Recover the latest position and lock together, then compare and
append before calling the external signer. Only exact retries may reuse a
position. Reject a signature that does not verify under the member key.

## 3. Data Model

```mermaid
erDiagram
    CHAIN ||--|| STATE : finalizes
    CHAIN ||--|| COMMITTEE : authorizes
    STATE ||--|{ ASSET : scopes
    ASSET ||--o{ ACCOUNT : admits
    ASSET ||--o{ CLAIM : reserves
    ASSET ||--o{ DAY_CLOSE : pins
    ACCOUNT ||--o{ CLAIM : requests
    STATE ||--o{ FUNDING : consumes
```

```mermaid
stateDiagram-v2
    [*] --> Outstanding: holder burn plus issuer receipt
    Outstanding --> Reconciled: reserve confirms unused posting
    Reconciled --> [*]
```

Actor sequences and consumed funding identities span assets. Claims, accounts
and close ordinals are asset-local. The SDK defines [vote storage](https://github.com/Chain8-dev/chain8-sdk/blob/main/DESIGN.md#request-lifecycle---validator-vote-intent);
`VoteProvider` is an interface, not a database adapter.

The service persists state in its own `node` schema. Every table is ENABLE and
FORCE RLS on `env_id`:

| Table | Columns and constraints |
|---|---|
| `node.assets` | Primary key `(env_id, asset_id)` - asset ids are tenant-scoped like every other Chain8 row, so a second environment can register the same id; `asset_type` (the type rule: backing basis, redemption basis, mint evidence, income class - [asset types](https://github.com/Chain8-dev/chain8/blob/main/design/asset-types.md); `stablecoin` is the current type), the resolved `backing_basis` (`par`/`nav`/`quantity`), `redemption_basis` (`par`/`nav`/`in_kind`/`none`), `mint_evidence` (`fiat_posting`/`subscription`/`custody_attestation`/`in_kind_deposit`), `income_allowed` and `decimals` (0..18), `code`, `currency` (uppercase reference code), `par > 0` (the per-unit value on the type's backing basis), `fee_cap_bps` below 10000, issuer and reserve authorities (key references resolved by Sentin8:Keys), `status` (`draft`/`active`/`suspended`/`retired`), `rule_version`; unique per env and asset or code. Provisioned through the operator surface - the deployment asset profile or the register form - never seeded in code |
| `node.asset_types` | Primary key `(env_id, asset_type)` - the asset-type rule-profile rows: backing basis, redemption basis, mint evidence, income class and denomination. A new asset type is a row here, not a code path; the deployment profile seeds the six classified types. An asset row's rule must match its type's row |
| `node.accounts` | Primary key `(env_id, account_id)` - account ids are tenant-scoped; `entity_id`, residency, evidence, `status` (`pending`/`active`/`frozen`/`denied`/`closed`), reason; unique per env and account or entity |
| `node.balances` | Primary key `(env_id, asset_id, account_id)`, `units >= 0`, `updated_height` |
| `node.blocks` | Primary key `(env_id, height)`, parent and block identity (32 bytes), `state_root` (32 bytes), epoch, round, certificate JSONB, commit time; unique per env and block identity |
| `node.operations` | `env_id`, `operation_id`, `idempotency_key`, payload digest, kind, asset, actor, sequence, outcome (`pending`/`committed`/`rejected`), block height and error code; unique per env and idempotency key, and per env, kind, actor and sequence |
| `node.reserve_snapshots` | Primary key `(env_id, asset_id, version)`, through-height, eligible value, evidence and created height |
| `node.claims` | Primary key `(env_id, asset_id, claim_id)`, holder, gross and fee units, payout reference, deadline, settlement reference and created height |
| `node.day_closes` | Primary key `(env_id, asset_id, ordinal)`, cutoff, height, pinned supply and reserved claims |
| `node.vote_intents` | Primary key `(env_id, chain_id, validator_id, height, round, precommit)`, epoch and 32-byte block identity |
| `node.outbox` / `node.audit_journal` | Producer and audit spill tables, drained by the shell relay and audit pusher |

`node.outbox` has an insert-notification trigger on `node_outbox_changed`;
the role `chain8_node_service` owns the schema, has no `BYPASSRLS`, and its
search path is `node, public` so the shell relay and audit pusher address the
local tables.

## 4. API Surface

```mermaid
sequenceDiagram
    Caller->>State: Mint with funding and snapshot references
    alt Reused funding or insufficient eligible value
        State-->>Caller: Reject candidate
    else Within limit
        State-->>Caller: Credit holder and increase supply
    end
```

```mermaid
sequenceDiagram
    Caller->>State: Transfer signed by sender
    alt Frozen leg, invalid amount or insufficient balance
        State-->>Caller: No balance changes
    else Valid legs
        State-->>Caller: Debit and credit without changing supply
    end
```

```mermaid
sequenceDiagram
    Caller->>State: Redeem with holder signature and issuer receipt
    alt Invalid receipt, claim, funds or fee
        State-->>Caller: Reject burn
    else Valid request
        State-->>Caller: Reduce supply and reserve gross liability
    end
```

| Local entry point | Contract |
|---|---|
| `State::genesis` | Bind chain, environment, trusted keys and initial rules |
| `State::balance`, `exposure`, `close_at`, `root` | Read account units, supply and debt, historical pin or canonical digest |
| `State::execute` | Apply signed operations to candidate state; issuer controls account decisions, suspension and mint; reserve controls backing and closes |
| `Chain::new`, `state`, `tip` | Anchor at zero height and inspect certified state |
| `precommit_bytes`, `vote`, `commit` | Encode, authorize a member vote or verify a certificate |

The enrolled service exposes these HTTP routes through the shell:

| Route | Gate and behavior |
|---|---|
| `GET /v1/health` | None. Returns `status`, `service`, `version` and `build` |
| `GET /v1/accounts/{id}/balance` | `chain8:node:accounts:read`. Returns all asset balances for the account from `node.balances` |
| `GET /v1/supply?asset_id=&at_height=` | `chain8:node:supply:read`. Sums units updated up to the requested height, or the current max block height, and sums open claims created up to that height |
| `GET /v1/day-closes?asset_id=&day=` | `chain8:node:blocks:read`. Returns the pinned close from `node.day_closes`, or 404 |
| `GET /v1/blocks/{height}` | `chain8:node:blocks:read`. Returns the height, hex state root, hex block identity and epoch, or 404 |
| `POST /v1/genesis` | `chain8:node:genesis:write`. Validates ML-DSA-65 verifying keys and asset rules, builds the genesis state and stores the zero-height snapshot and root; a second genesis returns 409 |
| `POST /v1/blocks` | `chain8:node:blocks:write`. Decodes the hex-encoded canonical command bytes and actor or receipt signatures, loads the latest `node.state_snapshots` row, executes every operation atomically, computes the block identity, verifies the presented validator certificate against `node.validator_set` for the epoch, and persists the new snapshot, block header and audit entry |
| `POST /v1/validator-sets` | `chain8:node:validators:write`. Validates each ML-DSA-65 key and upserts the epoch membership with weight |
| `POST /v1/operations` | `chain8:node:operations:write`. Requires `idempotency-key`, hashes the body, inserts `node.operations` and returns the operation identity; a different body under the same key returns 409 |
| `GET /v1/operations/{id}` | `chain8:node:operations:read`. Returns the stored operation kind, asset, actor, sequence, outcome, block height and error code |
| `GET /v1/state-root/{height}` | `chain8:node:blocks:read`. Returns the canonical state root and block identity at one snapshot height, or 404 |
| `POST /v1/votes` | `chain8:node:votes:write`. Records a validator vote intent under the same high-water ordering as the journal: exact replay is accepted, a conflicting block at the same position or a stale position returns 409 |

The enrolled service also serves the operator surface (SDUI,
[operator surface](#operator-surface)):

| Route | Gate and behavior |
|---|---|
| `GET /v1/admin/ui/{*page}` | Any node read scope. Returns the SDUI page definition for `overview`, `assets`, `assets/new`, `accounts`, `blocks`, `operations`, `operations/new`, `validators`, `votes` or `day-closes`; an unknown page returns 404. The route is a wildcard so nested two-segment page routes resolve |
| `GET /v1/admin/overview` | `chain8:node:supply:read`. Settlement posture counters: committed blocks, snapshots, operations (total, pending, rejected) and active validators |
| `GET /v1/admin/assets` | `chain8:node:blocks:read`. Asset registry rows from `node.assets` |
| `POST /v1/admin/assets` | `chain8:node:blocks:write`. Registers one asset row from the form: the asset type and its resolved rule (backing basis, redemption basis, mint evidence, income class, decimals), code, reference currency, per-unit value, fee cap, issuer and reserve authority references and rule version. A repeated asset id returns 409; a new asset starts in `draft` |
| `POST /v1/admin/assets/seed` | `chain8:node:blocks:write`. Applies the deployment asset profile idempotently; an asset already registered is left as the operator left it |
| `POST /v1/admin/assets/{id}/activate`, `/suspend`, `/retire` | `chain8:node:blocks:write`. Status transitions only: draft and suspended activate, active suspends, and any non-retired asset retires. Retirement is final; an impossible transition returns 409 |
| `GET /v1/admin/accounts` | `chain8:node:accounts:read`. Admitted account rows from `node.accounts` |
| `GET /v1/admin/blocks` | `chain8:node:blocks:read`. Committed block headers with hex block, root and epoch |
| `GET /v1/admin/operations`, `POST /v1/admin/operations` | `chain8:node:operations:read` / `:write`. Lists operation intake rows; the form submission records through the public `accept_operation` and redirects to the operations page |
| `GET /v1/admin/validators`, `GET /v1/admin/votes` | `chain8:node:blocks:read`. Validator set and vote-intent rows |
| `GET /v1/admin/day-closes` | `chain8:node:blocks:read`. Pinned day-close exposure rows |

### Operator surface

The console is a rendering host: the service defines its admin pages in
`src/admin_ui.rs`, the console paints them through the shared `Sentin8SduiPage`,
and the sidebar entries are published by `admin_ui` in the registration so
`vertical enroll` writes them. Every data read is gated by the same Shield
action as the public API; the operator surface adds no second gate, accepts no
target environment from the caller, and never writes state except through the
public intake handler. The SDUI data endpoints are admin-relative (`/overview`);
the renderer prepends `/v1/admin` itself.

### Request lifecycle - block commit

```mermaid
sequenceDiagram
    participant O as Issuer or holder
    participant N as Chain8:Node
    participant DB as node schema
    participant V as Validator set
    O->>N: POST /v1/blocks (hex operations and certificate)
    N->>N: verify identity and Shield gate
    N->>DB: BEGIN + set_tenant_context
    N->>DB: SELECT latest node.state_snapshots
    N->>N: decode command bytes and ML-DSA-65 signatures
    N->>N: execute candidate atomically on a clone
    N->>N: compute block identity and state root
    N->>DB: load epoch validator set
    N->>V: verify distinct weighted precommits over block message
    alt invalid operation or insufficient quorum
        N-->>O: 422 or 403, previous snapshot untouched
    else valid certificate
        N->>DB: insert snapshot, block row and audit journal
        N-->>O: 200 with height, state root and block identity
    end
```

The commit path is a single database transaction: the state is executed on a
clone, the new snapshot is inserted at `height + 1`, the block row binds parent
and block identities and the state root, and the operation outcome is advanced
only after a valid certificate. A rejected command leaves the previous
snapshot untouched.

### Error mapping

| Protocol error | HTTP status | Meaning |
|---|---|---|
| `Invalid` | 422 | Wrong chain, environment, rule version or expiry, or malformed operation |
| `Unauthorized` | 403 | Actor key, issuer receipt or authority role did not verify |
| `Sequence` | 422 | Actor sequence is not exactly the next value |
| `Account` | 422 | Unadmitted, frozen or denied account, duplicate entity or non-empty closure |
| `Funds` | 422 | Insufficient balance |
| `Overflow` | 422 | Checked arithmetic or backing calculation overflowed |
| `Backing` | 422 | Reused funding, stale valuation or backing permission invalid |
| `Duplicate` | 422 | Funding posting or settlement reference already consumed |
| `Fee` | 422 | Fee above the asset cap or invalid fee calculation |
| `Encoding` | 400 | Canonical bytes are malformed or noncanonical |
| `Quorum` | 403 | Certificate does not exceed two thirds of validator weight |

Every route verifies identity with bearer-first, certificate-fallback
authentication before the Shield gate. `chain8:operation:v1` authenticates
commands. `chain8:block:v1` binds ordered command digests, signatures and
receipt presence to the header. `chain8:prevote:v1` and `chain8:precommit:v1`
separate steps. The local outbox and audit journal are written by the service
and drained by the shell relay and audit pusher.

## 5. Cross-Cutting Concerns

### Authentication and authorization

Every enrolled node route follows the platform pipeline: extract bearer or
workload certificate, verify via Sentin8:Auth, resolve tenant, apply the
feature gate, decide with Shield against live-resolved roles, set RLS context,
execute and emit audit. Bearer authentication wins; a workload certificate is
the fallback when no Authorization header is present. A delegated token keeps
the acting user in `act.sub`. An unresolved tenant is rejected, never guessed.

Node authority scopes are declared at enrollment, not hardcoded in platform
SQL. Reads use `chain8:node:accounts:read`, `chain8:node:supply:read`,
`chain8:node:operations:read` and `chain8:node:blocks:read`. Mutations use the
matching transfer, mint, redemption and account-admin scopes. The protocol's
ML-DSA-65 authority signature is a second, domain-level check: it authorizes
the monetary action itself, while Shield authorizes the operator request.

```mermaid
sequenceDiagram
    participant C as BFF or workload
    participant N as Chain8:Node
    participant A as Sentin8:Auth
    participant SH as Shield
    participant DB as PostgreSQL node schema
    C->>N: HTTPS request (bearer or client cert, signed command)
    N->>A: verify identity and token type
    alt invalid token or unresolved tenant
        N-->>C: 401 or 403, no state change
    else authenticated
        N->>SH: live policy decision for node action
        alt denied
            N-->>C: 403 from Shield
        else allowed
            N->>DB: BEGIN + set_tenant_context(env)
            N->>DB: idempotency lookup and candidate check
            DB-->>N: original result or candidate accepted
            N-->>C: result with block identity or pending operation ID
        end
    end
```

### Tenant resolution and RLS

The node schema is env-scoped. Every table is ENABLE and FORCE RLS with an
`env_id` policy and explicit `WHERE env_id = $N` filters. The node role
`chain8_node_service` has no `BYPASSRLS` and owns only `node` plus its declared
reads. `set_tenant_context` is awaited on the same connection and transaction
as the query. The `chain8-sdk` journal verifies `sentin8_current_env_id()`
matches the requested tenant before inserting and rejects a mismatch.

Platform tenant UUIDs are not truncated into protocol environment numbers.
The signed protocol command carries its own environment and asset identifiers;
an explicitly approved operator mapping resolves them before dispatch. The
request body never chooses the tenant context.

### Idempotency and exactly-once effects

A client operation carries an idempotency key. Repeating it returns the
original request identity and outcome instead of applying a second effect. The
intake row records actor, key, payload digest, operation identity and result.
A conflicting payload under the same key returns 409.

At protocol level, a funding posting is consumed once across assets and a
settled posting used to reconcile a claim is consumed once. The evidence kind a
mint must carry is the asset's declared `mint_evidence`; the reference is consumed
once, and the funding set is keyed by the evidence reference rather than by a
fixed bank ledger. A burned claim creates a gross obligation; only a matching
reserve-confirmed reconciliation can release it. The outbox row id is the Bus
produce key.

### The key boundary

The node stores validator public keys and authority public keys only. Private
keys are resolved by the platform signing boundary, `sentin8:keys`: the
validator registers its voting key and the issuer and reserve authorities
register their keys by role and label, and a signature is requested over the
canonical operation or precommit bytes. The platform secret store is the
reference plane, not a signing oracle. `VoteProvider::recover`, `persist` and
`sign` separate durable intent storage from signing. A missing boundary or a
failed signature stops the vote; there is no software-key fallback.

### Audit journaling

Every committed operation and account transition writes the node domain row,
`node.audit_journal` and `node.outbox` in one transaction. A failed audit write
aborts the domain transition. The shell pushes local audit rows to
Sentin8:Sys `POST /v1/audit`; a Sys outage delays delivery without losing the
local intent. The shared SDK `Owner::append` implements this single-statement
chain under tenant control.

### TLS posture

Ingress terminates post-quantum TLS in-process through `sentin8-tls` in
exclusive mode: X25519MLKEM768 key exchange, ML-DSA-65 certificate signatures
and an SLH-DSA-SHA2-128s root, with no classical fallback. Sentin8:Proxy is
the single ingress; the TLS layer injects authoritative `X-Sentin8-*` context
headers and strips caller-supplied copies. An unresolvable host is rejected.

### Deterministic finality and day close

A block is final only with a quorum certificate: distinct validator identities
holding strictly more than two thirds of configured weight, matching chain,
environment, height, parent, round and epoch. There is no reorg past
finality. The day-close marker is reserve-authorized, closes successive
calendar ordinals in increasing cutoff order and is the last operation for
that asset in its block. It pins supply and unsettled debt, invalidates the
previous snapshot and requires the next valuation to sign the exact day,
cutoff and close height.

### Confidentiality and public surface

Committed balances and counterparties are visible to the holder's own call,
the issuer and the validator set as replicated state. One holder cannot see
another's counterparties through the chain API. The public surface is
aggregate supply, day-close state root and the operation record the regulator
is entitled to. Full replication does not provide balance confidentiality;
that limit is explicit.

### Rate limiting and abuse

The platform edge provides request-rate and bot protection. The node bounds
mutations per account and operation family. The daily redemption limit during
a reserve-market liquidity shortfall is a product-level policy state with a
reason and disclosure reference, not merely a transport throttle.

### Health, scaling and observability

The shell provides `GET /v1/health` (no bearer) with `status`, `service`,
`version`, `build` and, when metrics are enabled, `active_connections`.
Captain probes it for placement, restart and rolling replacement. Consensus
readiness is not a health claim: a node with an unavailable vote journal or
signer refuses to sign, and a missing quorum prevents finality while the
process remains live.

Captain owns process count and busy/idle scaling. The node is horizontally safe
for read and intake handlers because state is in PostgreSQL. For signing, one
validator identity must map to one active process: `Chain` is an exclusive
mutator, `Validator::record` takes a transaction advisory lock on tenant,
chain and validator, and a restarted node recovers the last intent and
same-height lock before signing. Duplicate processes for one validator
identity are an operator error, not a supported scaling mode.

Database access uses the shared capped pool (default three connections per
process), never a connection per request. Candidate cost includes cloning and
serializing state, checking operations and verifying every supplied vote;
cross-asset identity and debt checks inspect other accounts and claims. No
performance figure is claimed before measurement against realistic state.

The shell initializes tracing and error metrics, exports OpenTelemetry when
configured, flushes the request counter and publishes the node Stat property.
Domain telemetry covers committed height, round outcome, pending operations,
intent append failures, signer failures and outbox backlog. Logs never contain
private keys, bearer tokens or unnecessary holder details.

### Drain and upgrade

`upgrade-instance` starts the replacement, waits for it to become active and
drains the old process through the traffic gauge. During drain, an intake
transaction commits or rolls back as one unit; a vote intent is durably
written before its signature returns; an unrelayed outbox row remains for the
next relay. Consensus state, committed height and the vote lock live in the
database, not only in process memory.

## 6. Failure Modes & Recovery

```mermaid
flowchart TD
    Persist -->|Failed| Stop
    Persist -->|Committed| Sign
    Sign -->|Interrupted| Recover
    Recover -->|Exact retry| Persist
    Recover -->|Conflicting position| Stop
    Drain["upgrade-instance"] -->|"active_connections drain"| Swap["replace after drain"]
    Swap --> Recover
```

- **Process crash mid-transaction.** The database transaction rolls back the
  domain row, audit row and outbox row together. No partial block or partial
  admission is visible.
- **Signer interruption.** The intent is already durable. Recovery reads the
  same intent and lock and retries only the identical position; a different
  block at that position is refused.
- **Journal unavailable.** The validator does not sign and does not treat a
  missing journal as empty history.
- **Round timeout or partition.** No quorum means no advance. The lock is
  preserved, an unresolved operation remains pending with its request identity,
  and the caller queries that identity instead of assuming failure.
- **Equivocation.** Conflicting votes at the same height, round and step are
  retained as evidence and excluded from the effective epoch by the operator.
- **State-root divergence.** The node refuses a candidate whose computed root
  differs from the committed parent. Replay from the last verified block is
  required; divergence is a node defect, never a silent fork.
- **Bus or Sys outage.** The local outbox and audit intent remain durable and
  drain on recovery; downstream consumers deduplicate on the row id.
- **Pool saturation.** The capped pool queues bounded work; requests fail fast
  or return pending rather than opening unbounded connections.
- **Vote provider failure.** `Chain::vote` returns before calling the signer
  when persistence fails. A provider fixture verifies signer attempts stay
  zero on storage failure.

```mermaid
sequenceDiagram
    Caller->>Chain: Rebuild from genesis and ordered certificates
    alt Invalid parent or certificate
        Chain-->>Caller: Stop at last verified tip
    else Verified replay
        Chain->>VoteProvider: Recover tip and same-height lock before voting
        VoteProvider-->>Chain: Stored intents or error preventing signature
    end
```

The node library does not implement peer transport, automatic catch-up, relay
retry or dead-letter queue. The enrolled service reuses the platform outbox
relay and Bus DLQ; those are platform contracts, not node code.

## 7. Concurrency & Performance Model

```mermaid
graph LR
    Caller -->|Exclusive commit| Chain
    Chain -->|Copy and hash| Candidate
    Chain -->|Sequential checks| Committee
    Caller -->|Advisory lock, compare-and-append| Journal["node.vote_intents"]
    Journal -->|durable intent before signature| Signer["external signer"]
```

`Chain` is the exclusive in-process mutator of finalized state. Consensus
serializes by height and validator identity; two final blocks at one height are
impossible. Execution handlers are stateless between requests and read from the
database.

Candidate cost includes cloning and serializing state, checking operations and
verifying each supplied signature. Cross-asset identity and debt checks inspect
other accounts and claims. The vote journal serializes per tenant, chain and
validator with a transaction advisory lock, so competing signers cannot both
advance the same position. No network tasks, channels or connection pools are
created by the node library; the enrolled service uses the shared capped pool.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

Only mint and redeem change supply. A mint carries the settled evidence its
asset's rule profile requires (a fiat posting for a stablecoin, a subscription
or custody attestation for another type) and that evidence reference is
consumed once across assets; a redeem gross is the per-unit value on the declared
redemption basis and a rule with `redemption = none` refuses a redeem. Required
backing includes post-mint supply times that per-unit value plus all reserved
claims, and no asset surplus offsets another asset's deficit.
Fee limits round down to whole units. Duplicate validator keys cannot add
voting power. Exactly two thirds cannot finalize. A closed account has no
balance and no open claim. A day close is the last operation for its asset in
its block. A conflicting vote is refused after restart. Insecure defaults
rejected include an empty validator set, a mint without evidence, a transfer
with an unadmitted or frozen leg, a reused funding reference, a reorg past
finality and a missing signing boundary. No unsafe blocks or classical
signature fallback are used.

## 9. Testing Strategy

```mermaid
graph TD
    Network[No live validator network] -->|Local histories| Settlement[Signed settlement integration tests]
    Settlement -->|Controlled provider and committee| Unit[Lock, replay and quorum tests]
    JournalDB[Isolated PostgreSQL journal] -->|Restart and isolation checks| Unit
    E2E[BFF UI suite, not yet present] -->|Operator journeys| Settlement
```

`make test-node` covers monetary boundaries, rejection atomicity, lifecycle,
the SDK transfer fixture, quorum, signer interruption, rotation and vote-lock
recovery. `make test-journal` covers tenant isolation and restart persistence
under the restricted service role in a disposable PostgreSQL container.
Provider fixtures do not prove network liveness or independent custody. The
browser E2E layer is not yet implemented; it must remain UI-only through the
BFF when added.

## 10. Open Questions

How does a validator authenticate a peer and recover certified blocks after a
partition? Where are blocks, certificates and operator evidence retained for
durable replay? What performance and confidentiality limits follow from
retaining the full replicated history? Which service entry point and
registration printer will expose the current core as the enrolled
`chain8-node` binary?
