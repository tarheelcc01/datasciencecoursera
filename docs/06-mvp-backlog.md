# Camco Digital Platform — MVP Backlog

## 1. Release Strategy

### MVP (Release 1)
Core platform with enough surface area to prove the model: educate consumers, route to channels, capture identity, support dealers, and measure everything.

### Phase 2
Deep integrations, advanced features, and optimization based on MVP learnings.

### Phase 3
Personalization, advanced analytics, and ecosystem expansion.

---

## 2. MVP Backlog — Prioritized

### Epic 1: Platform Foundation

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| F-01 | Set up Next.js 14 monorepo with App Router, TypeScript, Tailwind, shadcn/ui | P0 | None |
| F-02 | Set up PostgreSQL database with schema migrations (Prisma or Drizzle ORM) | P0 | None |
| F-03 | Implement authentication: email magic link, phone magic link, optional password | P0 | F-01 |
| F-04 | Implement RBAC middleware (consumer, dealer roles, internal admin) | P0 | F-03 |
| F-05 | Set up CDP integration (Segment) with base event tracking | P0 | F-01 |
| F-06 | Set up CMS integration for content management (headless CMS or MDX) | P1 | F-01 |
| F-07 | Implement progressive profiling engine (L0 → L3 tracking) | P0 | F-03, F-05 |
| F-08 | Design system: Tailwind config, shadcn/ui component library, tokens | P0 | F-01 |

### Epic 2: Confidence Engine (Consumer Website)

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| CE-01 | Home page: hero, job-to-be-done pathways, featured content, dealer CTA | P0 | F-01, F-08 |
| CE-02 | Category hub template: problem entry, education blocks, FAQ, compare, products grid | P0 | F-01, F-06, F-08 |
| CE-03 | Implement Hitches & Towing category hub (MVP category #1) | P0 | CE-02 |
| CE-04 | Implement Sanitation category hub (MVP category #2) | P1 | CE-02 |
| CE-05 | Implement Water category hub (MVP category #3) | P1 | CE-02 |
| CE-06 | Product Detail Page template: media, specs, install, troubleshoot, GBB, compatible, Buy Box | P0 | F-01, F-06, BB-01 |
| CE-07 | Product data import pipeline (initial catalog load) | P0 | F-02 |
| CE-08 | Hitch Selection Tool v1: vehicle input, trailer input, recommendation engine, save rig | P0 | F-02, F-03, CE-03 |
| CE-09 | Vehicle/hitch compatibility database (CSV seed + API service) | P0 | F-02 |
| CE-10 | Support hub: knowledge base with search + article pages | P1 | F-06 |
| CE-11 | Video library page with category/product tagging | P1 | F-06 |
| CE-12 | Guided troubleshooting flow engine (decision tree) | P2 | F-06 |
| CE-13 | Account area: profile, rig management CRUD | P0 | F-03 |
| CE-14 | Account area: product registration flow | P0 | F-03, F-02 |
| CE-15 | Account area: warranty status display | P1 | CE-14 |
| CE-16 | Account area: maintenance reminders/checklists | P1 | CE-13 |
| CE-17 | Account area: recommended products (with routing rules) | P1 | CE-13, BB-01 |
| CE-18 | Global search (full-text across products, articles, videos) | P1 | F-02, F-06 |
| CE-19 | SEO: SSR/SSG configuration, structured data (JSON-LD), sitemap | P0 | CE-01 |
| CE-20 | Responsive design QA: mobile, tablet, desktop for all templates | P0 | CE-01 through CE-08 |

### Epic 3: Buy Box

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| BB-01 | Buy Box UI component (channel list, logos, links) | P0 | F-08 |
| BB-02 | Buy Box API: `/api/buybox/render` — returns channels per SKU with rules | P0 | F-02 |
| BB-03 | Buy Box tracking: `/api/buybox/track` — logs impressions, clicks | P0 | F-05 |
| BB-04 | DTC eligibility rules engine (show DTC only for approved categories) | P0 | F-02, BB-02 |
| BB-05 | Channel display rules: no defaults, randomized/configured order | P0 | BB-02 |
| BB-06 | "Install it for me" path: routes to Dealer Locator with install-capable filter | P0 | BB-01, DL-01 |
| BB-07 | Campaign/exclusive partner configuration | P1 | BB-02 |
| BB-08 | Buy Box analytics dashboard (admin) | P1 | BB-03, F-05 |

### Epic 4: Dealer Locator

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| DL-01 | Locator page: map + list view, geo search, radius filter | P0 | F-01, F-02 |
| DL-02 | Dealer data model + import pipeline (initial dealer load) | P0 | F-02 |
| DL-03 | Tier and badge display on dealer cards and profile pages | P0 | DL-01, DL-02 |
| DL-04 | Dealer profile page: address, hours, contact, services, badges, certifications | P0 | DL-01, DL-02 |
| DL-05 | Ranking engine v1: distance + tier + badge-based scoring | P0 | DL-02 |
| DL-06 | Sponsored placement support (with guardrails enforcement) | P1 | DL-05 |
| DL-07 | Filter by badges (install-capable, service center, etc.) | P0 | DL-01, DL-03 |
| DL-08 | "Has this item" intent (when called from Buy Box with SKU context) | P1 | DL-05, BB-06 |
| DL-09 | Locator event tracking (searches, clicks, actions) | P0 | DL-01, F-05 |
| DL-10 | Admin: manage tiers, badges (CRUD) | P0 | DL-02 |
| DL-11 | Admin: ranking weight configuration with preview | P1 | DL-05 |
| DL-12 | Admin: sponsored placement management | P1 | DL-06 |
| DL-13 | Admin: locator analytics dashboard | P1 | DL-09 |
| DL-14 | Maps integration (Google Maps or Mapbox) | P0 | DL-01 |

### Epic 5: Event Mode

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| EV-01 | Event landing page template (journey selection) | P0 | F-01, F-08 |
| EV-02 | QR code generation service (per event + journey) | P0 | F-02 |
| EV-03 | Capture form: email/phone + optional fields, 15–20 sec flow | P0 | EV-01, F-07 |
| EV-04 | Post-capture next steps: checklist, Buy Box, Dealer Locator | P0 | EV-03, BB-01, DL-01 |
| EV-05 | Event attribution in user profile | P0 | EV-03, F-07 |
| EV-06 | Kiosk/tablet mode (large touch targets, no nav chrome) | P0 | EV-01 |
| EV-07 | Admin: event CRUD + QR code management | P1 | EV-02 |
| EV-08 | Post-event automation integration (Klaviyo triggers) | P1 | EV-05, F-05 |
| EV-09 | Event analytics (scans, captures, follow-up, conversion) | P1 | EV-05, F-05 |

### Epic 6: Identity & CDP Foundation

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| ID-01 | Anonymous ID generation and tracking | P0 | F-05 |
| ID-02 | Identity resolution: anonymous → authenticated merge | P0 | F-03, ID-01 |
| ID-03 | Segment CDP setup: event routing, user traits sync | P0 | F-05 |
| ID-04 | Klaviyo integration: user sync + event triggers | P1 | ID-03 |
| ID-05 | Consent management: capture, store, honor preferences | P0 | F-03 |

### Epic 7: Dealer Portal (Navigation + Foundation)

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| DP-01 | Dealer portal shell: auth, nav, dashboard layout (Shopify B2B) | P0 | F-03 |
| DP-02 | Dealer portal dashboard: order summary, tier status, campaigns, training | P0 | DP-01 |
| DP-03 | Catalog search + product display (basic) | P1 | DP-01 |
| DP-04 | Training library: browse, view, track completion | P1 | DP-01, F-06 |
| DP-05 | Asset library: browse, download | P1 | DP-01, F-06 |
| DP-06 | Tier dashboard: current tier, progress, requirements | P1 | DP-01 |

### Epic 8: Mobile Login Unification

| ID | Story | Priority | Dependencies |
|----|-------|----------|-------------|
| MA-01 | Auth SDK/module: shared login flow for all product-control apps | P0 | F-03 |
| MA-02 | Profile sync: rig data, registered products accessible in app | P1 | MA-01 |
| MA-03 | Device pairing to user account | P1 | MA-01, F-02 |
| MA-04 | Push notification infrastructure | P2 | MA-01 |

---

## 3. MVP Dependency Graph

```
F-01 (Next.js setup)
 ├── F-03 (Auth)
 │    ├── F-04 (RBAC)
 │    ├── F-07 (Progressive profiling)
 │    ├── CE-13 (Account area)
 │    │    ├── CE-14 (Product registration)
 │    │    └── CE-16 (Checklists)
 │    ├── ID-02 (Identity resolution)
 │    ├── MA-01 (Mobile auth SDK)
 │    └── DP-01 (Dealer portal shell)
 │         ├── DP-02 (Dashboard)
 │         ├── DP-03 (Catalog)
 │         └── DP-04 (Training)
 ├── F-05 (CDP/Segment)
 │    ├── ID-01 (Anonymous tracking)
 │    ├── ID-03 (Segment setup)
 │    ├── BB-03 (Buy Box tracking)
 │    └── DL-09 (Locator tracking)
 ├── F-08 (Design system)
 │    ├── CE-01 (Home page)
 │    ├── BB-01 (Buy Box component)
 │    ├── DL-01 (Locator page)
 │    └── EV-01 (Event landing)
 └── F-06 (CMS)
      ├── CE-02 (Category hub template)
      └── CE-10 (Support hub)

F-02 (Database)
 ├── CE-07 (Product import)
 ├── CE-08 (Hitch selector)
 ├── CE-09 (Vehicle DB)
 ├── DL-02 (Dealer import)
 │    └── DL-05 (Ranking engine)
 ├── BB-02 (Buy Box API)
 │    └── BB-04 (DTC rules)
 └── EV-02 (QR generation)
```

---

## 4. Phase 2 Backlog (Post-MVP)

| ID | Story | Priority |
|----|-------|----------|
| P2-01 | Inventory sharing feeds from dealers → locator in-stock ranking | P0 |
| P2-02 | "In stock now" intent: prioritize inventory-sharing dealers in locator | P0 |
| P2-03 | BOPIS/reserve integration for advanced dealers | P1 |
| P2-04 | Dealer portal: full ordering workflow (cart, quotes, checkout) | P0 |
| P2-05 | Dealer portal: ERP integration (invoices, packing slips, order history) | P0 |
| P2-06 | Dealer portal: inventory/ETA display in catalog | P0 |
| P2-07 | Dealer portal: backorder management + notifications | P1 |
| P2-08 | Dealer portal: cross-reference search (legacy codes) | P1 |
| P2-09 | Consumables subscription store (Shopify) | P1 |
| P2-10 | Warranty/protection plan store (Shopify) | P1 |
| P2-11 | Employee store (Shopify, internal) | P2 |
| P2-12 | CX warranty fulfillment store (Shopify, internal) | P2 |
| P2-13 | Sales samples store (Shopify, internal) | P2 |
| P2-14 | Pop-up/event store (Shopify) | P1 |
| P2-15 | Advanced locator: A/B test ranking algorithms | P2 |
| P2-16 | Warranty claim flow (submit, track, fulfill) | P1 |
| P2-17 | Dealer portal: campaign execution tracking | P1 |
| P2-18 | Dealer portal: live Teams training event integration | P2 |
| P2-19 | Content syndication pack generator | P2 |
| P2-20 | Mobile app: maintenance reminders with push notifications | P1 |

---

## 5. Phase 3 Backlog (Future)

| ID | Story | Priority |
|----|-------|----------|
| P3-01 | Personalized recommendations based on rig profile + engagement | P1 |
| P3-02 | LTV scoring model with ML-based predictions | P2 |
| P3-03 | Advanced cohort analytics and automated reporting | P1 |
| P3-04 | UMAP enforcement: monitoring + alerting | P1 |
| P3-05 | Dealer portal: IDS/Lightspeed export integration | P2 |
| P3-06 | Dealer portal: planogram walkthrough scheduling | P2 |
| P3-07 | Multi-language support (Spanish first) | P2 |
| P3-08 | AI-powered troubleshooting (chatbot with product knowledge) | P2 |
| P3-09 | Expand selection tools to additional categories (leveling, power) | P1 |
| P3-10 | Social login (Google, Apple) | P2 |

---

## 6. Sprint Planning Guidance

### Sprint 0 (Foundation)
- F-01, F-02, F-03, F-05, F-08
- Design system tokens, auth flow, database schema, Segment setup

### Sprint 1–2 (Core Surfaces)
- CE-01, CE-02, CE-03, CE-06, CE-07
- BB-01, BB-02, BB-03
- DL-01, DL-02, DL-03, DL-04, DL-14

### Sprint 3–4 (Tools + Identity)
- CE-08, CE-09 (Hitch Selector)
- CE-13, CE-14 (Account area)
- F-07, ID-01, ID-02, ID-05
- DL-05, DL-07, DL-09, DL-10

### Sprint 5–6 (Events + Portal Foundation)
- EV-01, EV-02, EV-03, EV-04, EV-05, EV-06
- DP-01, DP-02
- MA-01

### Sprint 7–8 (Polish + Launch Prep)
- CE-04, CE-05 (additional category hubs)
- CE-19, CE-20 (SEO, responsive QA)
- BB-06, BB-07
- DL-06, DL-11, DL-12, DL-13
- DP-03, DP-04, DP-05, DP-06
- Integration testing, performance optimization, accessibility audit
