---
sidebar_position: 1
title: "Chain8:Regulatory - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-regulatory/edit/main/PRODUCT.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Regulatory
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Regulatory - the reporting and obligations surface

The regulatory surface per asset and jurisdiction: approval coverage, private filing construction, approved public disclosure and calendar deadlines. It evaluates supplied evidence and does not represent that a filing was submitted or accepted.

## Use cases

- **Activation review** - require operator, issuer, registration, legal, custody, rail, signing, validator-access and publication evidence.
- **Periodic reporting** - build a complete per-asset period from contiguous day closes and event-time residency.
- **Public disclosure** - project only explicitly approved metrics with approved captions in both required languages.
- **Notices and reviews** - calculate incident, complaint, change, annual and independent review deadlines.
- **Retention** - protect records until the jurisdiction's retention horizon after they stop demonstrating compliance and while a hold applies.

## Invariants

- An asset identifier is not registration evidence.
- Conflicting duplicate movements disqualify a schedule.
- A breach is reportable; a missing day blocks the schedule.
- Private accountant evidence cannot appear in a public copy.

## Full documentation

See [architecture](https://github.com/Chain8-dev/chain8-regulatory/blob/main/README.md), [detailed design](design), [business requirements](business) and the [security model](security). The [regulatory design profile](https://github.com/Chain8-dev/chain8/blob/main/design/stablecoin-regulatory-design.md) defines the rule basis and limits.

