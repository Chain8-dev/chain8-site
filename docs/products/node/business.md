---
title: "Chain8:Node - Business rules (BRD)"
sidebar_label: "Business rules (BRD)"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-node/edit/main/BUSINESS.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Node
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Node - Business Requirements & Functionality

> Audience: product owners and business analysts. See [architecture](https://github.com/Chain8-dev/chain8-node/blob/main/README.md) and [detailed design](design).

## 1. Business Purpose

Chain8:Node is the chain of record for registered-asset settlement. Each
asset carries the rule profile of its type - backing basis, redemption basis,
mint evidence, income class and denomination - and the stablecoin is one type.
It delivers:

- **Deterministic settlement** - the same ordered signed instructions produce
  the same state root on every validator.
- **Monetary integrity** - supply changes only by authorized mint or holder
  redemption; a transfer preserves supply; an invalid block changes nothing.
- **Controlled participation** - only admitted accounts bound to a legal entity
  and residency hold or receive value; frozen or denied accounts are blocked.
- **Backed issuance** - a mint carries the settled evidence the asset's rule
  profile requires (a fiat posting for a stablecoin, a subscription or custody
  attestation for another type) and fits within current per-asset backing for
  circulating plus reserved claims on the asset's backing basis.
- **Redemption liability** - a burn creates a gross claim that remains backed
  until a matching reconciliation proof.
- **Pinned day close** - exposure is recorded at a block height and the
  previous issuance permission expires until a matching valuation.
- **Finality with rotation** - a committee finalizes with strictly more than
  two thirds of weight and only the current committee can certify a successor.

## 2. Business Scope (What the Service Provides)

| # | Capability | What the business gets |
|---|---|---|
| 1 | Account admission | One holder per KYC'd legal entity with recorded residency |
| 2 | Denial and freeze | Issuer control over unadmitted and active accounts |
| 3 | Account closure | Close only with no balance and no open claim across assets |
| 4 | Asset suspension | Suspend an asset without losing historical records |
| 5 | Transfer | Move an asset between admitted, non-frozen accounts |
| 6 | Mint | Authority-signed issuance against the evidence the asset's rule requires and a unique evidence reference |
| 7 | Redeem | Holder-signed burn at the asset's redemption basis, no minimum, with an issuer receipt and fee within the cap |
| 8 | Claim reconciliation | Release a claim reservation only on a matching unused confirmation |
| 9 | Day close | Pin supply and claims and expire the prior backing permission |
| 10 | Valuation | Accept a matching valuation for the closed day with fresh evidence |
| 11 | Inspection | Read balance, exposure, historical close and canonical state root |
| 12 | Finality | Verify weighted votes, lock-aware voting and certified membership rotation |

**What the service does NOT own (business boundary)**

| Out of scope | Owner |
|---|---|
| Legal identity checks, KYC evidence and payment terms | Issuer |
| Fiat postings, payouts and business calendar | Bank8 |
| Custody positions and market valuation | Reserve authority |
| Operator identity, roles and workload credentials | Sentin8:Auth and Shield |
| Signing keys and their custody | Sentin8:Keys signing boundary |
| Validator peer transport, liveness and process supervision | Validator operation and Captain |
| Filing, notices and retention records | Chain8:Regulatory |

## 3. Business Capabilities

| Decision | Business rule |
|---|---|
| Admit a holder | Require an admitted legal entity and residency; preserve one holder per entity and one entity per holder across assets |
| Deny a holder | Record an issuer decision against an unadmitted holder; nothing changes supply |
| Freeze or unfreeze | Block both transfer legs for a frozen account; keep balances and history |
| Close an account | Require zero balance and no unsettled claim for the holder across all assets |
| Issue units | Require an issuer signature, an unused evidence reference, fresh evidence and capacity for post-mint supply times the per-unit value on the backing basis plus reserved claims |
| Transfer | Require holder authorization, an admitted recipient and sufficient units; supply is unchanged |
| Redeem | Require holder authorization and issuer receipt; reduce supply and reserve the gross claim |
| Reconcile a claim | Release only the reserved claim tied to one matching confirmation; never reuse evidence |
| Suspend an asset | Block new supply operations while preserving existing records and balances |
| Close the day | Reserve authority pins exposure in increasing calendar order; the marker is the last operation for that asset in its block |
| Value the close | Sign the exact day, cutoff and height with fresh evidence and a higher version |
| Change validators | Only the current quorum can certify a successor set; activation is at the next height |
| Vote | Require a current-round prevote quorum for a precommit and a newer quorum proof to change a lock |

## 4. Business Events (Outbound)

| Event | Fires when |
|---|---|
| `chain8:node:block:committed` | A block has a valid quorum certificate and state root |
| `chain8:node:asset:registered` | An asset enters the registry with its type rule |
| `chain8:node:transfer:committed` | An asset transfer is finalized |
| `chain8:node:mint:committed` | An issuance is finalized |
| `chain8:node:redemption:burned` | A redemption burn is finalized and a gross claim exists |
| `chain8:node:account:admitted` / `:denied` | An admission decision is finalized |
| `chain8:node:account:frozen` / `:unfrozen` | A freeze state changes |
| `chain8:node:account:closed` | An empty account with no claims is closed |
| `chain8:node:day:closed` | The reserve marker pins a day close |

**Inbound (consumed):** signed commands and votes are submitted through the
node API; there is no direct Bus subscription in the protocol library. The
enrolled service writes outbox events in the same transaction as the
committed state. A candidate result is not confirmation of settlement; only a
certified block is final.

## 5. Business Rules & Invariants

1. Supply changes only by an authority-signed mint or holder-signed redeem;
   nothing else creates or destroys units.
2. A transfer preserves supply. An unpaid redemption cannot finance new
   issuance.
3. An evidence reference cannot be reused across assets, and a reconciliation
   posting is consumed once.
4. Required backing equals post-mint supply times the per-unit value on the
   asset's backing basis plus all reserved claims.
5. An invalid instruction rejects the entire candidate without consuming
   evidence; an invalid block changes no height and no root.
6. A fee above the asset cap is invalid; fees round down to whole units and
   overflow is rejected.
7. A holder maps one-to-one to a legal entity across assets; a closed account
   has no balance and no open claim.
8. A frozen account's transfer legs are invalid; only admitted holders hold or
   receive units.
9. A day close is the last operation for its asset in its block and expires
   the prior backing permission.
10. A committed block is final; there is no rollback or reorg. The same
    ordered transactions produce the same state root.
11. Finality requires distinct validator identities with strictly more than
    two thirds of weight and the current epoch and parent.
12. A timeout never authorizes a conflicting vote; a restarted signer recovers
    its position and lock before signing.

## 6. Target-User Roles & Use Cases

| Persona | What they do |
|---|---|
| Holder | Authorize transfers and redemptions from an admitted account |
| Issuer operator | Admit, deny, freeze and unfreeze accounts; authorize funded mint |
| Reserve officer | Attest valuations, payouts and day-close evidence |
| Validator operator | Run a node, verify execution and participate in certificate formation |
| Compliance officer | Review account controls, finality evidence and day-close exposure |
| Treasury analyst | Inspect balances, supply, claims and historical close |
| Fintech app developer | Submit signed operations and consume committed events through the SDK |

## 7. KPIs / Success Criteria

| KPI | Measure |
|---|---|
| Determinism | Identical replay produces the same state root at every height |
| Monetary integrity | Zero accepted duplicate funding references and zero supply drift on transfer |
| Atomicity | Zero state or evidence consumption on a rejected candidate |
| Finality safety | No two conflicting certificates at one height and no finality past a rejected certificate |
| Control accuracy | Frozen and unadmitted legs refused; closure with a balance or claim refused |
| Issuance safety | Mint refused after a close until a matching valuation is accepted |
| Availability | A quorum certificate advances the tip when a responsive majority is reachable |

## 8. Dependencies & Reliance on Other Services

| Dependency | What the business relies on |
|---|---|
| Issuer and reserve authorities | Signatures attesting external facts and authorizing actions |
| Bank8 | Settled funding evidence and payout reconciliation facts, consumed through the issuer |
| Sentin8:Auth and Shield | Operator and workload identity and live authorization |
| Sentin8:Keys signing boundary | Validator, issuer and reserve signing by key reference (ML-DSA-65) |
| Sentin8:Bus and Sys | Event delivery and audit ingest |
| Sentin8:Captain | Health probing, process scaling and drain |
| Independent validators | Signing custody and continuity of voting records |

Issuer and reserve signatures attest external facts. The node does not
independently prove bank settlement. Independent validators must retain their
voting decisions and protect their signing authority.

## 9. Acceptance Criteria

1. Reject a transfer with a frozen leg and preserve both balances.
2. Reject closure with an outstanding claim, even on another asset.
3. Reject issuance after day close until a matching valuation is accepted.
4. Reject duplicate votes, exactly two thirds of voting weight and obsolete
   membership.
5. Withhold a vote when storage or the signer is unavailable.
6. Reject a reused funding posting and a replayed reconciliation posting.
7. Keep reserved claim backing until a matching reconciliation; a burn does not
   create new issuance capacity.
8. Reject a fee above the asset cap and overflow without changing state.
9. Reject a state root that differs from the locally recomputed result.

## 10. Open Business Questions

Which independent operators may inspect replicated balances, and who certifies
validator independence? Who certifies continuity of each validator's signing
records? What confidentiality model hides corporate balances from validators?
Which validator set size, weight and upgrade authority apply at launch? Which
transport and peer-authentication design recovers a partitioned validator?
