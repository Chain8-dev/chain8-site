---
title: "chain8 SDK - Architecture (DDD)"
sidebar_label: "Architecture (DDD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-sdk/edit/main/DESIGN.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:SDK
SPDX-License-Identifier: Apache-2.0
-->

# Signed wire contract

Action tags 7 through 10 denote denial, account closure, day close and
valuation at a pinned close. They do not renumber existing operations.

Postcard encodes the domain and ordered payload as one tuple. Operation
variant indexes are append-only. Event envelopes bind the tenant, asset,
height, root and operation to the event identity. Verify canonical bytes
against a trusted public key and expected scope, never a caller-supplied
key inside the message. Signing belongs to the external key boundary.

## 1. Scope & Context

The SDK owns the shared client contract: canonical operation and event
encoding, signature and scope verification, journal, audit and outbox DDL for
the four Chain8 schemas, and the validator vote-intent table and operations.
It does not own identity, authorization, network transport, consensus liveness,
key custody, bank movement or the platform database. It is a contract library,
not a running service.

```mermaid
graph TD
    subgraph platform["Sentin8 platform"]
        AUTH["Sentin8:Auth"]
        SHELL["Sentin8:Shell<br/>tenant context helper"]
        POLICY["Shield"]
    end
    subgraph chain8["Chain8 consumers"]
        NODE["Chain8:Node"]
        ISS["Chain8:Issuer"]
        RES["Chain8:Reserve"]
        REG["Chain8:Regulatory"]
        CLIENT["Settlement client"]
    end
    subgraph sdk["Chain8:SDK"]
        WIRE["Wire, Action, Command, Event"]
        JOURNAL["Owner, Entry, Append"]
        VOTE["Validator, Intent"]
    end
    PG[("PostgreSQL 18<br/>chain8 database")]
    CLIENT -->|"typed message"| WIRE
    NODE & ISS & RES & REG -->|"typed message"| WIRE
    NODE & ISS & RES & REG -->|"journal append"| JOURNAL
    NODE -->|"vote recover and record"| VOTE
    JOURNAL -->|"set_tenant_context + checked env_id"| SHELL
    VOTE -->|"set_tenant_context + checked env_id"| SHELL
    JOURNAL -->|"FORCE RLS / owner schema"| PG
    VOTE -->|"FORCE RLS / node.vote_intents"| PG
    NODE & ISS & RES & REG -->|"verify identity and policy"| AUTH
    NODE & ISS & RES & REG -->|"step-5 policy"| POLICY
```

## 2. Runtime Architecture

### Signed wire contract

```mermaid
sequenceDiagram
    participant S as Signer and sender
    participant V as Verifier or receiver
    participant Wire as Chain8 SDK
    S->>Wire: encode (domain, typed command)
    Wire-->>S: canonical bytes
    S->>S: sign bytes
    S->>V: typed message and signature
    V->>Wire: decode and check scope
    alt wrong domain, scope, key, trailing bytes or tampered field
        Wire-->>V: None, reject message
    else canonical and valid signature
        Wire-->>V: verified typed message
    end
```

Postcard encodes the domain and ordered payload as one tuple. Operation variant
indexes are append-only; tags 7 through 10 are denial, account closure, day
close and valuation, and existing tags are not renumbered. Verification checks
the expected scope (chain, environment, asset), re-encodes the typed value to
reject noncanonical or appended bytes, and verifies the signature against a
caller-supplied trusted public key. The payload limit is 1 MiB. Signing belongs
to the external key boundary.

### Request lifecycle - journal append

```mermaid
sequenceDiagram
    participant S as Chain8 service
    participant SDK as Owner::append
    participant DB as PostgreSQL
    S->>SDK: append(pool, env, entry)
    SDK->>SDK: validate non-nil ids and object payload
    SDK->>DB: BEGIN
    SDK->>DB: await set_tenant_context(env)
    SDK->>DB: SELECT sentin8_current_env_id()
    alt tenant mismatch or unresolved context
        SDK-->>S: Protocol error, rollback
    else tenant confirmed
        SDK->>DB: insert journal on conflict do nothing
        alt inserted
            SDK->>DB: insert audit_journal and outbox in same statement chain
            SDK-->>S: Inserted after commit
        else duplicate event identity
            SDK->>DB: compare actor, type and payload
            SDK-->>S: Replayed or Conflict
        end
    end
```

The integration gate initializes an isolated socket-only cluster with the
platform tenant helpers and a fresh role set for each invocation. It creates
the non-bypass service roles, applies each owner's DDL twice to verify
idempotence, and runs the append under the restricted role.

### Request lifecycle - validator vote intent

```mermaid
sequenceDiagram
    participant N as Chain8 validator
    participant SDK as Validator
    participant DB as node.vote_intents
    participant Sign as External signer
    N->>SDK: recover(pool)
    SDK->>DB: advisory lock, read latest intent and lock
    DB-->>SDK: tip and lock or empty
    SDK-->>N: latest intent and same-height precommit lock
    N->>SDK: record(pool, expected tip, next intent)
    SDK->>DB: advisory lock, compare tip and order
    alt conflicting, stale or epoch regression
        SDK-->>N: Conflict, no insert
    else identical retry
        SDK-->>N: Replayed
    else valid advance
        SDK->>DB: insert intent and commit
        SDK-->>N: Inserted
        N->>Sign: sign exact block bytes
        Sign-->>N: ML-DSA-65 signature
        N->>N: verify signature under member key
    end
```

## 3. Data Model

```mermaid
erDiagram
    JOURNAL ||--|| AUDIT_JOURNAL : "same tenant and event"
    JOURNAL ||--|| OUTBOX : "same tenant and event"
    JOURNAL { uuid env_id pk uuid event_id pk uuid actor_id string event_type jsonb payload }
    AUDIT_JOURNAL { uuid env_id pk uuid event_id pk uuid actor_id timestamp recorded_at }
    OUTBOX { uuid env_id pk uuid event_id pk timestamp relayed_at }
    VOTE_INTENTS { uuid env_id pk int chain_id pk int validator_id pk int height pk int round pk boolean precommit pk int epoch bytea block_id }
```

```mermaid
stateDiagram-v2
    [*] --> Unrelayed: journal and audit inserted
    Unrelayed --> Relayed: outbox relay marks relayed_at
    Relayed --> [*]
```

Every table is ENABLE and FORCE RLS with a policy on
`env_id = sentin8_current_env_id()`. The service role receives only schema
usage, select and insert plus outbox `relayed_at` update; the node role also
receives select and insert on `node.vote_intents`. No role has `BYPASSRLS`,
and no service receives another service's schema grant. Platform tenant UUIDs
are not truncated into protocol IDs. The signed environment is resolved through
an explicit operator-approved mapping before dispatch; the request body never
sets tenant context.

## 4. API Surface

There are no HTTP routes, event subscriptions, admin UI pages or OpenAPI
entries in the SDK. The exported surface is library calls:

| Surface | Contract |
|---|---|
| `Action`, `Command`, `Event`, `Scope` | Typed canonical wire values |
| `Wire::verified` | Check bytes, signature, domain and scope |
| `Owner::ddl` | Render DDL for one owner schema from the closed enum |
| `Owner::append` | Append journal, audit and outbox in one checked tenant transaction |
| `Validator::recover` | Read latest intent and same-height precommit lock |
| `Validator::record` | Compare-and-append an external signer's next vote intent |

```mermaid
sequenceDiagram
    participant Service as Chain8 service
    participant Bus as Sentin8:Bus
    participant Consumer as Subscriber
    Service->>Service: COMMIT domain row + outbox row
    Service->>Bus: relay POST /v1/produce with row id
    Bus-->>Consumer: SSE consume
    Consumer->>Consumer: handle idempotently
    Consumer-->>Bus: ACK or NACK to retry and DLQ
```

Outbox rows are delivered at least once with the same stable identity. The SDK
writes the row; the platform shell owns relay, retry and DLQ.

## 5. Cross-Cutting Concerns

### Authentication and authorization

The SDK performs no authentication itself. Callers verify a bearer token or
workload certificate through Sentin8:Auth and decide with Shield before
calling it. `Scope` verifies a protocol message's chain, environment and asset
but is not a policy decision and does not prove the signer's current roles.
No secret, token or private key is accepted.

### Tenant resolution and RLS

`Owner::append`, `Validator::recover` and `Validator::record` each start a
transaction through the shared `tenant` helper: validate the tenant is not
nil, begin a transaction, await `sentin8::shell::set_tenant_context`, read
`sentin8_current_env_id()` and reject a mismatch before any write. The helper
is transaction-local and shares the connection with every dependent statement.
The SDK does not silently default an unresolved context.

### Idempotency and exactly-once effects

An exact replay of a tenant-local event identity returns `Replayed` without
writing a second journal, audit or outbox row. Different actor, type or
payload under that identity returns `Conflict`. A vote intent identical to the
stored position returns `Replayed`; a different block at the same position,
a lower or equal position and an epoch change inside one height are refused.

### Audit journaling and TLS

The journal, audit and outbox write is one SQL CTE chain in one transaction, so
a failed audit or outbox insert rolls back the journal row. The SDK does not
terminate TLS; its callers use post-quantum TLS exclusively through
`sentin8-tls`.

### Health, scaling and observability

There is no service process or health endpoint; the SDK is linked into a
consumer. Its database work uses the caller's capped pool and holds one
connection per operation. Journal and vote rows are the durable state that
supports restart recovery and observability; the caller emits tracing,
metrics and Stat telemetry. No in-memory cache or global lock exists.

### Drain and upgrade

A consumer's drain finishes or rolls back its open transaction; committed
journal, audit, outbox and vote-intent rows survive. An uncommitted vote intent
is not a vote because a signature only follows a committed record. No state is
held only in SDK memory.

## 6. Failure Modes & Recovery

```mermaid
flowchart TD
    Append -->|tenant mismatch| Reject["Protocol error, rollback"]
    Append -->|audit or outbox failure| Rollback["CTE transaction rolls back"]
    Append -->|commit ok, relay down| Row["outbox row remains unrelayed"]
    Recover -->|journal unavailable| Stop["Validator refuses to sign"]
    Recover -->|conflict or stale| Refuse["No insert, stop signing"]
    Recover -->|exact retry| Sign["Sign same position only"]
    Drain["consumer upgrade-instance"] -->|"rollback or finish transaction"| Durable["persisted journal and vote state"]
```

| Failure | Behaviour | Recovery |
|---|---|---|
| Tenant mismatch or nil tenant | Protocol error before write | Fix mapping; never default the tenant |
| Duplicate identity with different bytes | Conflict, no second row | Inspect original event; do not overwrite |
| Audit or outbox insert failure | Whole journal transaction rolls back | Retry with the same event identity |
| Outbox relay outage | Row remains unrelayed, retried by shell | Relay drains on recovery |
| Validator storage failure | No signature is requested | Restore storage; never treat as empty history |
| Conflicting or stale vote position | Conflict or protocol error | Recover tip and lock, investigate evidence |
| Epoch change inside one height | Conflict | Stop and inspect validator evidence |
| Pool saturation | Operation waits on bounded pool or fails | Restart or drain; no unbounded growth |

Recovery ownership: the platform shell owns the outbox relay and retry budget;
Sentin8:Bus owns redelivery and DLQ; the SDK owns compare-and-append rules and
never hides a conflict.

## 7. Concurrency & Performance Model

```mermaid
graph LR
    Consumer -->|one connection per append| Pool["caller capped PgPool"]
    Pool -->|transaction advisory lock| Vote["node.vote_intents"]
    Append -->|single CTE statement| Journal["journal, audit, outbox"]
    Validator -->|advisory lock key| LockKey["env, chain, validator"]
```

Journal appends rely on the composite primary key and one statement for
atomicity; concurrent appends for one identity serialize on the key and one
wins, with the other reading `Replayed` or `Conflict`. Vote intent operations
take a transaction advisory lock derived from tenant, chain and validator, so
two signers cannot both advance the same position. No process-wide lock holds
across `.await`. The SDK does not size or own the pool; the caller provides the
platform capped pool.

## 8. Invariants, Insecure-Defaults Rejected, Unsafe Rationale

Canonical bytes are domain separated and operation variant indexes are
append-only. An event in another environment cannot affect an append. A
duplicate identity is safe only if the bytes match. A vote intent is persisted
before signing, and storage enforces order and uniqueness, not prevote quorum
validity; the validator must validate a quorum proof before advancing a lock.
No schema name is caller-controlled; no role bypasses RLS; no private key is
stored. The SDK contains no unsafe blocks.

## 9. Testing Strategy

```mermaid
graph TD
    Unit["make test-sdk: wire, tamper, scope and event fixtures"] --> Journal["make test-journal: isolated PostgreSQL role, RLS, replay, conflict"]
    Journal --> Consumer["Consumer service tests"]
    Consumer --> E2E["UI-only BFF journeys, not yet present"]
```

`make test-sdk` verifies the golden transfer fixture byte for byte, rejects a
changed tenant, changed bytes and trailing data, and exercises event handling.
`make test-journal` runs in a disposable network-disabled PostgreSQL container
with the platform helper SQL and a fresh role set; it verifies DDL idempotence,
cross-tenant denial, duplicate suppression, audit and outbox rollback, and
restart recovery of the vote lock and rejection of conflicting and stale
writes. The SDK cannot verify a live signer, consensus liveness or a consumer's
storage.

## 10. Open Questions

The `chain8-v1.0.0` tag is not yet published; consumers cannot pin the facade
until it is. The node and SDK currently keep separate copies of the wire
structures with the golden fixture as the compatibility check. Which key
reference interface binds a validator identity to its external signer, and how
are rotations and revocations coordinated? Which read-only journal queries are
safe to expose for operational reporting without exposing payloads?
