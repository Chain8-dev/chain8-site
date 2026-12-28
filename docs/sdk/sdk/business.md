---
title: "chain8 SDK - Business rules (BRD)"
sidebar_label: "Business rules (BRD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-sdk/edit/main/BUSINESS.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:SDK
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:SDK - Business Requirements & Functionality

> Audience: product owners, business analysts, integration teams. For
> architecture read [README.md](https://github.com/Chain8-dev/chain8-sdk/blob/main/README.md); for wire-level detail read
> [DESIGN.md](design).

## 1. Business Purpose

- Give every settlement participant one exact, verifiable message contract.
- Prevent a tampered or cross-tenant settlement message from being accepted.
- Give services a consistent durable record of events, audit and outbox
  intent, and give validators a restart-safe vote position.

## 2. Business Scope (What the Service Provides)

| Capability | Result |
|---|---|
| Wire contract | Canonical operation and event encoding with scope verification |
| Service journal | Journal, audit and outbox persistence for one owner schema |
| Vote intent | Durable validator position and precommit-lock recovery |

**What the service does NOT own**

| Responsibility | Owner |
|---|---|
| Authentication and policy decision | Sentin8:Auth and Shield |
| Running service and HTTP routes | Chain8 services |
| Signing and key custody | Sentin8:Keys signing boundary |
| Bus relay, retry and DLQ | Sentin8 shell and Sentin8:Bus |
| Consensus liveness and transport | Validator deployment |

## 3. Business Capabilities

| Capability | Rule |
|---|---|
| Verify a settlement message | Reject changed amount, destination, tenant, asset, sequence, domain, scope, key or trailing bytes |
| Deduplicate an event | An identical retry is a replay; different bytes under the same identity are a conflict |
| Append a service event | Journal, audit and outbox intent commit or roll back together |
| Recover a validator vote | Restore the last position and same-height precommit lock before signing |
| Refuse a conflicting vote | A different block at the same position, a stale position or an epoch change is refused |

## 4. Business Events (Outbound)

The SDK defines the event envelope and writes the outbox row; it does not
publish by itself. The platform shell relays the row to Sentin8:Bus using the
row identity as the produce key. Consumers receive events at least once and
deduplicate on that identity.

## 5. Business Rules & Invariants

1. A valid signature alone does not establish finality; finality is a quorum
   certificate.
2. Domain evidence, audit and publication intent commit together.
3. An event in another environment cannot affect an append.
4. Restarting a validator must never authorize a second vote for a different
   block at the same consensus position.
5. The reserve signer binds the day, height and cutoff to the valuation.

## 6. Target-User Roles & Use Cases

| Role | Use case |
|---|---|
| Settlement service developer | Encode and verify operations and events |
| Service operator | Diagnose a replayed or conflicting event identity |
| Validator operator | Recover a restarted signer without equivocation |
| Integration team | Pin the tag-published facade contract |

## 7. KPIs / Success Criteria

Zero acceptance of tampered or cross-tenant messages; zero partial journal
writes; zero conflicting votes after a validator restart; identical bytes
across implementations verified by the golden fixture.

## 8. Dependencies & Reliance on Other Services

The platform supplies tenant context, Shield, TLS and the outbox relay. The
signing boundary (`sentin8:keys`) supplies ML-DSA-65 signatures by key
reference. The Chain8 service owners supply the
owner schemas and callers. Isolation and recovery tests must never modify an
enrolled database; they run in a disposable cluster.

## 9. Acceptance Criteria

1. A transfer fixture encodes and verifies identically in the SDK and the node.
2. A changed tenant, changed byte, changed signature or trailing payload is
   rejected.
3. A duplicate event identity with identical payload is a replay; a different
   payload is a conflict.
4. The journal, audit and outbox rows commit or roll back together under the
   restricted service role.
5. After reconnection, the recovered vote position and lock reject a
   conflicting block and a stale writer.

## 10. Open Business Questions

Which consumer needs read-only journal queries without payload exposure? What
is the policy for rotating or revoking a validator's signing identity while
preserving vote history? Who authorizes publishing the `chain8-v1.0.0` facade
tag?
