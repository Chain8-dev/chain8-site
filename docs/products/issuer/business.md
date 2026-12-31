---
title: "Chain8:Issuer - Business rules (BRD)"
sidebar_label: "Business rules (BRD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-issuer/edit/main/BUSINESS.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Issuer
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Issuer - Business Requirements & Functionality

> Audience: product owners and business analysts. See [architecture](https://github.com/Chain8-dev/chain8-issuer/blob/main/README.md) and [detailed design](design).

## 1. Business Purpose

Chain8:Issuer ensures that issuance is backed and that redemption is paid at
the asset's redemption basis without duplicate payment. It delivers:

- **Funded issuance** - a mint is authorized only after a settled bank credit
  matches the expected tenant, asset, accounts, currency and amount.
- **Basis redemption** - a holder may request redemption of any positive
  amount at the asset's redemption basis, with a fee within the asset's cap and
  no minimum.
- **A firm deadline** - the asset rule window after intake is recorded on
  the claim and never reset by a retry or exception.
- **Safe reconciliation** - a lost bank response keeps the claim open; only a
  matching owner result permits settlement or a single retry.
- **Escalation** - an unpaid claim is flagged at its original due day while
  the obligation remains open.

## 2. Business Scope (What the Service Provides)

| # | Capability | What the business gets |
|---|---|---|
| 1 | Funding review | A settled credit is matched to the complete expected terms |
| 2 | Asset and currency routing | A redemption is accepted only on a supported route for the asset |
| 3 | Business-day calculation | The due day follows an authoritative calendar, not a wall-clock estimate |
| 4 | Mint intake | The request, payload digest, audit and outbox intent commit before acceptance |
| 5 | Reserve-backed mint | Issuance requires current reserve evidence and a matching settled posting |
| 6 | Redemption intake | The holder's claim and original deadline are recorded before any burn |
| 7 | Burn confirmation | A finalized burn enables exactly one payout dispatch |
| 8 | Payout dispatch | The immutable claim instruction is sent with a stable idempotency key |
| 9 | Payout reconciliation | An uncertain outcome is queried by the original claim identity |
| 10 | Retry control | A retry occurs only after exact confirmed nonpayment for the same terms |
| 11 | Escalation | Unpaid claims are identified at their original due day |
| 12 | Daily limit state | A liquidity-shortfall limit is recorded with its reason and disclosure reference |

**What the service does NOT own (business boundary)**

| Out of scope | Owner |
|---|---|
| Account balances, supply and burn finality | Chain8:Node |
| Custody positions and reserve coverage | Chain8:Reserve |
| Fiat accounts, postings and business calendar source | Bank8:Ledger |
| Fiat payout rails and transfer execution | Bank8:Payments |
| Identity, roles, sign-in and workload certificates | Sentin8:Auth |
| Timers and scheduled dispatch/reconciliation | Sentin8:Cron |
| Long-running approval cases | Sentin8:Flow |
| Filing and retention records | Chain8:Regulatory |

## 3. Business Capabilities

| Capability | Business rule |
|---|---|
| Review funding | Match environment, asset, reference, source, beneficiary, currency and minor amount to a settled posting |
| Reject a mismatched credit | A different payer, recipient, currency, reference or amount cannot authorize issuance |
| Accept a request | Require a supported route and calendar coverage through the asset rule window after intake |
| Preserve the deadline | Keep the original due day through dispatch, uncertainty, retry and escalation |
| Dispatch once | Only a matching finalized burn enables dispatch; a repeated burn does not reopen a settled claim |
| Treat a timeout as unknown | A timeout neither proves payment nor proves nonpayment; the claim stays reconciling |
| Retry safely | Return to ready only after an exact confirmed-unpaid result for the same instruction |
| Settle | Close the claim only on a matching owner posting; a clearing credit is not proof of beneficiary receipt |
| Escalate | Flag an unpaid claim on or after its original due day without cancelling the obligation |
| Apply the fee ceiling | Refuse a fee above the asset cap and refuse any route that does not carry the asset currency |
| Apply a daily limit | Record a reserve-market liquidity shortfall limit per asset and day with its reason and disclosure reference |

## 4. Business Events (Outbound)

| Event | Fires when |
|---|---|
| `chain8:issuer:mint:requested` | A funded issuance request is durably accepted |
| `chain8:issuer:mint:completed` | The node confirms the mint and the receipt is recorded once |
| `chain8:issuer:redemption:requested` | A holder redemption is accepted with its original deadline |
| `chain8:issuer:redemption:settled` | The matching payout is confirmed and the claim closes |
| `chain8:issuer:redemption:failed` | Reconciliation confirms a failed or unpaid payout without closing the claim |
| `chain8:issuer:limit:changed` | A daily redemption limit is set or lifted for an asset |

**Inbound (consumed)**

| Event | Purpose |
|---|---|
| `chain8:node:mint:committed` | Record the mint receipt once |
| `chain8:node:redemption:burned` | Project the redemption claim and enable dispatch |
| `bank8:payments:instruction:completed` | Trigger payout reconciliation or settlement |
| `bank8:ledger:posting:created` | Supply a fiat posting reference for funding review |

The implemented library publishes no event directly; the enrolled service
writes the local outbox in the same transaction and the platform shell relays
it. A decision result is not a payment receipt.

## 5. Business Rules & Invariants

1. Funding must match both parties, asset, environment, reference, currency
   and exact amount before a mint is authorized.
2. A mint requires current reserve evidence and a matching settled posting for
   the same asset.
3. A duplicate burn cannot authorize a second payment.
4. A timeout neither discharges debt nor proves nonpayment; the claim stays
   reconciling.
5. A clearing credit is not proof of beneficiary receipt.
6. A settled claim cannot reopen on late negative evidence.
7. A due day never resets after an exception, escalation or retry.
8. Redemption is at the asset's redemption basis, on request, with no minimum,
   within the asset rule window, with a fee at or below the asset cap.
9. A payout uses an immutable claim-scoped idempotency key and the original
   instruction for every lookup and retry.
10. A daily limit applies only to a recorded reserve-market liquidity
    shortfall and is disclosed with its reason.

## 6. Target-User Roles & Use Cases

| Persona | What they do |
|---|---|
| Holder | Request redemption of any positive amount and receive value at the asset's redemption basis within the asset rule window |
| Issuer operator | Review funding, authorize mint, manage asset and limit configuration |
| Treasury analyst | Verify a funding credit and monitor open redemptions |
| Redemption operator | Check whether a claim is ready, reconciling or settled and decide a safe retry |
| Compliance reviewer | Identify overdue unpaid claims and review an exception period |
| Fintech app developer | Submit a signed redemption or mint request through the SDK and BFF |

## 7. KPIs / Success Criteria

| KPI | Measure |
|---|---|
| Issuance integrity | Zero mints against mismatched funding or missing reserve evidence |
| Duplicate payout rate | Zero second payouts for one burn or one claim |
| Redemption timeliness | Settled claims within the asset rule window unless a recorded liquidity-shortfall limit applies |
| Fee compliance | Zero accepted fees above the asset cap |
| Unresolved visibility | Every uncertain payout visible for reconciliation until a definitive owner result |
| Escalation accuracy | Every unpaid claim flagged at its original due day |
| Decision integrity | Identical results for identical inputs and replays |

These are acceptance and operating measures; the library does not measure
wall-clock payment latency.

## 8. Dependencies & Reliance on Other Services

| Dependency | What the business relies on |
|---|---|
| Bank8:Ledger | Settled posting facts and the authoritative business calendar |
| Bank8:Payments | Payout rail and clearing posting evidence |
| Chain8:Node | Final burn evidence and mint commitment |
| Chain8:Reserve | Current backup coverage and eligible classes |
| Chain8:Regulatory | Daily limit disclosure and record retention |
| Sentin8:Auth | Holder and operator identity and workload certificates |
| Sentin8:Cron | Scheduled dispatch and reconciliation |
| Sentin8:Bus | Durable notification of claim and mint outcomes |
| Sentin8:Storage | Filing and policy artifact references |
| Approved operator registry | Mapping of protocol references to Bank8 account and payee identities |

The issuer does not independently authenticate caller-supplied facts; the
owner API and platform workload identity establish provenance.

## 9. Acceptance Criteria

1. Reject a settled funding credit with a different payer, recipient,
   currency, reference or amount.
2. Keep a posted transfer without a posting identifier unresolved rather than
   settling it.
3. After a lost response, retain the original payment reference and deadline;
   allow retry only after matching nonpayment.
4. Ignore late negative evidence once the exact payment has settled.
5. Refuse a currency route the asset does not support and a fee above the cap.
6. Flag an unpaid claim at its original due day even during a liquidity
   exception period.
7. Commit the intake request, digest, audit and outbox intent together and
   return the same request identity for an identical retry.
8. A worker crash after dispatch is persisted does not result in a second
   payout on restart.

## 10. Open Business Questions

Who certifies beneficiary receipt for each payment scheme, and who owns
escalation during a liquidity exception? Which evidence makes a clearing
credit sufficient or insufficient for a particular scheme? Which operator
registry owns the mapping from protocol references to Bank8 account and payee
identities, and how is the authoritative business calendar published per
environment?
