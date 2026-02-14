# Camco Digital Platform — Next.js Component List & Folder Structure

## 1. Monorepo Structure

```
camco-digital-platform/
├── apps/
│   ├── web/                          # Consumer Confidence Engine (Next.js 14+)
│   ├── admin/                        # Admin Console (Next.js 14+)
│   └── dealer-portal/                # Dealer Portal frontend (if custom; or Shopify theme)
│
├── packages/
│   ├── ui/                           # Shared component library (shadcn/ui based)
│   ├── database/                     # Prisma/Drizzle schema + migrations + client
│   ├── auth/                         # Shared authentication logic
│   ├── analytics/                    # Event tracking SDK + taxonomy types
│   ├── buybox/                       # Buy Box service logic + component
│   ├── locator/                      # Dealer Locator service logic
│   ├── types/                        # Shared TypeScript types
│   └── config/                       # Shared config (Tailwind, ESLint, TSConfig)
│
├── services/
│   ├── identity/                     # Identity resolution service
│   ├── ranking/                      # Dealer ranking engine
│   ├── eligibility/                  # SKU store eligibility rules engine
│   └── profiling/                    # Progressive profiling engine
│
├── turbo.json                        # Turborepo config
├── package.json
├── pnpm-workspace.yaml
└── tsconfig.json
```

---

## 2. Consumer Web App (`apps/web/`)

```
apps/web/
├── app/                              # Next.js App Router
│   ├── layout.tsx                    # Root layout: providers, nav, footer
│   ├── page.tsx                      # Home page
│   ├── globals.css                   # Tailwind imports + custom CSS
│   │
│   ├── (marketing)/                  # Route group: public pages
│   │   ├── layout.tsx                # Marketing layout (full nav + footer)
│   │   │
│   │   ├── categories/
│   │   │   ├── page.tsx              # Category index
│   │   │   └── [slug]/
│   │   │       ├── page.tsx          # Category hub (dynamic)
│   │   │       └── loading.tsx
│   │   │
│   │   ├── products/
│   │   │   └── [slug]/
│   │   │       ├── page.tsx          # Product detail page
│   │   │       └── loading.tsx
│   │   │
│   │   ├── tools/
│   │   │   ├── page.tsx              # Tools index
│   │   │   ├── hitch-selector/
│   │   │   │   └── page.tsx          # Hitch Selection Tool
│   │   │   └── compare/
│   │   │       └── page.tsx          # Product comparison tool
│   │   │
│   │   ├── support/
│   │   │   ├── page.tsx              # Support hub index
│   │   │   ├── knowledge-base/
│   │   │   │   ├── page.tsx          # KB index
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # KB article
│   │   │   ├── troubleshooting/
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # Troubleshooting flow
│   │   │   ├── videos/
│   │   │   │   ├── page.tsx          # Video library
│   │   │   │   └── [slug]/
│   │   │   │       └── page.tsx      # Video detail
│   │   │   ├── warranty/
│   │   │   │   ├── register/
│   │   │   │   │   └── page.tsx      # Product registration form
│   │   │   │   └── claim/
│   │   │   │       └── page.tsx      # Warranty claim form
│   │   │   └── contact/
│   │   │       └── page.tsx          # Contact page
│   │   │
│   │   └── dealers/
│   │       ├── page.tsx              # Dealer Locator
│   │       └── [slug]/
│   │           └── page.tsx          # Dealer profile
│   │
│   ├── (account)/                    # Route group: authenticated pages
│   │   ├── layout.tsx                # Account layout (sidebar nav)
│   │   ├── account/
│   │   │   ├── page.tsx              # Account dashboard
│   │   │   ├── profile/
│   │   │   │   └── page.tsx          # Edit profile
│   │   │   ├── rigs/
│   │   │   │   ├── page.tsx          # Rig list
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx      # Add rig
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx      # Rig detail/edit
│   │   │   ├── products/
│   │   │   │   └── page.tsx          # Registered products
│   │   │   ├── warranty/
│   │   │   │   └── page.tsx          # Warranty status
│   │   │   ├── checklists/
│   │   │   │   └── page.tsx          # Maintenance checklists
│   │   │   └── settings/
│   │   │       └── page.tsx          # Account settings + consent
│   │
│   ├── (events)/                     # Route group: event mode
│   │   ├── layout.tsx                # Minimal chrome layout (kiosk mode)
│   │   └── events/
│   │       ├── [slug]/
│   │       │   ├── page.tsx          # Event landing + journey selection
│   │       │   └── [journey]/
│   │       │       └── page.tsx      # Journey flow + capture
│   │
│   ├── (auth)/                       # Route group: auth pages
│   │   ├── layout.tsx                # Centered auth layout
│   │   └── auth/
│   │       ├── login/
│   │       │   └── page.tsx
│   │       ├── register/
│   │       │   └── page.tsx
│   │       └── verify/
│   │           └── page.tsx
│   │
│   └── api/                          # API routes
│       ├── buybox/
│       │   ├── render/
│       │   │   └── route.ts          # POST: render Buy Box channels
│       │   └── track/
│       │       └── route.ts          # POST: track Buy Box events
│       ├── locator/
│       │   ├── search/
│       │   │   └── route.ts          # GET: search dealers
│       │   └── dealer/
│       │       └── [id]/
│       │           └── route.ts      # GET: dealer details
│       ├── tools/
│       │   └── hitch-selector/
│       │       └── route.ts          # POST: hitch recommendation
│       ├── identity/
│       │   ├── auth/
│       │   │   └── route.ts          # POST: login/register
│       │   ├── profile/
│       │   │   └── route.ts          # GET/PUT: user profile
│       │   └── progressive-capture/
│       │       └── route.ts          # POST: progressive profiling
│       ├── content/
│       │   ├── categories/
│       │   │   └── route.ts
│       │   ├── products/
│       │   │   └── route.ts
│       │   └── articles/
│       │       └── route.ts
│       ├── events/
│       │   ├── capture/
│       │   │   └── route.ts          # POST: event capture form
│       │   └── [id]/
│       │       └── route.ts          # GET: event details
│       └── analytics/
│           └── track/
│               └── route.ts          # POST: server-side event tracking
│
├── components/                       # App-specific components
│   ├── layout/
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── mobile-nav.tsx
│   │   ├── sidebar-nav.tsx
│   │   └── breadcrumbs.tsx
│   │
│   ├── home/
│   │   ├── hero-section.tsx
│   │   ├── job-pathways.tsx
│   │   ├── category-grid.tsx
│   │   └── featured-content.tsx
│   │
│   ├── category/
│   │   ├── problem-entry.tsx
│   │   ├── education-block.tsx
│   │   ├── faq-section.tsx
│   │   ├── product-grid.tsx
│   │   ├── compare-tool.tsx
│   │   └── install-decision.tsx
│   │
│   ├── product/
│   │   ├── media-gallery.tsx
│   │   ├── specs-table.tsx
│   │   ├── install-steps.tsx
│   │   ├── troubleshoot-guide.tsx
│   │   ├── good-better-best.tsx
│   │   ├── compatible-products.tsx
│   │   └── reviews-section.tsx
│   │
│   ├── tools/
│   │   ├── hitch-selector/
│   │   │   ├── vehicle-step.tsx
│   │   │   ├── trailer-step.tsx
│   │   │   ├── requirements-step.tsx
│   │   │   ├── results-step.tsx
│   │   │   └── save-rig-prompt.tsx
│   │   └── step-wizard.tsx           # Shared multi-step wizard
│   │
│   ├── account/
│   │   ├── rig-card.tsx
│   │   ├── rig-form.tsx
│   │   ├── registration-form.tsx
│   │   ├── warranty-status-card.tsx
│   │   ├── checklist-card.tsx
│   │   └── recommended-products.tsx
│   │
│   ├── events/
│   │   ├── journey-selector.tsx
│   │   ├── capture-form.tsx
│   │   ├── post-capture-actions.tsx
│   │   └── kiosk-wrapper.tsx
│   │
│   └── support/
│       ├── search-bar.tsx
│       ├── article-card.tsx
│       ├── video-card.tsx
│       └── troubleshoot-flow.tsx
│
├── hooks/                            # Custom React hooks
│   ├── use-auth.ts
│   ├── use-rig-profiles.ts
│   ├── use-buybox.ts
│   ├── use-locator.ts
│   ├── use-analytics.ts
│   ├── use-progressive-profile.ts
│   └── use-geolocation.ts
│
├── lib/                              # Utility functions
│   ├── api-client.ts                 # Typed API client
│   ├── auth.ts                       # Auth helpers (session, tokens)
│   ├── analytics.ts                  # Analytics helper (Segment wrapper)
│   ├── utils.ts                      # General utilities
│   └── constants.ts                  # App constants
│
├── middleware.ts                      # Auth + RBAC middleware
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 3. Shared UI Package (`packages/ui/`)

```
packages/ui/
├── src/
│   ├── components/
│   │   ├── primitives/               # shadcn/ui base components
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── card.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── accordion.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── tooltip.tsx
│   │   │   ├── checkbox.tsx
│   │   │   ├── radio-group.tsx
│   │   │   ├── slider.tsx
│   │   │   ├── progress.tsx
│   │   │   ├── skeleton.tsx
│   │   │   └── separator.tsx
│   │   │
│   │   ├── composed/                 # Higher-level shared components
│   │   │   ├── buy-box.tsx           # Channel-neutral Buy Box
│   │   │   ├── buy-box-channel.tsx   # Single channel row in Buy Box
│   │   │   ├── dealer-card.tsx       # Dealer summary card (locator results)
│   │   │   ├── dealer-badge.tsx      # Tier/badge display
│   │   │   ├── product-card.tsx      # Product summary card
│   │   │   ├── product-image.tsx     # Optimized product image
│   │   │   ├── rating-stars.tsx      # Star rating display
│   │   │   ├── tier-badge.tsx        # Dealer tier badge
│   │   │   ├── capture-form.tsx      # Progressive profiling capture form
│   │   │   ├── consent-checkbox.tsx  # Marketing consent with privacy link
│   │   │   ├── map-view.tsx          # Map wrapper (Google Maps/Mapbox)
│   │   │   ├── search-input.tsx      # Search with autocomplete
│   │   │   ├── data-table.tsx        # Sortable/filterable table
│   │   │   ├── stat-card.tsx         # Analytics stat card
│   │   │   └── empty-state.tsx       # Empty state placeholder
│   │   │
│   │   └── icons/                    # Custom icon components
│   │       ├── channel-logos.tsx      # Amazon, Walmart, CW logos
│   │       ├── category-icons.tsx    # Category-specific icons
│   │       └── badge-icons.tsx       # Dealer badge icons
│   │
│   ├── styles/
│   │   └── globals.css               # Shared global styles
│   │
│   └── index.ts                      # Barrel exports
│
├── tailwind.config.ts                # Shared Tailwind config
├── tsconfig.json
└── package.json
```

---

## 4. Shared Packages

### `packages/database/`

```
packages/database/
├── prisma/
│   ├── schema.prisma                 # Full database schema
│   └── migrations/                   # Migration history
├── src/
│   ├── client.ts                     # Prisma client singleton
│   ├── seed.ts                       # Seed data script
│   └── index.ts                      # Barrel exports
├── tsconfig.json
└── package.json
```

### `packages/auth/`

```
packages/auth/
├── src/
│   ├── providers/
│   │   ├── magic-link.ts             # Email magic link provider
│   │   ├── phone-magic.ts            # Phone/SMS magic link provider
│   │   ├── password.ts               # Password-based auth
│   │   └── sso.ts                    # SSO (SAML/OIDC) provider
│   ├── session.ts                    # Session management
│   ├── rbac.ts                       # Role-based access control
│   ├── middleware.ts                 # Auth middleware factory
│   └── index.ts
├── tsconfig.json
└── package.json
```

### `packages/analytics/`

```
packages/analytics/
├── src/
│   ├── client.ts                     # Browser analytics client
│   ├── server.ts                     # Server-side analytics
│   ├── events.ts                     # Event type definitions
│   ├── taxonomy.ts                   # Full event taxonomy with types
│   ├── segment.ts                    # Segment integration
│   └── index.ts
├── tsconfig.json
└── package.json
```

### `packages/buybox/`

```
packages/buybox/
├── src/
│   ├── service.ts                    # Buy Box rendering logic
│   ├── rules.ts                      # Channel eligibility rules engine
│   ├── tracking.ts                   # Buy Box event tracking
│   ├── types.ts                      # Buy Box types
│   └── index.ts
├── tsconfig.json
└── package.json
```

### `packages/locator/`

```
packages/locator/
├── src/
│   ├── service.ts                    # Locator search logic
│   ├── ranking.ts                    # Ranking algorithm
│   ├── sponsored.ts                  # Sponsored placement logic
│   ├── geo.ts                        # Geospatial utilities
│   ├── types.ts                      # Locator types
│   └── index.ts
├── tsconfig.json
└── package.json
```

### `packages/types/`

```
packages/types/
├── src/
│   ├── user.ts                       # User, consent, preferences
│   ├── rig.ts                        # Rig profile
│   ├── product.ts                    # Product, SKU
│   ├── dealer.ts                     # Dealer, location, badge
│   ├── event.ts                      # Physical event
│   ├── buybox.ts                     # Buy Box types
│   ├── locator.ts                    # Locator types
│   ├── analytics.ts                  # Analytics event types
│   ├── admin.ts                      # Admin types
│   └── index.ts
├── tsconfig.json
└── package.json
```

---

## 5. Admin App (`apps/admin/`)

```
apps/admin/
├── app/
│   ├── layout.tsx                    # Admin layout: sidebar nav + header
│   ├── page.tsx                      # Executive dashboard
│   │
│   ├── locator/
│   │   ├── page.tsx                  # Locator admin overview
│   │   ├── dealers/
│   │   │   ├── page.tsx              # Dealer list
│   │   │   └── [id]/
│   │   │       └── page.tsx          # Dealer detail/edit
│   │   ├── tiers/
│   │   │   └── page.tsx              # Tier management
│   │   ├── badges/
│   │   │   └── page.tsx              # Badge management
│   │   ├── ranking/
│   │   │   └── page.tsx              # Ranking weight config
│   │   ├── sponsored/
│   │   │   └── page.tsx              # Sponsored placement management
│   │   └── analytics/
│   │       └── page.tsx              # Locator analytics
│   │
│   ├── buybox/
│   │   ├── page.tsx                  # Buy Box admin overview
│   │   ├── channels/
│   │   │   └── page.tsx              # Channel configuration
│   │   ├── dtc-eligibility/
│   │   │   └── page.tsx              # DTC SKU management
│   │   ├── campaigns/
│   │   │   └── page.tsx              # Exclusive campaigns
│   │   └── analytics/
│   │       └── page.tsx              # Buy Box analytics
│   │
│   ├── content/
│   │   ├── page.tsx                  # Content library
│   │   ├── [id]/
│   │   │   └── page.tsx              # Content editor
│   │   └── taxonomy/
│   │       └── page.tsx              # Taxonomy management
│   │
│   ├── events/
│   │   ├── page.tsx                  # Event list
│   │   ├── [id]/
│   │   │   └── page.tsx              # Event detail/config
│   │   └── analytics/
│   │       └── page.tsx              # Event analytics
│   │
│   ├── dealers/
│   │   ├── page.tsx                  # Dealer account management
│   │   ├── training/
│   │   │   └── page.tsx              # Training admin
│   │   └── programs/
│   │       └── page.tsx              # Programs/campaigns admin
│   │
│   ├── governance/
│   │   ├── page.tsx                  # SKU governance overview
│   │   ├── eligibility/
│   │   │   └── page.tsx              # Store eligibility rules
│   │   └── umap/
│   │       └── page.tsx              # UMAP management (hidden in MVP)
│   │
│   ├── analytics/
│   │   └── page.tsx                  # Cross-platform analytics
│   │
│   └── api/                          # Admin-specific API routes
│       ├── dealers/
│       ├── ranking/
│       ├── sponsored/
│       ├── buybox/
│       ├── events/
│       ├── governance/
│       └── analytics/
│
├── components/                       # Admin-specific components
│   ├── layout/
│   │   ├── admin-sidebar.tsx
│   │   ├── admin-header.tsx
│   │   └── admin-breadcrumbs.tsx
│   ├── charts/
│   │   ├── time-series-chart.tsx
│   │   ├── pie-chart.tsx
│   │   ├── bar-chart.tsx
│   │   └── heat-map.tsx
│   ├── forms/
│   │   ├── dealer-form.tsx
│   │   ├── badge-form.tsx
│   │   ├── ranking-sliders.tsx
│   │   ├── sponsored-form.tsx
│   │   ├── event-form.tsx
│   │   └── rule-builder.tsx
│   └── tables/
│       ├── dealer-table.tsx
│       ├── sku-table.tsx
│       ├── event-table.tsx
│       └── audit-log-table.tsx
│
├── middleware.ts                      # Admin auth (internal_admin role only)
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

---

## 6. Service Modules (`services/`)

```
services/
├── identity/
│   ├── resolve.ts                    # anonymous → authenticated merge
│   ├── profile-level.ts             # Compute progressive profiling level
│   └── index.ts
│
├── ranking/
│   ├── engine.ts                     # Dealer ranking computation
│   ├── factors.ts                    # Individual ranking factor calculators
│   ├── sponsored.ts                  # Sponsored injection with guardrails
│   └── index.ts
│
├── eligibility/
│   ├── engine.ts                     # SKU → store eligibility evaluation
│   ├── rules.ts                      # Rule definitions and evaluation
│   └── index.ts
│
└── profiling/
    ├── engine.ts                     # Progressive profiling state machine
    ├── triggers.ts                   # What triggers level advancement
    └── index.ts
```

---

## 7. Key Component Specifications

### Buy Box Component (`packages/ui/src/components/composed/buy-box.tsx`)

```typescript
interface BuyBoxProps {
  sku: string;
  productId: string;
  pageSource: string;
  className?: string;
  showInstallOption?: boolean;
  campaignId?: string;
  eventId?: string;
}

// Fetches available channels from Buy Box API
// Renders channel list with logos and CTAs
// Tracks impressions on mount, clicks on selection
// Shows DTC option only when SKU is DTC-approved
// Shows "Install it for me" when showInstallOption is true
```

### Dealer Card Component (`packages/ui/src/components/composed/dealer-card.tsx`)

```typescript
interface DealerCardProps {
  dealer: DealerSearchResult;
  position: number;
  isSponsored: boolean;
  onAction: (action: 'profile' | 'directions' | 'call' | 'website') => void;
}

// Displays dealer name, tier badge, distance, badges
// Shows "Sponsored" label when applicable
// Action buttons: Directions, Call, Visit Website
// Tracks impressions and clicks via analytics
```

### Capture Form Component (`packages/ui/src/components/composed/capture-form.tsx`)

```typescript
interface CaptureFormProps {
  eventId?: string;
  journeyType?: string;
  onCapture: (data: CaptureData) => void;
  variant: 'inline' | 'modal' | 'kiosk';
}

// email OR phone required (toggleable)
// Optional: first name, rig type
// Consent checkbox
// Kiosk variant: large touch targets, no keyboard assumed (on-screen keyboard)
// Tracks capture event on submit
```

---

## 8. Technology Choices

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Monorepo | Turborepo + pnpm | Fast builds, shared packages, workspace protocol |
| Framework | Next.js 14+ (App Router) | SSR/SSG, API routes, middleware, RSC |
| Language | TypeScript (strict) | Type safety across the full stack |
| Styling | Tailwind CSS + shadcn/ui | Utility-first, accessible components, customizable |
| Database | PostgreSQL + PostGIS | Relational + geospatial for dealer locator |
| ORM | Prisma or Drizzle | Type-safe queries, migrations |
| Auth | NextAuth.js v5 (Auth.js) | Flexible providers, session management |
| Analytics | Segment + custom events | CDP routing to multiple destinations |
| Maps | Google Maps API or Mapbox GL | Interactive maps with clustering |
| Email/SMS | Klaviyo (via Segment) | Marketing automation, post-event flows |
| CMS | Sanity or Contentful | Headless, structured content, API-first |
| Search | Algolia or Meilisearch | Fast full-text search for products + content |
| Image CDN | Cloudinary or Vercel Image | Optimization, responsive images |
| Hosting | Vercel | Next.js optimized, edge functions, preview deployments |
| CI/CD | GitHub Actions | Automated testing, linting, deployment |
| Testing | Vitest + Playwright | Unit + E2E testing |
