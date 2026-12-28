---
sidebar_position: 1
---

# Developers - building on Chain8

## The single-repo story

Clone any Chain8 service and build - the platform SDK arrives as a pinned git
dependency; committed lock files mean no live database is needed to compile:

```bash
git clone https://github.com/Chain8-dev/chain8-node.git
cd chain8-node
make build
make test     # offline
```

The build identity is stamped from `SENTIN8_BUILD_PROFILE` and the short git
SHA, and every compile runs through the repo's make target.

## The vertical lifecycle

```bash
sentin8-cli vertical init    # creates the chain8 database + per-service schemas
sentin8-cli vertical enroll  # registers roles, scopes, policy sets, admin UI, triggers
```

No migration code exists - greenfield: schema changes rewrite the init SQL and
re-run `vertical init`. Enrollment is what provisions roles, scopes, policy
sets, relations, triggers, schedules, M2M grants, telemetry properties, admin
UI and OpenAPI. No platform repository contains Chain8-specific rows.

## Integration surface

- **Rust**: the `chain8` facade - canonical signed operations, events, journals
  and vote-intent recovery; see the [SDK page](/docs/sdk/)
- **Services**: each service's HTTP API under `/v1/*`, gated by Shield on its
  own scope; the full surface is rendered under the API reference
- **Signing**: signatures are requested from Sentin8:Keys by key reference;
  the service holds public keys and references only
- **Events**: `chain8:{service}:{resource}:{operation}` over Sentin8:Bus

## Deep dive

Every service's full docs live in its [reference section](/docs/reference/) -
harvested from the public repositories at build time.
