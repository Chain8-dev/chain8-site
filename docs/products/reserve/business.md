---
title: "Chain8:Reserve - Business rules (BRD)"
sidebar_label: "Business rules (BRD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-reserve/edit/main/BUSINESS.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Reserve
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Reserve - Business Requirements & Functionality

> Audience: product owners and business analysts. See [architecture](https://github.com/Chain8-dev/chain8-reserve/blob/main/README.md) and [detailed design](design).

## 1. Business Purpose

Chain8:Reserve gives every registered asset a separate daily reserve
assessment. It delivers:

- **Daily backing coverage** - compare eligible unencumbered reserve value with
  supply times the pinned per-unit value on the asset's backing basis at the
  day-close height.
- **Issuance capacity** - show how much capacity remains after unpaid
  redemption claims are reserved.
- **Per-asset isolation** - identify a shortfall for one asset without
  offsetting it against another asset's surplus.
- **Inspectable corrections** - retain the original close and every accepted
  valuation revision so a late statement is explainable.
- **Fail-closed issuance** - block mint when a close is incomplete, breached
  or evidence is stale.

## 2. Business Scope (What the Service Provides)

| # | Capability | What the business gets |
|---|---|---|
| 1 | Pinned close | Supply, the per-unit value on the backing basis, claims, cutoff, currency and custody account fixed for one asset and day |
| 2 | Eligible valuation | Only unencumbered positions in the asset's approved class set count |
| 3 | Coverage verdict | Incomplete, breached with shortfall, or covered with headroom |
| 4 | Headroom | Surplus over the required backing less gross unpaid claims |
| 5 | Corrections | Append-only revision history with fresh evidence and newer version |
| 6 | Idempotent redelivery | Same latest evidence returns the prior verdict without a duplicate |
| 7 | Evidence rejection | Wrong scope, wrong cutoff, stale version or reused evidence is refused |
| 8 | Asset isolation | Each asset's assessment stands alone |
| 9 | Close evidence for reporting | Valued close facts supplied to Chain8:Regulatory |

**What the service does NOT own (business boundary)**

| Out of scope | Owner |
|---|---|
| Custody accuracy, segregation and market pricing | Qualified custodian |
| Supply, claims, the pinned per-unit value and finality | Chain8:Node |
| Asset eligibility configuration | Issuer asset registry |
| Filing and public disclosure | Chain8:Regulatory |
| Daily schedule and trigger | Sentin8:Cron |
| Credential storage | Sentin8:Secrets by reference |

## 3. Business Capabilities

| Capability | Business rule |
|---|---|
| Count a position | Only unencumbered value in the asset's eligible class set counts |
| Determine a breach | Shortfall equals the required backing (supply times the pinned per-unit value on the asset's basis) minus eligible value when below it |
| Determine headroom | Headroom equals excess over the required backing minus reserved claims, floored at zero |
| Treat missing evidence | Missing valuation is incomplete, never zero reserve and never covered |
| Accept a correction | Require the same pin and scope, a newer version and a distinct evidence identity |
| Reject a stale valuation | A lower or equal version is refused; a reused evidence identity with different values conflicts |
| Keep the original close | A correction never moves the cutoff, height, root or currency |
| Keep assets separate | A surplus for one asset cannot offset another asset's shortfall |
| Distinguish coverage and capacity | The required backing can be covered while headroom is zero because unpaid claims remain reserved |

## 4. Business Events (Outbound)

| Event | Fires when |
|---|---|
| `chain8:reserve:par:checked` | A close is covered and the assessment completes |
| `chain8:reserve:par:breached` | Eligible value is below the required backing on the asset's declared basis |
| `chain8:reserve:close:incomplete` | Supply or valuation evidence is missing or rejected |

**Inbound (consumed):**

| Event | Purpose |
|---|---|
| `chain8:node:block:committed` | Supply and day-close marker become available at the pinned height |

Reserve classes and the pinned close are provisioned through the operator
surface: the deployment profile is applied from the console
(`POST /v1/admin/classes/seed`) and the close is pinned from the finalized
node close. No Bus consumer runs in this service.

The library publishes no event directly; the enrolled service writes its
outbox row in the same transaction. A verdict is an assessment, not a
delivered notice or an automatic mint control outside the node's use of the
evidence.

## 5. Business Rules & Invariants

1. Each asset requires its own assessment every calendar day, including
   holidays.
2. Missing evidence is not a passing assessment and never a zero reserve.
3. A correction cannot move the original pin or erase an earlier result.
4. Only eligible, unencumbered positions count.
5. The circulating liability is supply multiplied by the pinned per-unit value
   on the asset's backing basis at the day-close height; no other instant may be
   substituted.
6. Headroom includes gross unpaid redemption claims; a burn cannot create new
   issuance capacity before reconciliation.
7. A breach or incomplete close blocks that asset's next mint until corrected.
8. No asset's surplus offsets another's shortfall.
9. Evidence identity is used once; a different valuation under the same
   evidence is a conflict.

## 6. Target-User Roles & Use Cases

| Persona | What they do |
|---|---|
| Reserve operator | Run or review the daily per-asset assessment |
| Treasury analyst | Quantify shortfall and remaining headroom |
| Issuer operator | Check whether an asset may accept a new mint |
| External reviewer | Reconstruct why a correction changed coverage |
| Compliance officer | Use the close evidence in periodic reporting |
| Custodian operations | Supply position statements for the pinned instant |

## 7. KPIs / Success Criteria

| KPI | Measure |
|---|---|
| Daily completeness | Every expected asset-day has a close assessment or an explicit incomplete state |
| Asset isolation | Zero cross-asset offsets accepted |
| Duplicate handling | Identical redelivery creates no duplicate revision; conflicting evidence is refused |
| Corrections | Every correction preserves the original pin and earlier history |
| Breach detection | Every day with eligible value below the required backing on the asset's declared basis is classified breached |
| Issuance safety | Mint remains blocked for an incomplete or breached close |

Daily completeness is measured against expected closes outside the evaluator.
The service does not claim a performance figure before measurement.

## 8. Dependencies & Reliance on Other Services

| Dependency | What the business relies on |
|---|---|
| Chain8:Node | Finalized supply, the pinned per-unit value on the backing basis and reserved claims at the day-close height |
| Qualified custodian | Position values, class, encumbrance and as-of instant |
| Chain8:Issuer | Approved reserve-class set (registered in `reserve.classes` through the operator surface) and custody account assignment |
| Sentin8:Cron | Daily close trigger and idempotent replay |
| Sentin8:Secrets | Custodian credential by reference |
| Sentin8:Bus | Durable notification of checked, breached or incomplete closes |
| Sentin8:Auth and Shield | Operator and workload authorization |
| Chain8:Regulatory | Close evidence for period reporting |

The evaluator does not independently authenticate custodian evidence; its
provenance comes from the approved custodian interface and credential
reference.

## 9. Acceptance Criteria

1. With a required backing of 100, eligible value of 105 and unpaid claims of 8,
   report covered with zero headroom.
2. With eligible value of 97 against the same required backing, report a
   shortfall of 3 regardless of another asset's surplus.
3. Reject a late statement for another cutoff without changing history.
4. An absent valuation reports incomplete, not covered.
5. Encumbered and ineligible positions do not reduce a shortfall.
6. An identical valuation returns the prior verdict without appending; a
   lower version is stale and a reused evidence identity with different values
   conflicts.
7. A correction with a higher version and fresh evidence appends a new
   verdict while the original pin remains unchanged.

## 10. Open Business Questions

Who certifies inventory completeness on holidays, and who resolves a claim
coverage gap when the required backing is covered? Which custodian interface
supplies authenticated positions and attestations, and how is one custody
account's exclusive allocation attested across independently evaluated assets?
What staleness bound beyond the explicit cutoff must a valuation enforce?
