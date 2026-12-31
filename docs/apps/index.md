---
sidebar_position: 1
---

# The chain8 apps

One staff experience - the operator console - thin by design: all backend
access rides the Sentin8:BFF proxy and every validity and authorization
decision stays with the owning service.

| App | Who it serves |
|---|---|
| [Admin](/docs/apps/admin) | staff - accounts, supply and day closes, issuance and redemption, the reserve backing test, the regulatory surfaces (SDUI) |

## Admin - the operator console

One console for the issuer, compliance, custody, validator and
regulator-facing operator roles, each working under its own authorized scopes.
Each service publishes its SDUI page definitions
(`GET /v1/admin/ui/{page}`) and admin data (`GET /v1/admin/{resource}`); the
console paints them and carries no page definition of its own, so a page cannot
drift from the service's own routes and validation.

Admin's reference section carries its full docs: [Admin](/docs/reference/admin/).
