# Chain8:Site - Business Requirements & Functionality

> Audience: product owners, business analysts, and anyone evaluating what
> Chain8:Site **does for the business**. For architecture read
> `README.md`; for wire-level detail read `DESIGN.md`.

## 1. Business Purpose

Chain8:Site is the **public face of the multi-asset settlement chain**
(chain8.dev). It delivers:

- **The buyer's evaluation surface** - what a settlement chain is in this
  stack, what each service does, what the shared client contract gives an
  integrator, and which guarantees the chain enforces, so an issuer, a bank,
  or a validator operator can evaluate Chain8 without reading code.
- **The compliance story in business language** - one supply authority, a
  per-asset daily backing test, deterministic finality, admission bound to a
  verified legal entity, and records retained for the jurisdiction's horizon.
- **The integrator's entry point** - the developer lifecycle, the three
  protocol flows, and the full API surface generated from each service's own
  OpenAPI specification.

## 2. Target Audience

| Persona | What they need from the site |
|---|---|
| Issuer evaluating a settlement rail | what the chain enforces, per asset |
| Compliance officer | the reserve test and the retention story |
| Validator operator | finality, key boundary, validator set as runtime data |
| Integrator developer | SDK, API surface, the lifecycle to enroll a deployment |

## 3. Capabilities Delivered

| Capability | Where |
|---|---|
| Product overview per service | `/docs/products/{node,issuer,reserve,regulatory}` |
| Operator console story | `/docs/apps/admin` |
| Shared client contract | `/docs/sdk` |
| Security posture and invariants | `/docs/security` |
| Developer lifecycle and samples | `/docs/developers`, `/docs/samples` |
| Interactive API reference | `/docs/api/{node,issuer,reserve,regulatory}` |
| Harvested reference dossier | `/docs/reference/**` |
| Legal pages | `/privacy`, `/terms` |

## 4. Business Rules & Invariants

1. No capability is advertised that a unit repository does not implement.
2. No unit's documentation is duplicated on the site; it is harvested.
3. The site carries no personal data of its own.
4. Every footer legal link resolves to a real page.
5. The site builds from public sources only.

## 5. KPIs / Success Criteria

| KPI | Signal |
|---|---|
| Time to first understanding | a visitor reaches the product inventory and the invariants from the landing page in one scroll |
| Build reliability | the CI lane builds green on every push to `main` |
| Content freshness | zero drift between the site and the unit repositories (harvested at build time) |
| Route integrity | zero broken links (the build fails otherwise) |

## 6. Dependencies & Reliance on Other Services

| Dependency | Why |
|---|---|
| `@sentin8/site-engine` | the theme, components, config factory, harvester, and scaffolder |
| The Chain8 unit repositories | every product, app, and SDK page and its harvested docs |
| GitHub Pages | hosting and TLS termination for the marketing site |
| Sentin8 CI (`site.yml`) | the build and deploy lane |

## 7. Acceptance Criteria

1. `chain8.dev` serves the landing page with the eyebrow, positioning title,
   and long description from the inventory.
2. The four product pages, the app page, and the SDK page exist and link to
   their harvested reference pages.
3. The security page states the chain invariants and the inherited pillars.
4. The developers and samples pages describe the three protocol flows.
5. `/privacy` and `/terms` resolve.
6. The family showcase links to sentin8.dev and bank8.dev.
7. `npm run build` completes with zero broken links.
8. Chain8 appears in the navbar dropdown and footer of every sibling site in
   the family.

## 8. Open Business Questions

- Should the site publish a live reserve-test summary for the seeded
  jurisdiction profile once an environment is provisioned?
- Should the site carry a public changelog per service once each repo ships
  a `CHANGELOG.md`?
