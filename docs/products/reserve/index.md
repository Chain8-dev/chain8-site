---
sidebar_position: 1
title: "Chain8:Reserve - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-reserve/edit/main/PRODUCT.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Reserve
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Reserve - the reserve and backing-test surface

The daily per-asset reserve assessment: pinned exposure, custodian valuations, breach and headroom calculation. The required reserve is supply times the per-unit value on the asset's backing basis (par for a stablecoin, net asset value or spot value for another type). Each asset is assessed separately and no surplus offsets another asset.

## Use cases

- **Daily backing test** - compare eligible unencumbered reserve value with supply times the pinned per-unit value on the asset's basis at the day-close block height.
- **Issuance headroom** - subtract gross unpaid redemption claims from any surplus after the required backing is covered.
- **Late evidence** - retain the original cutoff and append corrections in newer evidence versions.
- **Asset isolation** - report a breach for one asset regardless of another asset's coverage.
- **Inspection** - read the latest verdict with incomplete treated as a blocking result.

## Invariants

- Missing evidence is incomplete, never zero reserve and never covered.
- A correction cannot change the original pin or erase earlier history.
- Only eligible, unencumbered positions count.
- Headroom can be zero while the required backing is covered.

## Full documentation

See [architecture](https://github.com/Chain8-dev/chain8-reserve/blob/main/README.md), [detailed design](design), [business requirements](business) and the [security model](security). The [settlement integrity design](https://github.com/Chain8-dev/chain8/blob/main/design/settlement-integrity.md) defines the backing and close rules.

