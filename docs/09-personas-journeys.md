# Camco Digital Platform — Personas & Journeys

## 1. Consumer Personas

### 1.1 Prospective / New RVer ("The Explorer")

**Profile:** First-time RV buyer or someone considering their first tow setup. Overwhelmed by choices, uncertain about compatibility, looking for confidence.

| Attribute | Details |
|-----------|---------|
| **Goals** | Understand what equipment they need; feel confident in their choices; find a trusted place to buy and get installation help |
| **Top Tasks** | Research towing requirements, use the hitch selection tool, compare products, find a dealer or installer, make first purchase |
| **Pain Points** | Jargon-heavy content, fear of buying wrong parts, unsure about DIY vs professional install |
| **Profile Level** | Starts at L0 (anonymous) → L1 (email capture via tool/checklist) → L2 (rig details via hitch selector) |

**Key Journey: "First Tow Setup"**

| Step | Action | Touchpoint | Data Captured |
|------|--------|-----------|---------------|
| 1 | Searches "what hitch do I need for my truck" | Organic → Home / Category hub | `page.view`, referrer, category interest |
| 2 | Explores Hitches & Towing category hub | Category hub | `page.view`, `content.article_view` |
| 3 | Clicks "Find what fits my rig" | Hitch Selection Tool | `tool.hitch_selector.start` |
| 4 | Enters vehicle + trailer info | Hitch Selection Tool | Vehicle data, trailer data |
| 5 | Gets recommendation | Results page | `tool.hitch_selector.complete`, recommended products |
| 6 | Prompted to "Save my rig" | Save rig modal | Email capture → L1, rig data → L2 |
| 7 | Views recommended product PDP | PDP | `page.view`, product ID |
| 8 | Clicks "Where to Buy" | Buy Box | `buybox.impression`, `buybox.channel_click` |
| 9 | Selects channel (e.g., "Find a dealer") | Dealer Locator | `locator.search`, channel selected |
| 10 | Clicks on dealer for directions | Dealer profile | `locator.dealer_click` (action: directions) |
| 11 | Considers "Install it for me" | Install decision | `buybox.install_intent` |
| 12 | Post-purchase: registers product | Account area | `identity.product_registered` |

---

### 1.2 Active Owner — DIY ("The Self-Reliant")

**Profile:** Experienced RV owner who does their own maintenance and upgrades. Knows what they need, wants quick answers and easy purchasing.

| Attribute | Details |
|-----------|---------|
| **Goals** | Find correct replacement parts quickly, troubleshoot issues, maintain their rig, discover upgrades |
| **Top Tasks** | Search for specific SKU or part, watch install videos, order consumables/parts, check warranty, follow maintenance schedule |
| **Pain Points** | Hard to find exact part numbers, compatibility uncertainty, reordering consumables is tedious |
| **Profile Level** | Typically L3 (full account with rig profile + registered products) |

**Key Journey: "Replace a Water Heater Anode Rod"**

| Step | Action | Touchpoint | Data Captured |
|------|--------|-----------|---------------|
| 1 | Receives maintenance reminder email | Email (Klaviyo) | `email.open`, `email.click` |
| 2 | Clicks through to account | Account area | `page.view`, user_id |
| 3 | Views maintenance checklist | Checklists | `app.checklist_started` |
| 4 | Clicks "Order replacement anode rod" | Recommended products | Product context, rig association |
| 5 | Sees Buy Box (DTC-approved consumable) | Buy Box | `buybox.impression` with DTC option shown |
| 6 | Buys direct (consumable subscription) | Consumables Store | `buybox.channel_click` (channel: dtc) |
| 7 | Watches install video | Video library | `content.video_play`, `content.video_complete` |
| 8 | Marks checklist item complete | Checklists | `app.checklist_completed` |

---

### 1.3 Active Owner — "Install It For Me" ("The Delegator")

**Profile:** RV owner who values convenience. Willing to pay for professional installation. Needs to find capable service providers.

| Attribute | Details |
|-----------|---------|
| **Goals** | Find someone to install/service their equipment, verify installer qualifications, get things done without DIY |
| **Top Tasks** | Find install-capable dealer, research products (but not install details), schedule service, track warranty |
| **Pain Points** | Hard to find qualified installers near them, uncertain about dealer capabilities |
| **Profile Level** | L2–L3 |

**Key Journey: "Get a Weight Distribution Hitch Installed"**

| Step | Action | Touchpoint | Data Captured |
|------|--------|-----------|---------------|
| 1 | Browses hitch products after research | PDP | `page.view` |
| 2 | Clicks "Install it for me" in Buy Box | Buy Box | `buybox.install_intent` (install_for_me) |
| 3 | Redirected to Dealer Locator with install filter | Locator | `locator.search` (filter: install_capable) |
| 4 | Reviews dealer with "Install-capable" badge | Locator results | `locator.result_view` |
| 5 | Views dealer profile, checks certifications | Dealer profile | `locator.dealer_profile_view` |
| 6 | Calls dealer to schedule install | Dealer profile | `locator.dealer_click` (action: call) |

---

## 2. Dealer Personas

### 2.1 Dealer Owner / GM

| Attribute | Details |
|-----------|---------|
| **Goals** | Grow business, achieve higher dealer tier, understand program benefits, manage team access |
| **Top Tasks** | Review tier status and progress, access campaigns, manage team users, view business analytics |
| **Key Journeys** | Portal login → Dashboard → Tier progress → Campaign eligibility → Asset download |
| **Touchpoints** | Dealer Portal (dashboard, programs, account), Email (tier notifications, campaign launches) |
| **Data Captured** | Portal logins, dashboard views, campaign engagement, tier progression milestones |

### 2.2 Parts Counter / Inside Sales

| Attribute | Details |
|-----------|---------|
| **Goals** | Find the right product fast, place orders efficiently, check inventory and ETAs, serve customers quickly |
| **Top Tasks** | Search catalog by SKU/name/cross-ref, add to cart, check stock, place orders, reorder from history |
| **Key Journeys** | Catalog search → Product detail → Add to cart → Checkout; or Reorder from history |
| **Touchpoints** | Dealer Portal (catalog, orders, inventory), Product content for customer consultation |
| **Data Captured** | Search queries, products viewed, cart actions, orders placed, inventory checks |

**Key Journey: "Customer Needs a Specific Part"**

| Step | Action | Touchpoint | Data Captured |
|------|--------|-----------|---------------|
| 1 | Customer walks in asking for part | (physical) | — |
| 2 | Searches portal by cross-reference code | Catalog search | `portal.catalog_search` (query, cross-ref) |
| 3 | Finds current SKU equivalent | Product detail | `portal.product_view` |
| 4 | Checks inventory / ETA | Inventory display | Inventory check logged |
| 5 | Adds to cart, places order | Cart → Checkout | `portal.cart_add`, `portal.order_placed` |
| 6 | Shows customer install video | Product content | `content.video_play` (portal context) |

### 2.3 Service Tech

| Attribute | Details |
|-----------|---------|
| **Goals** | Access technical documentation, complete training for certifications, troubleshoot products |
| **Top Tasks** | View product specs and install guides, watch training videos, complete certification courses |
| **Key Journeys** | Training library → Course → Quiz → Certification; or Product lookup → Specs → Install guide |
| **Touchpoints** | Dealer Portal (training, catalog read-only) |
| **Data Captured** | Training progress, certifications earned, content engagement |

### 2.4 Dealer Marketing / Admin

| Attribute | Details |
|-----------|---------|
| **Goals** | Execute campaigns effectively, access marketing assets, track dealer performance |
| **Top Tasks** | Download campaign assets, update store layout, access signage packets, view analytics |
| **Key Journeys** | Campaigns → Eligibility → Assets download → Execution; or Assets → Signage → Layout planning |
| **Touchpoints** | Dealer Portal (assets, campaigns, analytics) |
| **Data Captured** | Asset downloads, campaign participation, layout tool usage |

---

## 3. Key Account Personas

### 3.1 Retail Merchant / Buyer (Walmart, Ace)

| Attribute | Details |
|-----------|---------|
| **Goals** | Understand product assortment, get product data for listings, coordinate promotions |
| **Top Tasks** | Review product catalog, request content packs, coordinate exclusive campaigns |
| **Key Journeys** | (Mostly offline / email); Buy Box exclusive campaign setup via internal admin |
| **Touchpoints** | Admin console (internal, managed by Camco KAM), Content syndication packs |
| **Data Captured** | Campaign performance, channel mix data for their channel |

### 3.2 eComm Content / Ops (Amazon, CampingWorld.com)

| Attribute | Details |
|-----------|---------|
| **Goals** | Get rich product content for listings, images, videos, A+ content |
| **Top Tasks** | Download syndication packs, request product assets, coordinate content updates |
| **Touchpoints** | Content syndication system (API or portal access), Admin-managed |
| **Data Captured** | Content requests, syndication delivery, Buy Box performance for their channel |

---

## 4. Internal Personas

### 4.1 Sales Rep / KAM (Key Account Manager)

| Attribute | Details |
|-----------|---------|
| **Goals** | Support dealers, drive program participation, demonstrate platform value to key accounts |
| **Top Tasks** | View dealer tier data, access dealer analytics, order samples, manage dealer relationships |
| **Key Journeys** | Admin dashboard → Dealer detail → Tier/compliance → Action items; or Sales Samples Store → Order |
| **Touchpoints** | Admin console (read-only dealer data), Sales Samples Store, Event tools |
| **Data Captured** | Dealer visits logged, sample orders, dealer engagement metrics viewed |

### 4.2 Trade Marketing / Brand

| Attribute | Details |
|-----------|---------|
| **Goals** | Launch campaigns, manage events, curate content, drive brand consistency |
| **Top Tasks** | Create events, manage QR journeys, curate event store SKUs, publish content, manage campaigns |
| **Key Journeys** | Event admin → Create event → QR codes → Monitor; or Content admin → Create → Tag → Publish |
| **Touchpoints** | Admin console (events, content, campaigns, Buy Box campaigns) |
| **Data Captured** | Events created, campaign launches, content published, event performance |

### 4.3 Customer Support / CX

| Attribute | Details |
|-----------|---------|
| **Goals** | Resolve customer issues quickly, process warranty claims, fulfill replacements |
| **Top Tasks** | Look up customer profile, check warranty status, process claims, create fulfillment orders |
| **Key Journeys** | Customer lookup → Product registration → Warranty check → Claim → Fulfillment order |
| **Touchpoints** | Admin console (customer data), CX Warranty Fulfillment Store, Warranty claims system |
| **Data Captured** | Claims processed, fulfillment orders, resolution times, customer satisfaction |

**Key Journey: "Warranty Claim Resolution"**

| Step | Action | Touchpoint | Data Captured |
|------|--------|-----------|---------------|
| 1 | Customer contacts support (phone/form/chat) | Support channel | Claim initiated |
| 2 | CX agent looks up customer in admin | Admin console | Customer profile, registered products |
| 3 | Verifies warranty is active | Warranty system | Warranty status check |
| 4 | Creates warranty claim | Claims management | Claim created, issue description |
| 5 | Approves claim | Claims management | Claim approved |
| 6 | Creates fulfillment order in CX Store | CX Fulfillment Store | Replacement SKU, shipping details |
| 7 | Updates claim status | Claims management | Claim fulfilled |
| 8 | Customer receives replacement | (physical) | Delivery confirmed |
| 9 | Customer sees updated claim status | Account area | Claim status updated |

---

## 5. Journey Map Summary

### Consumer Journeys by Lifecycle Stage

```
EDUCATION (Prospective)
├── "What do I need?" → Category Hub → Education → Tool → Recommendation
├── "What fits my rig?" → Hitch Selector → Save Rig → Buy Box
└── Event scan → Journey → Capture → Follow-up

PURCHASE (Active Buyer)
├── "Where to buy" → Buy Box → Channel Selection → Purchase
├── "Install it for me" → Buy Box → Dealer Locator → Installer
└── "In stock now" → Buy Box → Dealer Locator (in-stock filter)

OWNERSHIP (Active Owner)
├── Register product → Warranty → Maintenance reminders
├── Troubleshoot → Knowledge base → Guided flow → Parts/Service
├── Reorder consumables → Account → Consumables Store
└── App device control → Maintenance → Checklists

REPEAT (Loyal Owner)
├── Maintenance reminder → Consumable reorder
├── Upgrade path → New category education → Buy Box
└── Event re-engagement → New products → Buy Box
```

### Dealer Journeys by Role

```
OWNER/GM
├── Onboard → Set up users → Review tier → Set goals
├── Monitor tier progress → Complete requirements → Level up
└── Review campaigns → Assign execution → Track results

PARTS COUNTER
├── Customer request → Search → Find → Order → Ship
├── Low stock → Reorder from favorites → Quick checkout
└── Cross-reference lookup → Find equivalent → Sell

SERVICE TECH
├── Diagnosis → Product lookup → Specs → Install guide
├── Training assignment → Course → Quiz → Certification
└── Troubleshoot → Knowledge base → Resolution

MARKETING/ADMIN
├── Campaign launch → Download assets → Execute → Report
├── Store layout → Choose template → Customize → Order signage
└── Content review → Download → Distribute to team
```

---

## 6. Data Capture Summary by Touchpoint

| Touchpoint | Key Data Captured |
|------------|-------------------|
| Confidence Engine | Page views, category interests, content engagement, tool usage, buy box interactions |
| Buy Box | SKU context, channel selected, geo, timestamp, campaign/event attribution |
| Dealer Locator | Search queries, geo, filters, dealer clicks, actions taken |
| Account Area | Profile data, rig details, product registrations, warranty, preferences |
| Event Mode | Event attribution, capture data (email/phone), journey type, consent |
| Dealer Portal | Search behavior, ordering patterns, training progress, asset usage |
| Mobile App | Device pairings, control actions, checklist usage, content views |
| Admin Console | All admin actions via audit log |
