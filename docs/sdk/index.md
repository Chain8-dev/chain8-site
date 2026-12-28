---
sidebar_position: 1
---

# chain8 SDK

The shared client contract for settlement operators: canonical signed
operations and events, tenant-scoped service journals and validator
vote-intent persistence. It provides wire and storage primitives, not a running
service.

```rust
use chain8::{Action, Command, Event, Scope};
```

## What's in the facade

| Import | Role |
|---|---|
| `chain8::{Action, Command}` | canonical operation encoding and verification |
| `chain8::{Event, Scope}` | committed event envelopes and scope binding |
| `chain8::journal` | owner-scoped journal, audit and outbox primitives |
| `chain8::journal::vote` | validator vote intent and lock recovery |

## Conventions

- The platform arrives via `sentin8::*` only (the pinned platform SDK tag);
  the vertical never links platform service crates directly.
- Signing belongs to the external key boundary (Sentin8:Keys); the SDK verifies
  canonical bytes against a trusted public key and an expected scope.

## Full documentation

See the [chain8 SDK reference](/docs/reference/sdk/).
