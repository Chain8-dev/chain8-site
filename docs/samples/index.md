---
sidebar_position: 1
---

# Samples

Three flows carry the whole chain: the issuance round, the settlement
transfer, and the redemption round. Operator journeys are exercised end to end
by the vertical's Playwright suite through the console and the BFF proxy.

## The issuance round

1. The issuer matches a settled fiat credit to the expected tenant, asset,
   accounts, currency and gross amount.
2. The reserve ledger records a custodian attestation and a valuation; the
   daily backing test at the day-close height reports covered.
3. The issuer authority signs a `mint` carrying the reserve attestation
   reference and the fiat posting reference.
4. The node validates the asset row, the admitted unfrozen recipient, the
   current passing snapshot and the unused posting, then commits the block.

```text
POST /v1/mints
{ "asset_id": 1, "holder_id": 7, "units": 10000, "evidence": 5, "posting": 42 }
```

## The transfer round

1. The sender signs a `transfer` naming the recipient and the asset.
2. The node validates that the asset is active, both accounts are admitted and
   neither is frozen, and the sender's balance is sufficient.
3. The block is certified by more than two thirds of the validator weight;
   the state root is identical on every node.

## The redemption round

1. The holder signs a `redeem` with a fee within the asset's own cap; the
   node burns the units and creates a redemption claim at the asset's
   redemption basis.
2. The issuer dispatches one payout after the finalized burn, at the asset's
   rule window due day.
3. A settlement posting reconciles the claim; an unpaid outcome returns it to
   ready without resetting the due day.

```text
POST /v1/redemptions
{ "asset_id": 1, "holder_id": 7, "units": 2500, "fee": 0, "payout": 9 }
```

Every step leaves an attributable audit row and a self-contained domain event.
