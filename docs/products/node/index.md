---
sidebar_position: 1
title: "Chain8:Node - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-node/edit/main/PRODUCT.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Node
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Node - the settlement chain

The chain of record for any registered asset: ordered blocks, deterministic state roots, account balances, issuance, redemption and validator finality. The node owns the protocol rules and no external money movement. Each asset row carries the rule profile of its type - backing basis, redemption basis, mint evidence, income class and denomination - and the stablecoin is one such type.

## Use cases

- **Settlement** - admitted holders transfer a registered asset with deterministic finality and no reorg past a certified block.
- **Issuance** - an issuer authority mints units with unused funding evidence and sufficient eligible backing.
- **Redemption** - a holder burns units; an issuer receipt creates a gross claim that remains reserved until a reconciliation proof.
- **Account controls** - admit, deny, freeze, unfreeze and close accounts bound to legal entities and residency.
- **Asset registry** - a new stablecoin is an asset row plus its reserve and regulatory configuration, not a release; a new asset type is a rule-profile row, not a code branch.
- **Finality inspection** - callers read balances, supply, unpaid claims, day-close exposure and certified state roots.

## Invariants

- Supply changes only by an approved mint or a holder redemption.
- A reused evidence reference is rejected across assets.
- A candidate block is atomic: one invalid instruction leaves the parent state intact.
- A committee cannot finalize with exactly two thirds, duplicate votes or obsolete membership.

## Full documentation

See [architecture](https://github.com/Chain8-dev/chain8-node/blob/main/README.md), [detailed design](design), [business requirements](business) and the [security model](security). The per-mechanism rules are in [settlement integrity](https://github.com/Chain8-dev/chain8/blob/main/design/settlement-integrity.md) and [chain technical design](https://github.com/Chain8-dev/chain8/blob/main/design/chain8-technical-design.md).

