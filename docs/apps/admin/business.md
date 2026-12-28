---
title: "Chain8:Admin - Business rules (BRD)"
sidebar_label: "Business rules (BRD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-admin/edit/main/BUSINESS.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Admin
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Admin - Business Requirements & Functionality

> Audience: product owners and business analysts. See [architecture](https://github.com/Chain8-dev/chain8-admin/blob/main/README.md)
> and [detailed design](design).

## 1. Business Purpose

Chain8:Admin is the staff console where the parties operating a Chain8
deployment see protocol state and perform operator actions without touching a
database or a service directly. It delivers:

- **One operator view across the settlement rail** - chain health, balances,
  supply, committed blocks, issuance and redemption, the reserve par test and
  the regulatory surfaces in one staff console.
- **Multi-party operation** - the issuer operator, compliance officer,
  custodian operations, validator operator and regulator-facing officer each
  work in the same console under their own session and authorized scopes.
- **No secret in the browser** - every request rides the BFF proxy with a
  staff session cookie; the browser never holds an access token or a key.
- **Auditable actions** - every operator action is authorized by the service's
  Shield policy and recorded in that service's audit journal.

## 2. Business Scope

| # | Capability | What the business gets |
|---|---|---|
| 1 | Service health | One view of node, issuer, reserve and regulatory availability |
| 1a | Service-defined pages | One console that paints every Chain8 service's own admin pages without a per-service app change |
| 2 | Account balances | Read one account's balance per asset |
| 3 | Supply and day close | Read circulating supply, reserved claims and a pinned day close |
| 4 | Block inspection | Read a committed block header, its state root and an operation outcome |
| 5 | Issuance and redemption | Submit a mint or redemption request, read its outcome, inspect a claim, dispatch or reconcile a payout, set a daily limit |
| 6 | Reserve inspection | Read an asset-day par-check verdict and the latest attestation |
| 7 | Regulatory surfaces | Record and list incidents and significant changes, record a complaint and resolve it, read and publish a policy, record retention and review complaints, generate and submit a filing |
| 8 | Tenant posture | Read the operator's tenant and app posture |

**What the app does NOT own**

| Out of scope | Owner |
|---|---|
| Identity, sign-in and MFA | Sentin8:Auth |
| Session custody, token exchange and CSRF | Sentin8:BFF |
| Protocol validity, state and finality | Chain8:Node |
| Issuance and redemption decisions | Chain8:Issuer |
| Reserve assessment and par verdict | Chain8:Reserve |
| Regulatory obligations | Chain8:Regulatory |
| Protocol signatures | Sentin8:Keys (platform signing boundary) |
| Authorization decisions | Shield inside each service |

## 3. Business Capabilities

| Capability | Business rule |
|---|---|
| Sign in | Staff single sign-on through the BFF; the app never collects a password |
| Read a fact | The app shows what the service returned; it does not recompute a balance, supply or verdict |
| Submit an action | Every action is gated by the owning service's policy; a refusal is shown as the service's message |
| Keep secrets out | The browser holds only an HttpOnly session cookie; no token or key reaches the client |
| Keep tenants apart | Tenant resolution belongs to the BFF and the owning service; the app never selects a tenant |
| Repeat a mutation | A repeat of an idempotent intake shows the original outcome, not a duplicate |

## 4. Business Events

The app emits no domain event. Operator actions cause the owning service to
emit its own events (`chain8:issuer:redemption:requested`,
`chain8:issuer:redemption:settled`, `chain8:regulatory:filing:submitted`,
and the node and reserve events).

## 5. Business Rules & Invariants

1. Every operator request rides the BFF proxy; the browser never calls a
   Chain8 service host directly.
2. No access token, secret or private key is read, stored or logged by the
   app.
3. Every mutation carries the session CSRF token.
4. The app makes no authorization decision and no business-rule decision; the
   owning service is the authority.
5. A failed bootstrap fails closed with an explicit error.
6. Every operator action is audited by the owning service.

## 6. Target-User Roles & Use Cases

| Persona | What they do in the console |
|---|---|
| Issuer operator | Submit a mint or redemption request, read the outcome, dispatch and reconcile a claim, set a daily limit |
| Compliance officer | Review account balances, monitor supply and day closes, record incidents and significant changes |
| Custodian operations | Read the par check and attestation for an asset-day |
| Validator operator | Inspect blocks, state roots and operations |
| Regulator-facing officer | Generate and submit a filing, publish a policy, review complaints and retention records |
| Corporate treasurer | Read balances and supply for a held asset |

## 7. KPIs & Success Criteria

| KPI | Measure |
|---|---|
| Operator reach | Every Chain8 operator surface is reachable from one console |
| No secret in the client | Zero tokens or keys in browser storage, logs or responses |
| Refusal clarity | Every refused action shows the service's message |
| Tenant isolation | A foreign tenant origin is refused; the app never selects a tenant |
| Action traceability | Every action traces to the owning service audit row by correlation id |

## 8. Dependencies

| Dependency | What the business relies on |
|---|---|
| Sentin8:Auth | Operator identity and session |
| Sentin8:BFF | Session custody, tenant resolution and proxy |
| Chain8:Node | Balances, supply, blocks and operations |
| Chain8:Issuer | Mint and redemption intake, claims and limits |
| Chain8:Reserve | Par check and attestation |
| Chain8:Regulatory | Filings, notices, complaints, policies and records |
| Sentin8:Keys | Protocol signatures requested by the services on the operator's behalf |
| Sentin8:Shield | Per-request authorization in each service |

## 9. Acceptance Criteria

1. The operator opens the app on the tenant origin and reaches the console
   after signing in through the BFF.
2. The overview shows the health of node, issuer, reserve and regulatory.
3. An operator with the matching scope reads a balance, a supply value, a
   block and a state root.
4. An operator submits a mint or redemption request, reads its outcome, and
   dispatches a ready claim.
5. An operator with the reserve scope reads a par-check verdict and an
   attestation.
6. An operator with the regulatory scope records a complaint and resolves it,
   and generates a filing.
7. A request without the needed scope is refused with the service message.
8. No token or key appears in browser storage or a log line.

## 10. Open Business Questions

Which deployment-level multi-party roles each tenant assigns to its
operators, and who owns that assignment policy, is runtime data decided by
the operator. Whether a separate holder-facing app is needed is a product
decision outside this console.

