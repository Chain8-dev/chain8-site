# Chain8:Site - chain8.dev
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Website](https://img.shields.io/badge/website-chain8.dev-1a73e8.svg)](https://chain8.dev/)

> The Chain8 public website at [chain8.dev](https://chain8.dev): the multi-asset
> settlement chain, its four services, the operator console, and the shared
> client contract - with the chain's own invariants and the inherited security
> posture front and center. Built on `@sentin8/site-engine` (Docusaurus v3).
> Program design of record: `design/sentin8-websites-design.md` (WEB §4.5).

## 1. Summary

chain8.dev is the Chain8 vertical's product site: a landing page detailing the
settlement chain, the issuer control surface, the reserve ledger and the
regulatory surfaces; per-product pages with use cases and API surfaces; the
vertical's security invariants; the developer lifecycle and samples; and a
**Reference** section harvested at build time from each unit repo's own docs -
the repositories stay the source of truth.

## 2. Motivation

A settlement chain's guarantees are the product: one supply authority, a
per-asset backing test, deterministic finality, and post-quantum keys held only at
the signing boundary. This site is that layer, harvested so the published story
never drifts from the code that implements it.

## 3. Architecture

```mermaid
graph TD
    SJ["site.json"] --> BUILD["docusaurus build"]
    ENGINE["@sentin8/site-engine (pinned)"] --> BUILD
    DOCS["docs/** (hand-authored)"] --> BUILD
    REPOS["Chain8-dev repos (public)"] -- "harvest.mjs" --> REF["docs/reference/ (gitignored)"]
    REF --> BUILD
    BUILD --> PAGES["GitHub Pages (chain8.dev)"]
```

## 4. Content map

| Route | Content |
|---|---|
| `/` | Hero + system map - product cards - app - SDK - invariant pillars - platform showcase |
| `/docs/` | Vertical overview |
| `/docs/products/{node,issuer,reserve,regulatory}` | Per product: use cases, architecture, business rules, security |
| `/docs/apps/admin` | The operator console: SDUI host over the service pages |
| `/docs/sdk/` | The shared client contract |
| `/docs/security/` | Vertical invariants + inherited platform pillars |
| `/docs/developers/` - `/docs/samples/` | Dev story - the three protocol flows |
| `/docs/api/{unit}/` | Interactive OpenAPI reference (harvested from the unit `docs/openapi.json`) |
| `/docs/reference/{unit}/` | Harvested README/DESIGN/BUSINESS per unit |
| `/privacy` - `/terms` | Vertical legal pages (also every footer legal link target) |

## 5. Development

```bash
npm install
npm run harvest   # renders docs/reference/ + docs/api/ from sibling repos
npm start
npm run build     # fails on broken links
```

Adding a unit: edit `site.json` -> add the hand-authored page -> the harvester
picks up the repo trio automatically.

## 6. Deployment

Push to `main` -> `ci.yml` calls `Sentin8/sentin8-ci site.yml@ci-v3` ->
harvest -> build -> deploy to GitHub Pages. A pull request builds without
deploying; the weekly schedule re-harvests harvested content; workflow_dispatch
rebuilds on demand. The site carries no release lane - the push lane is the
publish path. Custom domain via `static/CNAME` (operator DNS step).

---

**Architecture & Design:** Chain8:Site and its underlying concepts were
designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
