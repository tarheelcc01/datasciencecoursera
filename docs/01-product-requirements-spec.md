# Camco Digital Platform — Product Requirements Specification

**Version:** 1.0
**Date:** 2026-02-14
**Status:** Draft

---

## 1. Executive Summary

The Camco Digital Platform is an omnichannel digital ecosystem that owns the consumer relationship across the RV/outdoor lifecycle — from education through ownership to repeat purchase. The platform routes consumers to their preferred purchase channel via a channel-neutral "Buy Box," avoids channel conflict by limiting DTC to approved categories, builds first-party identity for lifecycle value, and empowers dealers through a B2B success portal.

---

## 2. Strategic Principles (Non-Negotiable)

| # | Principle | Implication |
|---|-----------|-------------|
| 1 | Own the consumer relationship across the lifecycle | Every surface builds identity, captures engagement, routes value |
| 2 | Consumer buys through their preferred channel | Buy Box always offers choice; never defaults to one retailer |
| 3 | DTC is mostly OFF | DTC only for: (a) replacement parts not sold elsewhere, (b) consumables subscriptions, (c) extended warranties/service plans, (d) pop-up/event commerce, (e) internal stores |
| 4 | Build first-party identity | Login mandatory where value is exchanged (saved rig, warranty, product registration, app control, checklists) |
| 5 | Events are frictionless data capture | 15–20 second capture → dealer routing |
| 6 | Dealer Locator is day-one critical | Tiers, badges, merit-based ranking, paid placement with trust guardrails |
| 7 | UMAP enforcement is a future add | Design data model to support it; do not expose pricing to consumers now |

---

## 3. Platform Surfaces

### 3A. Consumer "Confidence Engine" Website

**Mission:** Educate, build confidence, support ownership, route purchase intent to the right channel.

#### 3A.1 Home Page

| Element | Description |
|---------|-------------|
| Hero | "Outdoor adventure has never been [rotating word]" — confidence, easier, yours |
| Pathways | Job-to-be-done cards: "I'm getting ready to tow," "I need to set up my campsite," "Something isn't working," "I want to upgrade" |
| Featured content | Seasonal/campaign content blocks |
| Dealer Locator CTA | Persistent "Find a dealer near you" |
| Buy Box promo | "Ready to buy? Choose your store" |

#### 3A.2 Category Hubs

Categories: Hitches/Towing, Sanitation, Water, Power/Electrical, Leveling/Stabilization, Kitchen/Cooking, Climate/Comfort, Covers/Protection.

Each hub includes:

| Section | Details |
|---------|---------|
| Problem entry | "What are you trying to do?" question-based navigation |
| Education blocks | Short explainers, infographics, video embeds |
| FAQs | Collapsible, schema-marked FAQ section |
| Compare tool | Side-by-side feature comparison for 2–4 products |
| "What fits my rig?" | Category-specific fitment tool (rig data input → recommendations) |
| Install decision | "DIY" vs "Install it for me" path |
| Where to Buy CTA | Calls Buy Box component with product context |

#### 3A.3 Product Detail Pages (PDP)

| Section | Details |
|---------|---------|
| Media gallery | Images, 360° views, short videos |
| Specs table | Filterable/sortable technical specifications |
| Manuals & docs | Downloadable PDFs, install guides |
| Install steps | Step-by-step with video |
| Troubleshooting | Common issues + guided flows |
| Good-Better-Best | Comparison to sibling products |
| Compatible items | Cross-sell and "frequently bought together" |
| Where to Buy | Buy Box component |
| Reviews | Syndicated reviews (Bazaarvoice/PowerReviews) |

#### 3A.4 Hitch Selection Tool (MVP)

**Input flow:**
1. Tow vehicle (year/make/model/trim)
2. Trailer type (travel, fifth-wheel, gooseneck, popup, boat, utility)
3. Approximate trailer weight or model
4. Key requirements (anti-sway, weight distribution, clearance constraints)

**Output:**
- Recommended product(s) with confidence explanation
- Install path (DIY guide link or "find an installer" via Dealer Locator)
- "Save my rig" CTA (requires login or email capture → progressive profiling)

**Data:** Consumes vehicle/hitch compatibility database (initially CSV-seeded, API-ready).

#### 3A.5 Support Hub

| Feature | Details |
|---------|---------|
| Knowledge base | Searchable articles, organized by product/category |
| Guided troubleshooting | Decision-tree flows: symptom → diagnosis → solution → parts/service |
| Video library | Install/how-to videos, tagged by product + category |
| Warranty entry | Link to product registration + warranty claim flow |
| Contact support | Form + chat widget + phone |

#### 3A.6 Ownership / Account Area (Authenticated)

| Feature | Details |
|---------|---------|
| Rig profile(s) | Multiple rigs, each with vehicle + trailer + accessories |
| Registered products | Product registration with serial/purchase date, linked to rig |
| Warranty status | Active warranties, claim history, expiration |
| Manuals | Auto-populated from registered products |
| Maintenance reminders | Configurable checklists with push/email reminders |
| Recommended consumables | Routing rules: DTC-approved → direct purchase; others → Buy Box |
| Service/install routing | "Find a dealer who can install this" → Dealer Locator filtered |

---

### 3B. Dealer Locator

#### 3B.1 Consumer-Facing UI

| Feature | Details |
|---------|---------|
| Map view | Interactive map with clustered pins, zoom-to-fit |
| List view | Sortable list alongside or instead of map |
| Geo search | Detect location or enter zip/city |
| Radius filter | 10/25/50/100 mile radius |
| Tier filter | Preferred, Certified, Authorized |
| Badge filter | Install-capable, Inventory Shared, Event Partner, Service Center |
| "Has this item" intent | When called from Buy Box with SKU context: prioritize in-stock dealers |
| Dealer profile page | Address, hours, contact, services, brands, tier badges, cert info, optional inventory highlights |
| Reserve placeholder | "Request product / reserve" button (future BOPIS) |

#### 3B.2 Ranking Logic (Configurable Rules Engine)

**Merit-based uplift factors:**

| Factor | Weight | Notes |
|--------|--------|-------|
| Inventory sharing (in-stock for searched SKU) | Highest | Only when user has "in-stock intent" |
| Training/certification completion | Medium | Based on completion % of required courses |
| Program compliance (assortment, execution) | Medium | Evaluated quarterly |
| Service/install capabilities | Medium | Verified badges |
| Distance from user | High (baseline) | Always a factor |

**Sponsored placement rules:**

| Rule | Enforcement |
|------|-------------|
| Labeled clearly | "Sponsored" badge visible |
| Cannot outrank confirmed in-stock match | Hard rule when in-stock intent is active |
| Above-the-fold share < 15% | Max 1 sponsored in top ~7 results |
| Geo-relevant | Sponsored results must be within user's radius |

#### 3B.3 Admin Console (Internal)

- Manage dealer tiers and badges (CRUD)
- Configure ranking weights (sliders + preview)
- Manage sponsored placements (dealer, dates, budget, geo targeting)
- View locator analytics (searches, clicks, profile views, downstream routing)
- Audit log for ranking changes

---

### 3C. Channel-Neutral Buy Box (Shared Service)

#### 3C.1 UI Component

Displays available purchase channels for a given SKU:

| Channel | Display |
|---------|---------|
| Amazon | Logo + "Buy on Amazon" + price (if allowed) |
| Walmart | Logo + "Buy at Walmart" + price (if allowed) |
| Camping World | Logo + "Buy at Camping World" |
| Find a Dealer | "Find a dealer near you" → Dealer Locator |
| DTC (conditional) | Only when SKU is DTC-approved; labeled by store type |

**Rules:**
- No channel is "default" or pre-selected
- Order of channels is randomized or configured per campaign, not fixed
- DTC option only appears for DTC-approved SKU categories
- "Install it for me" selection prioritizes Dealer Locator with install-capable filter
- "In stock now" selection prioritizes inventory-sharing dealers
- Exclusive partner campaigns can feature one retailer (configurable, time-bound)

#### 3C.2 Tracking

Every Buy Box impression and interaction records:

| Field | Description |
|-------|-------------|
| `sku` | Product SKU |
| `page_source` | URL/context where Buy Box is rendered |
| `user_id` | If authenticated |
| `anonymous_id` | If not authenticated |
| `geo` | User's approximate location |
| `channels_shown` | Array of channels displayed |
| `channel_selected` | Which channel the user chose |
| `timestamp` | ISO 8601 |
| `campaign_id` | If within a campaign context |
| `event_id` | If within event mode |

#### 3C.3 Progressive Profiling

| Level | Trigger | Data Captured |
|-------|---------|---------------|
| L0 | Anonymous visit | anonymous_id, page views, buy box impressions |
| L1 | Value exchange (save rig, checklist, warranty) | email or phone, opt-in consent |
| L2 | Deeper engagement | rig details, preferences, category interests |
| L3 | Full account | login, full rig profile, registered products, warranty |

#### 3C.4 API / Service Layer

```
POST /api/buybox/render
  Input: { sku, context, user_id?, geo? }
  Output: { channels: [...], rules_applied: [...] }

POST /api/buybox/track
  Input: { event_type, sku, channel, user_id?, anonymous_id, geo, metadata }
  Output: { ok: true }
```

---

### 3D. Dealer Portal (B2B) — "Dealer Success Platform"

**Platform:** Shopify Plus (B2B channel) with custom app extensions.

#### 3D.1 Roles (RBAC)

| Role | Permissions |
|------|------------|
| Dealer Owner/GM | Full access, user management, financials |
| Parts Counter/Inside Sales | Catalog, ordering, order history |
| Service Tech | Catalog (read), training, troubleshooting content |
| Dealer Marketing/Admin | Assets, campaigns, training, analytics |

Multi-location dealer groups: a parent account with child store-locations, switchable via dropdown.

#### 3D.2 Catalog & Search

- Full-text SKU search with synonyms and cross-reference codes
- Filters: category, brand, fitment, availability
- Product cards show: image, SKU, title, dealer price, availability indicator
- Cross-reference lookup: enter legacy code → get current SKU
- Product detail: specs, dealer-only assets, install guides, sell sheets

#### 3D.3 Ordering Workflows

| Feature | Details |
|---------|---------|
| Cart management | Save/hold multiple carts, name them, duplicate, mass clear |
| Favorites lists | Per-user saved SKU lists |
| Shopping lists | Shared lists per location |
| Reorder | One-click reorder from order history |
| Quotes | Request quote → approve → convert to order |
| Cart totals | Configurable display: subtotal, estimated freight, dealer discount tier |

#### 3D.4 Inventory & Backorders

| Feature | Details |
|---------|---------|
| Inventory feed | Real-time or near-real-time from ERP/WMS |
| ETA display | "Expected in stock: [date]" for out-of-stock items |
| Out-of-stock visibility | Keep items visible with status badge |
| Backorder handling | Confirm backorder in checkout; include in order confirmation |
| Notifications | Email when backordered item ships or ETA changes |
| Substitution rules | Optional "roll to next available/substitute" (admin-configured) |

#### 3D.5 Document Self-Service

- Invoices (searchable, downloadable PDF)
- Packing slips
- Order history with filters (date, status, SKU)
- Shipment tracking (carrier links)
- A/P email contact management

#### 3D.6 Enablement (Tiered Access)

| Feature | Tier Access |
|---------|-------------|
| Training library (tutorials + Q&A clips) | All tiers |
| Live Teams training events | Preferred + Certified tiers |
| Recordings of live events | Preferred + Certified tiers |
| Asset library (signage, promo sheets, images, videos) | All tiers |
| Stock layout/workspace options (3–5 standard layouts) | Certified+ |
| Planogram walkthrough (1/year or 2/year for qualifying) | Preferred tier |

#### 3D.7 Campaigns & Programs

- Active campaigns dashboard with eligibility status
- Campaign assets (downloadable, formatted)
- Execution how-to guides
- Dealer tier dashboard: current tier, progress to next, requirements checklist
- Program compliance scoring

#### 3D.8 Integrations

| System | Data |
|--------|------|
| ERP (SAP/Oracle) | Pricing, invoices, packing slips, order history |
| WMS/Inventory | ATP, ETA, stock levels |
| Dealer systems (IDS/Lightspeed) | Item list exports with images, price files |
| CDP | Dealer engagement events, training completion |

#### 3D.9 Governance

- Dealer content is strictly separated from consumer content
- UMAP/margin guidance is dealer-only (data model supports it; UI hidden until activated)
- Dealer pricing never exposed to consumer surfaces

---

### 3E. Shopify Multi-Store Ecosystem

#### 3E.1 Store Definitions

| Store | Mission | SKU Eligibility | Audience |
|-------|---------|-----------------|----------|
| Parts Store | Replacement parts not available through other channels | DTC-approved parts only (non-channel SKUs) | Consumers |
| Consumables Subscription Store | Subscription + reorder for consumable products | Consumable SKUs only | Consumers |
| Warranty/Protection Store | Extended warranties, service plans | Warranty/protection plan SKUs | Consumers |
| Pop-up/Event Store | Temporary event-specific commerce | Event-approved SKUs (curated per event) | Event attendees |
| Employee Store | Internal employee purchases | All SKUs, employee pricing | Employees |
| CX Warranty Fulfillment Store | Warranty replacement fulfillment | Warranty-eligible replacement SKUs | Internal CX team |
| Sales Samples Store | Sample ordering for sales team | Sample-eligible SKUs | Sales reps |

#### 3E.2 SKU Governance Rules

```
Rule 1: SKU cannot appear in Parts Store if it is sold through ANY retail/dealer channel
Rule 2: SKU cannot appear in Consumables Store if it is NOT tagged as "consumable"
Rule 3: Warranty Store only lists protection plan SKUs
Rule 4: Event Store SKUs are curated per-event by trade marketing
Rule 5: Employee Store inherits full catalog but applies employee pricing rules
Rule 6: CX Fulfillment and Sales Samples stores are restricted to internal IP ranges + SSO
Rule 7: No store may display UMAP pricing to consumers (future enforcement)
```

#### 3E.3 Shared Identity

All stores share Camco unified identity:
- Single login (email/phone magic link + optional password)
- Profile, rig data, and registered products persist across stores
- Purchase history aggregated in account area

---

### 3F. Event Mode

#### 3F.1 QR Journeys

Each event has 1–N QR codes, each linked to a category journey:

| Journey | Flow |
|---------|------|
| Towing Confidence | Scan → "What do you tow?" → Hitch recommendation → Save rig → Buy Box |
| Sanitation Setup | Scan → "New to RV sanitation?" → Quick education → Product recommendations → Buy Box |
| Power/Electrical | Scan → "How do you power your rig?" → Product guide → Buy Box |
| Leveling | Scan → "What's your setup?" → Leveling recommendation → Buy Box |

#### 3F.2 Capture Form (15–20 seconds)

**Required:** Email OR phone number
**Optional:** First name, last name, rig type, primary interest category

Form design:
- Large touch targets (kiosk/tablet)
- Single-page form, no scrolling
- Auto-advance on valid input
- Consent checkbox (pre-checked where legally allowed, unchecked otherwise)

#### 3F.3 Immediate Next Steps

After capture:
- "Your checklist has been saved" (email sent)
- "See your recommended products" (Buy Box)
- "Find a dealer near home" (Dealer Locator)
- "Save your rig profile" (deeper profiling)

#### 3F.4 Post-Event Automation

| Timing | Action |
|--------|--------|
| Immediate | Welcome email/SMS with saved content + Buy Box links |
| Day 2 | "Complete your rig profile" CTA |
| Day 5 | Dealer routing: "Find your local [tier] dealer" |
| Day 14 | Product recommendations based on captured interests |
| Day 30 | Engagement check: opened/clicked → continue; no engagement → reduce cadence |

Attribution: `event_id`, `event_location`, `campaign_id`, `qr_journey_id` attached to profile.

---

### 3G. Mobile Apps

#### 3G.1 Unification Strategy

- One Camco login across all product-control apps
- Shared SDK/module for authentication, profile, and analytics
- Each product-control app retains its Bluetooth/wireless control UI
- Shared features added via embedded webviews or native modules

#### 3G.2 Features

| Feature | Source |
|---------|--------|
| Bluetooth device control | Existing native code per product |
| Device pairing to account | New: link device serial to user profile |
| How-to content | Webview → Confidence Engine support hub |
| Troubleshooting | Webview → guided troubleshooting |
| Warranty | Webview → warranty registration + status |
| Parts ordering (DTC-approved) | Deep link → Parts Store or Buy Box |
| Maintenance reminders | Native push notifications + checklist UI |
| Checklists | Native or webview, synced to profile |

#### 3G.3 Analytics Integration

- All app events flow to CDP (Segment/mParticle)
- Device pairing events, control actions, content views, purchase intent tracked
- App sessions linked to unified user identity

---

## 4. Authentication & Identity

### 4.1 Authentication Methods

| Method | Use Case |
|--------|----------|
| Email magic link | Primary consumer login |
| Phone magic link (SMS) | Alternative consumer login; event capture |
| Password (optional) | For users who prefer traditional login |
| SSO (SAML/OIDC) | Dealer portal, internal tools |
| Social login (Google/Apple) | Optional consumer convenience |

### 4.2 RBAC Roles

| Role | Scope |
|------|-------|
| `consumer` | Consumer website, apps, DTC stores |
| `dealer_owner` | Dealer portal: full access |
| `dealer_parts` | Dealer portal: catalog + ordering |
| `dealer_tech` | Dealer portal: catalog (read) + training |
| `dealer_marketing` | Dealer portal: assets + campaigns + analytics |
| `internal_sales` | Internal tools, sample store |
| `internal_cx` | CX tools, warranty fulfillment store |
| `internal_admin` | Admin consoles, all tools |

### 4.3 Identity Resolution

- Anonymous visitors tracked via `anonymous_id` (cookie/device fingerprint)
- On login/capture, `anonymous_id` merged into `user_id`
- Cross-device identity via authenticated sessions
- CDP handles identity graph (Segment/mParticle)

---

## 5. Analytics Requirements

### 5.1 Core Funnels

| Funnel | Stages |
|--------|--------|
| Education → Purchase | Page view → Category hub → Tool usage → Buy Box impression → Channel selection |
| Locator → Dealer | Locator search → Results view → Dealer click → Profile view → Action (call/directions/reserve) |
| Event → Conversion | QR scan → Capture → Follow-up open → Buy Box → Channel selection |
| Dealer Enablement | Training view → Completion → Certification → Ordering increase |

### 5.2 KPIs

| Metric | Definition |
|--------|------------|
| Buy Box conversion rate | Channel selections / Buy Box impressions |
| Channel mix | % distribution across channels |
| Locator engagement rate | Dealer actions / Locator searches |
| In-stock routing success | Dealer clicks when in-stock intent matched |
| Event capture rate | Captures / QR scans |
| Event-to-purchase rate | Channel selections from event-captured profiles |
| Profile completion rate | L3 profiles / L1 captures |
| Dealer training completion | % of assigned courses completed per tier |
| LTV proxy score | Composite: registrations + repeat actions + engagement depth |

### 5.3 Cohort Analysis

- Cohorts by: acquisition source, event, category interest, rig type, dealer tier
- Time-series: 7/30/90/180-day engagement windows
- Repeat action tracking: re-visits, additional registrations, repeat Buy Box usage

---

## 6. Content Supply Chain

### 6.1 Content Atom Model

Every content piece is authored as a "content atom" that generates:

| Derivative | Format | Use |
|------------|--------|-----|
| Tutorial | 5–7 min video + transcript | Website, portal, app |
| Q&A Shorts | 5–15 × 60–120 sec clips | Website, social, portal, event kiosk |
| One-pager (consumer) | PDF/web | Website, event handout |
| One-pager (dealer) | PDF/web | Portal, dealer asset library |
| Signage/layout assets | Print-ready files | Dealer physical spaces |
| Syndication pack | Formatted per retailer spec | Amazon A+, Walmart Rich Media, etc. |

### 6.2 Content Taxonomy

**Dimensions:**
- Category (Hitches, Sanitation, Water, Power, Leveling, etc.)
- Product family
- Content type (tutorial, Q&A, one-pager, signage, syndication)
- Audience (consumer, dealer, internal)
- Lifecycle stage (education, purchase, ownership, service)
- Skill level (beginner, intermediate, advanced)
- Format (video, PDF, web, image)

Tags are shared across Confidence Engine and Dealer Portal. Content tagged `audience:dealer` is only visible in Portal; `audience:consumer` is only visible on consumer surfaces.

---

## 7. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Page load (LCP) | < 2.5s |
| Time to interactive | < 3.5s |
| Uptime | 99.9% |
| Mobile responsive | All consumer surfaces |
| Accessibility | WCAG 2.1 AA |
| SEO | SSR/SSG for all public pages, structured data |
| Internationalization | English (US) MVP; i18n-ready architecture |
| Security | OWASP Top 10 compliance, SOC 2 alignment |
| Privacy | CCPA/GDPR consent management, preference center |
