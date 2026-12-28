---
sidebar_position: 1
title: "Chain8:Admin - Product guide"
sidebar_label: "Product guide"
mdx:
  format: md
custom_edit_url: https://github.com/Chain8-dev/chain8-admin/edit/main/PRODUCT.md
---
<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Chain8:Admin
SPDX-License-Identifier: Apache-2.0
-->

# Chain8:Admin - the operator console

The staff console for the Chain8 settlement vertical: service health,
account balances, supply and day closes, committed blocks, issuance and
redemption, the reserve par test and the regulatory surfaces, all through
the Sentin8 BFF proxy with a staff session.

## What it demonstrates

- **BFF-only client** - the browser holds only the HttpOnly BFF session
  cookie; no access token and no key ever reaches the client.
- **Multi-party operation** - one console for the issuer, compliance,
  custody, validator and regulator-facing operator roles, each working under
  its own authorized scopes.
- **Service-defined pages (SDUI)** - each service publishes its page
  definitions (`GET /v1/admin/ui/{page}`) and admin data
  (`GET /v1/admin/{resource}`); the console paints them and carries no page
  definition of its own, so a page cannot drift from the service's own routes
  and validation.
- **Thin rendering over owned rules** - the app renders service facts and
  submits operator intents; every validity and authorization decision stays
  with the owning service.
- **Tenant-branded shell** - the runtime context supplies the tenant logo,
  colours and theme; the shell follows the shared Sentin8 design system.

## API surface

| Call | Service through BFF |
|---|---|
| Page definitions | `GET /v1/admin/ui/{page}` on node, issuer, reserve, regulatory |
| Table data | `GET /v1/admin{data_endpoint}` on the owning service |
| Form and row actions | the definition's submit or row-action endpoint on the owning service |
| Service health | `GET /v1/health` on node, issuer, reserve, regulatory |
| Settings | app runtime context and session scopes |

## Guarantees

- No token, secret or private key is stored, read or logged by the app.
- Every request rides the Sentin8 BFF proxy; the browser never reaches a
  Chain8 service host directly.
- Every mutation carries the session CSRF token.
- A failed bootstrap fails closed with an explicit error page.
- Authorization and business validity are decided by the owning service.

## Full documentation

See [architecture](https://github.com/Chain8-dev/chain8-admin/blob/main/README.md), [detailed design](design), [business
requirements](business) and the [security model](security).

