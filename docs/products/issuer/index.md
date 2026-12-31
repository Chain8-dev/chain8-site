---
sidebar_position: 1
title: "Chain8:Issuer - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-issuer/edit/main/PRODUCT.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Issuer
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Issuer - the issuer control surface

The issuer and redemption decision surface: funding review, account controls, mint authorization, redemption at the asset's redemption basis and payout reconciliation. It consumes verified bank and chain facts and never moves money directly.

## Use cases

- **Funding review** - match a settled bank credit to the expected tenant, asset, accounts, currency and gross amount.
- **Redemption intake** - validate a supported route and derive the asset rule window's due day from an authoritative calendar.
- **Payout decisions** - permit one dispatch after a finalized burn at the asset's redemption basis with no minimum and a fee within the asset cap.
- **Uncertain outcomes** - keep a claim open after a timeout, query the original terms and retry only on confirmed nonpayment.
- **Escalation** - flag unpaid claims at the original due day without cancelling the obligation.

## Invariants

- No mint without a matching settled evidence reference and reserve evidence.
- A clearing credit is not proof of beneficiary receipt.
- A duplicate burn cannot authorize a second payment.
- A due day never resets after an exception or retry.

## Full documentation

See [architecture](https://github.com/Chain8-dev/chain8-issuer/blob/main/README.md), [detailed design](design), [business requirements](business) and the [security model](security). The [settlement integrity design](https://github.com/Chain8-dev/chain8/blob/main/design/settlement-integrity.md) defines the acceptance scenarios.

