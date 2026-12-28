---
title: Privacy Policy
description: How Chain8, the chain8.dev website, and the inherited Sentin8 platform handle personal data.
---

# Privacy Policy

Chain8 is the multi-asset settlement chain of the Sentin8 platform. This policy
explains what personal data Chain8, the chain8.dev website, and the underlying
Sentin8 platform process, why, and the guarantees that protect it.

## The short version

- The chain8.dev website is fully static. It sets **no cookies**, embeds
  **no third-party trackers**, and sends **no analytics** about your visit
  anywhere.
- Chain8 deployments run on the Sentin8 platform. The operating tenant is
  the **data controller** for the personal data in its environment; the
  platform stores that data only inside the tenant's own database, isolated
  by mandatory row-level security.
- We do not sell, rent, or share personal data with third parties for
  marketing or advertising. Ever.

## What Chain8 processes

Chain8 services run as part of a Sentin8 deployment operated by a tenant
organization. The tenant is the data controller for the personal data inside
its environment.

| Data | Where it lives | Who controls it |
|---|---|---|
| Legal-entity holder references and residency | The tenant's node schema | The tenant |
| KYC evidence references | The tenant's node schema; evidence stays in the platform's identity plane | The tenant |
| Account admission, freeze and close decisions | The tenant's node schema | The tenant |
| Settlement operations and redemption claims | The tenant's node, issuer and reserve schemas | The tenant |
| Reserve positions and custodian attestations | The tenant's reserve schema | The tenant |
| Regulatory filings, notices and retention records | The tenant's regulatory schema | The tenant |
| Website visit logs | Not collected by this site | - |

## No private key is ever stored

Issuer-authority, reserve-authority and account keys are resolved by reference
from Sentin8:Keys; only the public key enters protocol state. Signing requests
never return key material, and no private key is written to any table, config,
log or artifact.

## Your rights

Depending on your jurisdiction you may have the right to access, correct,
export, or delete the personal data a tenant holds about you. Contact the
tenant operating the environment; the platform provides the mechanisms and the
tenant exercises them. Data-subject requests are handled by the tenant, not by
this website.

## Changes

Material changes to this policy are published on this page. The site is built
from its repository, so the history of the policy is the commit history.
