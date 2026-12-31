---
title: "Chain8:Regulatory - Business rules (BRD)"
sidebar_label: "Business rules (BRD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-regulatory/edit/main/BUSINESS.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Regulatory
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Regulatory - Business Requirements & Functionality

> Audience: product owners and business analysts. See [architecture](https://github.com/Chain8-dev/chain8-regulatory/blob/main/README.md) and [detailed design](design).

## 1. Business Purpose

Chain8:Regulatory gives each asset and jurisdiction a controlled reporting and
obligation surface. It delivers:

- **Activation discipline** - require current operator, issuer, registration,
  legal, custody, rail, signing, validator-access and publication evidence.
- **Complete periodic reporting** - account for every calendar day in the
  period from contiguous closes and event-time residency.
- **Controlled disclosure** - publish only an explicitly approved field set
  with approved captions in both required languages.
- **Timely notices and reviews** - calculate incident, complaint, change,
  annual-review and independent-review deadlines from explicit anchors.
- **Five-year retention** - protect records for the required period and while
  a legal hold applies.

## 2. Business Scope (What the Service Provides)

| # | Capability | What the business gets |
|---|---|---|
| 1 | Approval review | Coverage for a specific asset, jurisdiction and rule version |
| 2 | Private filing | Complete period, accountant reference, issuance, redemption and breach totals |
| 3 | Jurisdictional activity | Issued and redeemed units by residency at the event |
| 4 | Duplicate handling | Identical movement deduplicated; conflicting duplicate rejects the schedule |
| 5 | Public projection | Allowed metrics with captions in the jurisdiction's required languages, separate from private evidence |
| 6 | Incident clocks | Notice due without delay and follow-up update |
| 7 | Complaint clocks | Acknowledgment and resolution within the jurisdiction profile's clocks |
| 8 | Significant-change clocks | Notice before effective day by category, window from the jurisdiction profile |
| 9 | Policy reviews | Annual review and independent review every three years |
| 10 | Retention | The jurisdiction profile's horizon after records stop demonstrating current compliance, with holds |
| 11 | Record protection | Loss, falsification and unauthorized-access controls by reference |

**What the service does NOT own (business boundary)**

| Out of scope | Owner |
|---|---|
| Settlement movements and finality | Chain8:Node |
| Custody positions and valuation | Chain8:Reserve |
| Legal determination that a rule applies | Issuer and legal counsel |
| Registration and regulatory approval decision | Competent authority |
| Filing submission and acknowledgment receipt | Issuer and competent authority |
| Artifact binary storage | Sentin8:Storage by reference |
| Long-running approval cases | Sentin8:Flow |
| Policy function execution | Sentin8:Func |
| Scheduled clock invocation | Sentin8:Cron |

## 3. Business Capabilities

| Capability | Business rule |
|---|---|
| Assess activation | Require all approval classes for the scope with a nonzero reference and expiry on or after the day |
| Build a filing | Require every day in the inclusive period, increasing heights, nonzero roots, evidence and per-unit value, with a declared backing basis |
| Calculate resident activity | Use residency at the event, not the holder's present address; only the matching jurisdiction counts |
| Handle duplicates | A repeated movement ID with identical values counts once; different values disqualify the schedule |
| Count breaches | Include every day where reserve is below checked supply times the pinned per-unit value on the asset's declared basis; never hide a breach |
| Publish metrics | Allow only issued, redeemed and breach fields selected in the approved template with nonblank captions |
| Calculate notices | Count fee, standard-change, data-change and location-change notices from the jurisdiction's rule profile |
| Calculate reviews | Annual and independent review cadence from the jurisdiction's rule profile |
| Handle complaints | Acknowledge and resolve within the jurisdiction profile's complaint clocks |
| Evaluate retention | Start at cessation; never expire current compliance evidence or a held record |
| Protect records | Retain integrity and access controls through the retention period |

## 4. Business Events (Outbound)

| Event | Fires when |
|---|---|
| `chain8:regulatory:filing:generated` | A complete private period schedule is generated |
| `chain8:regulatory:filing:submitted` | The issuer records submission to the competent authority |
| `chain8:regulatory:incident:notified` | An incident notice is prepared or submitted |
| `chain8:regulatory:change:noticed` | A significant-change notice is prepared or submitted |
| `chain8:regulatory:complaint:received` | A complaint enters the queue |
| `chain8:regulatory:complaint:resolved` | A complaint exits the queue with outcome and corrective action |
| `chain8:regulatory:policy:published` | A policy or its summary is published |
| `chain8:regulatory:retention:held` | A retention hold is placed or released |

**Inbound (consumed):**

| Event | Purpose |
|---|---|
| `chain8:node:transfer:committed` | Supply residency and movement evidence |
| `chain8:node:mint:committed` | Supply issued units and residency |
| `chain8:node:redemption:burned` | Supply redeemed units and residency |
| `chain8:reserve:par:checked` / `:breached` | Supply valued close evidence and breach count |

Jurisdictions, regulators, rule profiles, return templates and filing
obligations are provisioned through the operator surface: the deployment
profile is applied from the console (`POST /v1/admin/registry/seed`). No Bus
consumer runs in this service.

The library emits no event directly; the enrolled service writes the local
outbox row in the same transaction. A generated filing, disclosure copy or due
date is not a receipt for external submission or authority acceptance.

## 5. Business Rules & Invariants

1. An asset identifier is not registration evidence.
2. An expired, missing, zero-reference or wrong-scope approval leaves the
   asset ineligible.
3. Every accepted period covers every calendar day with increasing heights.
4. Duplicate movements count once; conflicting duplicates disqualify the
   schedule.
5. A missing day blocks reporting. A breach does not.
6. Private accountant evidence cannot be selected for disclosure.
7. Only event-time residency matching the jurisdiction contributes to totals.
8. Approved captions are present and nonblank in both required languages.
9. Retention never begins before records stop demonstrating current
   compliance, and a hold prevents disposal.

## 6. Target-User Roles & Use Cases

| Persona | What they do |
|---|---|
| Compliance lead | Check activation coverage and review dates |
| Reporting analyst | Generate a complete period and reconcile totals and breach days |
| Disclosure reviewer | Approve the public field set and captions in the required languages |
| Records officer | Apply and release holds and check retention |
| Complaint handler | Record acknowledgment and resolution within the clocks |
| Policy officer | Maintain policy records, senior officer, review and summary |
| Regulator-facing officer | Review the approved public copy |
| Fintech app developer | Consume regulatory events and artifacts through the SDK |

## 7. KPIs / Success Criteria

| KPI | Measure |
|---|---|
| Activation integrity | Zero activation with a missing, expired or wrong-scope approval |
| Period completeness | Every accepted filing covers every calendar day |
| Movement accuracy | No repeated movement inflates totals; conflicting duplicates are rejected |
| Disclosure control | No unapproved or private field appears in a public copy |
| Notice compliance | Every notice carries its window and due date |
| Complaint timeliness | Every complaint acknowledged and resolved within the jurisdiction profile's clocks |
| Retention control | No current evidence or held record qualifies for expiry |

## 8. Dependencies & Reliance on Other Services

| Dependency | What the business relies on |
|---|---|
| Chain8:Node | Finalized movements, supply and event-time residency |
| Chain8:Reserve | Valued day closes and breach evidence |
| Chain8:Issuer | Issuer approvals, complaint intake, limit disclosures and submissions |
| Sentin8:Storage | Filing, statement and summary artifact references |
| Sentin8:Flow | Multi-step approval cases where required |
| Sentin8:Cron | Notice, review and retention clock invocation |
| Sentin8:Bus | Durable movement, close and notice notifications |
| Sentin8:Audit and Sys | Audit journal persistence and ingest |
| Issuer legal counsel | Jurisdiction rule profile and disclosure template approval |

The calculation profile requires legal review for the relevant jurisdiction.
The service evaluates supplied evidence and does not determine that a rule
applies.

## 9. Acceptance Criteria

1. Reject an expired approval even if every other category is current.
2. Recompute the same totals after a holder moves jurisdiction.
3. Reject a public copy with one missing caption without disclosing the private
   schedule.
4. Keep a record protected on the retention deadline and while held thereafter.
5. Reject a period with a missing day and report one with a breached day.
6. Reject a period with conflicting duplicate movement identities.
7. Include every issued and redeemed unit only for movements resident in the
   jurisdiction.
8. A notice clock carries the window its jurisdiction profile sets for its
   change category.

## 10. Open Business Questions

Who approves jurisdiction-specific disclosure fields and authenticates
translations? What constitutes proof of filing and acknowledgment? How is
movement completeness certified independently of close completeness? Which
authority binds the approved template to the exact private filing and records
receipt? Which authenticated evidence source supplies approvals and
translations per jurisdiction?
