---
sidebar_position: 1
---

# Chain8 - the multi-asset settlement chain

Chain8 is a permissioned, account-based, deterministic **settlement chain for
registered assets**. An asset's **type** selects the rule profile the chain
reads from data - backing basis, redemption basis, mint evidence, income class
and denomination - and the stablecoin type (par backing, at-par redemption, a
fiat posting) is the default. Every asset is an asset row: reference currency,
per-unit value, fee cap, issuer authority, reserve eligibility and jurisdiction
are configuration, not code. Activation requires evidence of issuer registration
and approval of the applicable rules; a registry row is not regulatory
approval.

The vertical separates settlement finality from fiat movement. Chain8 records
settled balances, outstanding redemption claims and day-close exposure. It
consumes **Bank8** one-way for fiat postings, payouts and the business date;
Bank8 never depends on Chain8.

```mermaid
graph TD
    subgraph holders["Identified participants"]
        H["KYC'd holder"]
        VAL["Validator set"]
        CUST["Qualified custodian"]
        REG["Competent authority"]
    end
    subgraph platform["Sentin8 platform"]
        AUTH["Sentin8:Auth + Shield"]
        BFF["Sentin8:BFF"]
        KEYS["Sentin8:Keys"]
        BUS["Sentin8:Bus"]
        CRON["Sentin8:Cron"]
    end
    subgraph chain8["Chain8 vertical"]
        NODE["Chain8:Node<br/>(chain of record)"]
        ISS["Chain8:Issuer<br/>(funding, mint, redemption)"]
        RES["Chain8:Reserve<br/>(pinned backing test)"]
        REGU["Chain8:Regulatory<br/>(filing, notices, records)"]
        DB[("chain8 database<br/>one schema per service")]
    end
    subgraph upstream["Bank8 upstream (one-way)"]
        LEDGER["Bank8:Ledger<br/>(fiat posting, business date)"]
        PAY["Bank8:Payments<br/>(transfer, clearing)"]
    end
    H -->|"HTTPS session"| BFF
    BFF -->|"/proxy/chain8/*"| NODE & ISS & RES & REGU
    NODE & ISS & RES & REGU -->|"verify + live policy"| AUTH
    NODE & ISS & RES & REGU <-->|"FORCE RLS / own schema"| DB
    NODE & ISS & RES & REGU -->|"signing requests"| KEYS
    NODE & ISS & RES & REGU -->|"outbox relay"| BUS
    CRON -->|"day close, timers"| RES & REGU & ISS
    ISS -->|"public owner API"| LEDGER & PAY
    CUST -->|"attestation evidence"| RES
    REG -->|"reports, notices"| REGU
    VAL -->|"signed votes"| NODE
```

## The products

| Product | Role |
|---|---|
| [Chain8:Node](/docs/products/node) | the settlement chain - ordered blocks, deterministic state roots, account balances, issuance, redemption, validator finality |
| [Chain8:Issuer](/docs/products/issuer) | the issuer control surface - funding review, account controls, mint authorization, redemption at the asset's basis, payout reconciliation |
| [Chain8:Reserve](/docs/products/reserve) | the reserve ledger - custodian positions per asset, pinned closes, valuations, the daily per-asset backing test |
| [Chain8:Regulatory](/docs/products/regulatory) | the regulatory surfaces - periodic reports, incident and change notices, policies, complaints, the retention record |
| [Chain8:Admin](/docs/apps/admin) | the operator console - a staff-only SDUI rendering host over every service's pages |
| [chain8 SDK](/docs/sdk) | the shared client contract - signed operations and events, journals, vote-intent recovery |

## What the chain does

- **Settlement** - admitted holders transfer a registered asset with
  deterministic finality and no reorg past a certified block.
- **Issuance** - an issuer authority mints units with unused funding evidence
  and sufficient eligible backing.
- **Redemption** - a holder burns units; an issuer receipt creates a gross
  claim that remains reserved until a reconciliation proof, at the asset's
  redemption basis, with a fee within the asset's cap.
- **Account controls** - admit, deny, freeze, unfreeze and close accounts bound
  to legal entities and residency.
- **Asset registry** - a new stablecoin is an asset row plus its reserve and
  regulatory configuration, not a release; a new asset type is a rule-profile
  row, never a code branch.
- **Reserve coverage** - a daily per-asset backing test at the day-close block
  height; the requirement is supply times the per-unit value the asset's type
  declares, and no asset's surplus offsets another's shortfall.
- **Regulatory records** - periodic reports, notices and retention driven by a
  per-jurisdiction rule profile.

## The trust boundary

Chain8 is a permissioned chain: the validator set sees all state, so full
replication protects callers from each other but does not hide a corporate
balance from the validators. The decision criterion is independent control -
independent operators must agree on transaction order without trusting a
single writer. If one operator controls the quorum, a conventional audited
ledger is simpler.

## Security

Chain8 inherits the platform's five pillars - post-quantum TLS, one identity
plane, live authorization, mandatory tenant isolation, and certificate-only
workload identity - and adds the chain's own guarantees. Read
[Security](/docs/security) for the full posture.

## Not owned by Chain8

Identity, live policy, events, scheduling, signing, secrets, telemetry and
supervision live in the Sentin8 platform. Fiat movement lives in Bank8.
Chain8 records settled value and the limits that keep it honest.
