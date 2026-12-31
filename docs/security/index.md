---
sidebar_position: 1
---

# Security

Chain8 inherits the Sentin8 platform's security model by construction and adds
the chain's own guarantees. Nothing here is configuration - a deployment cannot
opt out of these properties.

## The inherited platform pillars

1. **Post-quantum cryptography, exclusively.** Every TLS connection
   negotiates X25519MLKEM768 with ML-DSA-65 certificate signatures, anchored
   by an SLH-DSA-SHA2-128s root CA. There is no classical fallback.
2. **One identity plane.** Sentin8:Auth is the only token issuer and JWKS
   authority. Chain8 mints nothing.
3. **Live authorization - Shield.** RBAC, ABAC, and ReBAC are decided per
   request against roles resolved live; a demoted operator loses access on the
   next request.
4. **Mandatory tenant isolation.** Every tenant table is RLS-forced and no
   role carries BYPASSRLS.
5. **Certificate-only workload identity.** A workload's identity is its
   Acme-issued client certificate - no client secrets, no static API keys.

## What Chain8 adds

### One supply authority

Supply changes only by an authority-signed `mint` (carrying the settled
evidence the asset's rule requires: a reserve attestation reference and a fiat
posting reference for a stablecoin, a subscription or custody attestation for
another asset type) or a holder-signed `redeem` (fee within the asset's cap,
creating a redemption claim). There is no other supply-changing operation.

### No private key in any table, config, log, or artifact

Validator, issuer-authority and account keys are resolved by reference from
Sentin8:Keys; only the public key enters protocol state. Signatures are
ML-DSA-65 with no classical fallback. Key material never leaves the signing
boundary and is never returned.

### Per-asset reserve coverage

The daily reserve test reads supply at the day-close block height and the
reserve market value at the same instant, per asset. The reserve must equal or
exceed the outstanding supply on the asset's backing basis (par for a
stablecoin, net asset value or spot value for another type), and no asset's
surplus offsets another's shortfall. Missing evidence is incomplete, never
covered and never zero reserve.

### Deterministic finality

A committed block's state is final: the same ordered transactions produce the
same state root on every node, and chain history is never deleted or
rewritten. Reorganisation past finality is refused.

### Admission and residency

Every account maps one-to-one to a KYC'd legal entity with its residency
recorded. Only admitted accounts hold or receive any asset; a frozen account's
transfer legs are invalid at execution.

### No yield tied to holding

No yield or interest tied to holding any asset exists in any protocol
operation or product configuration. Transaction-tied rewards are not holder
rewards. An issuer's declared distribution is permitted only for an asset type
whose rule profile declares the income class, and only on that declared
schedule.

### Records retained

Compliance records are retained for the jurisdiction's retention horizon after
they stop demonstrating current compliance, protected against loss,
falsification and unauthorized access.

### No public base layer

No Ethereum, no EVM, no Solidity, no public base layer in the trust boundary.
The chain is a permissioned state machine with its own BFT finality.

### Asset-generic mechanism

Every operation names an `asset_id` and validation reads the asset registry
row and its rule profile. A new stablecoin is an asset registry row plus its
reserve and regulatory configuration, not a release; a new asset type is a
rule-profile row and the mechanism branches on the type's declared basis.
