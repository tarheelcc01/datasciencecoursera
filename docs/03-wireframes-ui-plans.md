# Camco Digital Platform — Wireframe-Level UI Plans

## Design System Foundation

**Stack:** Tailwind CSS + shadcn/ui
**Typography:** Inter (headings), system sans-serif (body)
**Colors:**
- Primary: Deep forest green (#1B4332)
- Secondary: Warm amber (#F59E0B)
- Accent: Sky blue (#0EA5E9)
- Neutral: Slate grays
- Success/Warning/Error: Standard semantic colors

**Grid:** 12-column responsive grid
- Mobile: 1 col (< 640px)
- Tablet: 2 col (640–1024px)
- Desktop: 3–4 col (1024px+)
- Max container width: 1280px

---

## Surface A: Confidence Engine

### A1. Home Page

```
┌─────────────────────────────────────────────────────┐
│ [Logo]    Categories  Tools  Support  Dealers  [🔍] │
│                                        [Login]      │
├─────────────────────────────────────────────────────┤
│                                                     │
│         Outdoor adventure has never been             │
│                   [ EASIER ]                        │
│                                                     │
│         [Explore by category]  [Find a dealer]      │
│                                                     │
├─────────────────────────────────────────────────────┤
│  What are you trying to do?                         │
│                                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐│
│  │ 🔧 Get   │ │ 🏕 Set up│ │ ⚠ Fix    │ │ ⬆ Up-  ││
│  │ ready    │ │ my camp- │ │ something│ │ grade  ││
│  │ to tow   │ │ site     │ │ broken   │ │ my rig ││
│  └──────────┘ └──────────┘ └──────────┘ └────────┘│
│                                                     │
├─────────────────────────────────────────────────────┤
│  Popular Categories                                  │
│                                                     │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │ [image] │ │ [image] │ │ [image] │ │ [image] │  │
│  │ Hitches │ │Sanitation│ │  Water  │ │  Power  │  │
│  │& Towing │ │         │ │         │ │         │  │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘  │
│                                                     │
├─────────────────────────────────────────────────────┤
│  Featured Content / Seasonal Campaign                │
│  ┌────────────────────────┐ ┌───────────────────┐   │
│  │                        │ │ Winterization      │   │
│  │   [Hero video/image]   │ │ checklist          │   │
│  │                        │ │ [Get started →]    │   │
│  └────────────────────────┘ └───────────────────┘   │
│                                                     │
├─────────────────────────────────────────────────────┤
│  [Logo]  About | Privacy | Terms      [Social icons]│
└─────────────────────────────────────────────────────┘
```

### A2. Category Hub (e.g., Hitches & Towing)

```
┌─────────────────────────────────────────────────────┐
│ [Global Nav]                                         │
├─────────────────────────────────────────────────────┤
│ Breadcrumb: Home > Hitches & Towing                 │
│                                                     │
│ ┌─────────────────────────────────────────────────┐ │
│ │ HITCHES & TOWING                                │ │
│ │ Everything you need to tow with confidence      │ │
│ │                                                 │ │
│ │ [Find what fits my rig]   [Compare products]    │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│ What are you trying to do?                          │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐   │
│ │ First time  │ │ Replace my  │ │ Add anti-   │   │
│ │ towing      │ │ hitch       │ │ sway        │   │
│ └─────────────┘ └─────────────┘ └─────────────┘   │
│                                                     │
│ ┌─── Quick Education ──────────────────────────┐   │
│ │ ▶ "Understanding Hitch Classes" (3 min)      │   │
│ │                                               │   │
│ │ Weight Distribution vs Standard Hitches       │   │
│ │ [infographic]                                 │   │
│ │                                               │   │
│ │ FAQ: Most common questions                    │   │
│ │ ▸ What class hitch do I need?                 │   │
│ │ ▸ Do I need weight distribution?              │   │
│ │ ▸ What's the difference between...            │   │
│ └───────────────────────────────────────────────┘   │
│                                                     │
│ Products                                            │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐             │
│ │ [image]  │ │ [image]  │ │ [image]  │             │
│ │ Product A│ │ Product B│ │ Product C│             │
│ │ ★★★★☆   │ │ ★★★★★   │ │ ★★★★☆   │             │
│ │[Where to │ │[Where to │ │[Where to │             │
│ │  Buy]    │ │  Buy]    │ │  Buy]    │             │
│ └──────────┘ └──────────┘ └──────────┘             │
│                                                     │
│ Install Decision                                    │
│ ┌─────────────────┐ ┌─────────────────┐            │
│ │ DIY: I'll do it │ │ Install for me: │            │
│ │ [See guides →]  │ │ [Find installer]│            │
│ └─────────────────┘ └─────────────────┘            │
└─────────────────────────────────────────────────────┘
```

### A3. Product Detail Page (PDP)

```
┌─────────────────────────────────────────────────────┐
│ [Global Nav]                                         │
├─────────────────────────────────────────────────────┤
│ Breadcrumb: Home > Hitches & Towing > [Product]     │
│                                                     │
│ ┌────────────────────┐ ┌──────────────────────────┐│
│ │                    │ │ Product Name              ││
│ │                    │ │ SKU: XXX-XXXX             ││
│ │   [Product Image]  │ │ ★★★★☆ (124 reviews)     ││
│ │                    │ │                           ││
│ │ [thumb] [thumb]    │ │ Key features:             ││
│ │ [thumb] [▶ video]  │ │ • Feature 1              ││
│ │                    │ │ • Feature 2              ││
│ └────────────────────┘ │ • Feature 3              ││
│                        │                           ││
│                        │ ┌───────────────────────┐ ││
│                        │ │   WHERE TO BUY        │ ││
│                        │ │                       │ ││
│                        │ │ [Amazon logo] Buy →   │ ││
│                        │ │ [Walmart logo] Buy →  │ ││
│                        │ │ [CW logo]    Buy →    │ ││
│                        │ │ [📍] Find a dealer    │ ││
│                        │ │                       │ ││
│                        │ └───────────────────────┘ ││
│                        └──────────────────────────┘│
│                                                     │
│ ┌─── Tabs ─────────────────────────────────────┐   │
│ │ [Specs] [Install] [Troubleshoot] [Compatible]│   │
│ ├───────────────────────────────────────────────┤   │
│ │ Specifications                                │   │
│ │ ┌──────────────┬─────────────────────┐       │   │
│ │ │ Weight       │ 15 lbs              │       │   │
│ │ │ Capacity     │ 10,000 lbs          │       │   │
│ │ │ Hitch class  │ IV                  │       │   │
│ │ │ Material     │ Steel, powder-coated│       │   │
│ │ └──────────────┴─────────────────────┘       │   │
│ └───────────────────────────────────────────────┘   │
│                                                     │
│ Good — Better — Best                                │
│ ┌──────────┐ ┌──────────────┐ ┌──────────┐        │
│ │  GOOD    │ │   BETTER     │ │   BEST   │        │
│ │ [image]  │ │  ★[image]★   │ │ [image]  │        │
│ │ Basic    │ │ THIS PRODUCT │ │ Premium  │        │
│ │ $XX      │ │    $XX       │ │ $XX      │        │
│ │[Where to │ │ [Selected]   │ │[Where to │        │
│ │  Buy]    │ │              │ │  Buy]    │        │
│ └──────────┘ └──────────────┘ └──────────┘        │
│                                                     │
│ Compatible Products                                 │
│ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐       │
│ │ Item 1 │ │ Item 2 │ │ Item 3 │ │ Item 4 │       │
│ └────────┘ └────────┘ └────────┘ └────────┘       │
│                                                     │
│ Reviews                                             │
│ ★★★★☆ 4.2 out of 5 (124 reviews)                  │
│ [Review content from syndication partner]           │
└─────────────────────────────────────────────────────┘
```

### A4. Hitch Selection Tool

```
┌─────────────────────────────────────────────────────┐
│ [Global Nav]                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│ ┌─────────────────────────────────────────────────┐ │
│ │         FIND YOUR PERFECT HITCH                 │ │
│ │    Answer a few questions and we'll match you   │ │
│ │            with the right setup                 │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│ Step [1] of 4          ████░░░░░░░░ 25%             │
│                                                     │
│ ┌─────────────────────────────────────────────────┐ │
│ │ What's your tow vehicle?                        │ │
│ │                                                 │ │
│ │ Year:  [2024        ▼]                          │ │
│ │ Make:  [Ford        ▼]                          │ │
│ │ Model: [F-150       ▼]                          │ │
│ │ Trim:  [XLT         ▼]                          │ │
│ │                                                 │ │
│ │                           [Next →]              │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│  ── RESULT SCREEN (after step 4) ──                │
│                                                     │
│ ┌─────────────────────────────────────────────────┐ │
│ │ ✓ We recommend:                                 │ │
│ │                                                 │ │
│ │ ┌─────────────────────────────────────────┐     │ │
│ │ │ [Product Image]                         │     │ │
│ │ │ Camco EAZ-Lift Weight Distribution Hitch│     │ │
│ │ │                                         │     │ │
│ │ │ WHY THIS FITS:                          │     │ │
│ │ │ • Rated for your trailer weight (6,500) │     │ │
│ │ │ • Includes built-in sway control        │     │ │
│ │ │ • Compatible with your F-150 receiver   │     │ │
│ │ │                                         │     │ │
│ │ │ [WHERE TO BUY]  [SAVE MY RIG]          │     │ │
│ │ └─────────────────────────────────────────┘     │ │
│ │                                                 │ │
│ │ Install options:                                │ │
│ │ [DIY: Watch install guide]  [Find an installer] │ │
│ └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

### A5. Account / Ownership Area

```
┌─────────────────────────────────────────────────────┐
│ [Global Nav]                               [Avatar] │
├────────────┬────────────────────────────────────────┤
│ My Account │                                        │
│            │ Welcome back, [Name]                   │
│ ▸ Profile  │                                        │
│ ▸ My Rigs  │ ┌─── My Rigs ────────────────────────┐│
│ ▸ Products │ │                                     ││
│ ▸ Warranty │ │ ┌───────────────┐ ┌──────────────┐  ││
│ ▸ Lists    │ │ │ 🚐 2023 F-150│ │ ➕ Add a rig │  ││
│ ▸ Settings │ │ │ + Jayco Jay  │ │              │  ││
│            │ │ │ Flight 264BH │ │              │  ││
│            │ │ │               │ │              │  ││
│            │ │ │ [View] [Edit] │ │              │  ││
│            │ │ └───────────────┘ └──────────────┘  ││
│            │ └─────────────────────────────────────┘│
│            │                                        │
│            │ ┌─── Registered Products ─────────────┐│
│            │ │ EAZ-Lift WD Hitch  │ Warranty: Active││
│            │ │ Olympian Wave 6    │ Warranty: Active││
│            │ │ [Register another product]           ││
│            │ └─────────────────────────────────────┘│
│            │                                        │
│            │ ┌─── Maintenance Reminders ───────────┐│
│            │ │ ⚠ Anode rod replacement    DUE SOON ││
│            │ │ ✓ Water heater flush       DONE     ││
│            │ │ ○ Hitch inspection         30 days  ││
│            │ └─────────────────────────────────────┘│
│            │                                        │
│            │ ┌─── Recommended For You ─────────────┐│
│            │ │ Based on your rig and products:      ││
│            │ │ ┌────────┐ ┌────────┐ ┌────────┐   ││
│            │ │ │ Item 1 │ │ Item 2 │ │ Item 3 │   ││
│            │ │ │[Buy Box]│ │[Buy Box]│ │[Buy Box]│  ││
│            │ │ └────────┘ └────────┘ └────────┘   ││
│            │ └─────────────────────────────────────┘│
└────────────┴────────────────────────────────────────┘
```

---

## Surface B: Dealer Locator

### B1. Locator Main View

```
┌─────────────────────────────────────────────────────┐
│ [Global Nav]                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│ Find a Camco Dealer                                 │
│                                                     │
│ ┌──────────────────────────────────────┐            │
│ │ 📍 Enter zip code or city   [Search]│            │
│ └──────────────────────────────────────┘            │
│                                                     │
│ Radius: [10mi] [25mi] [•50mi] [100mi]              │
│                                                     │
│ Filters:                                            │
│ [☐ Preferred] [☐ Certified] [☐ Install-capable]    │
│ [☐ Inventory shared] [☐ Service Center]             │
│                                                     │
│ ┌───────────────────────┬───────────────────────┐   │
│ │                       │                       │   │
│ │   Results (12)        │                       │   │
│ │                       │    [MAP VIEW]         │   │
│ │ ┌───────────────────┐ │                       │   │
│ │ │ 1. ABC RV Center  │ │       📍 1           │   │
│ │ │ ⭐ Preferred      │ │           📍 2        │   │
│ │ │ 📍 3.2 miles      │ │     📍 3              │   │
│ │ │ Install-capable   │ │                       │   │
│ │ │ [Directions][Call]│ │         📍 4          │   │
│ │ └───────────────────┘ │                       │   │
│ │                       │              📍 5     │   │
│ │ ┌───────────────────┐ │                       │   │
│ │ │ Sponsored         │ │                       │   │
│ │ │ 2. XYZ Outdoors   │ │                       │   │
│ │ │ ⭐ Certified      │ │                       │   │
│ │ │ 📍 5.1 miles      │ │                       │   │
│ │ │ [Directions][Call]│ │                       │   │
│ │ └───────────────────┘ │                       │   │
│ │                       │                       │   │
│ │ ┌───────────────────┐ │                       │   │
│ │ │ 3. RV Supplies Co │ │                       │   │
│ │ │ 📍 7.8 miles      │ │                       │   │
│ │ │ Service Center    │ │                       │   │
│ │ │ [Directions][Call]│ │                       │   │
│ │ └───────────────────┘ │                       │   │
│ │                       │                       │   │
│ └───────────────────────┴───────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### B2. Dealer Profile Page

```
┌─────────────────────────────────────────────────────┐
│ [Global Nav]                                         │
├─────────────────────────────────────────────────────┤
│ ← Back to results                                   │
│                                                     │
│ ┌─────────────────────────────────────────────────┐ │
│ │ ABC RV Center                                   │ │
│ │ ⭐ Preferred Dealer  |  Install-capable         │ │
│ │ ⭐ Service Center    |  Inventory Shared        │ │
│ │                                                 │ │
│ │ 📍 123 Main St, Springfield, MO 65801          │ │
│ │ 📞 (555) 123-4567                              │ │
│ │ 🕐 Mon-Fri 8am-6pm, Sat 9am-3pm               │ │
│ │                                                 │ │
│ │ [Get Directions]  [Call]  [Visit Website]       │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│ Services                                            │
│ ✓ Hitch installation  ✓ RV service & repair        │
│ ✓ Parts counter       ✓ Sanitation products         │
│                                                     │
│ Brands Carried                                      │
│ [Camco] [EAZ-Lift] [Olympian] [Fasten Master]      │
│                                                     │
│ ┌─── Certifications ──────────────────────────────┐ │
│ │ ✓ Camco Certified Installer (2025)              │ │
│ │ ✓ EAZ-Lift Advanced Training Complete           │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│ ┌─── Featured Products ───────────────────────────┐ │
│ │ (Inventory highlights from shared feed)          │ │
│ │ ┌────────┐ ┌────────┐ ┌────────┐               │ │
│ │ │ In stk │ │ In stk │ │ In stk │               │ │
│ │ │ Item A │ │ Item B │ │ Item C │               │ │
│ │ └────────┘ └────────┘ └────────┘               │ │
│ └─────────────────────────────────────────────────┘ │
│                                                     │
│ [Request a product]  (future: reserve/BOPIS)        │
└─────────────────────────────────────────────────────┘
```

---

## Surface C: Buy Box Component

### C1. Standard Buy Box (embedded on PDP)

```
┌─────────────────────────────────────┐
│ WHERE TO BUY                        │
│                                     │
│ Choose your preferred retailer:     │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ [Amazon logo]    Buy on Amazon →│ │
│ ├─────────────────────────────────┤ │
│ │ [Walmart logo]   Buy at Walmart→│ │
│ ├─────────────────────────────────┤ │
│ │ [CW logo]  Buy at Camping World→│ │
│ ├─────────────────────────────────┤ │
│ │ [📍]       Find a local dealer →│ │
│ └─────────────────────────────────┘ │
│                                     │
│ Need it installed?                  │
│ [Find an installer near you →]      │
└─────────────────────────────────────┘
```

### C2. Buy Box with DTC Option (approved SKU)

```
┌─────────────────────────────────────┐
│ WHERE TO BUY                        │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ [Amazon logo]    Buy on Amazon →│ │
│ ├─────────────────────────────────┤ │
│ │ [Walmart logo]   Buy at Walmart→│ │
│ ├─────────────────────────────────┤ │
│ │ [CW logo]  Buy at Camping World→│ │
│ ├─────────────────────────────────┤ │
│ │ [📍]       Find a local dealer →│ │
│ ├─────────────────────────────────┤ │
│ │ [Camco logo] Buy direct        →│ │
│ │              (Replacement part)  │ │
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

---

## Surface D: Dealer Portal

### D1. Dashboard

```
┌─────────────────────────────────────────────────────┐
│ [Camco Dealer Portal]              [Location ▼] [👤]│
├──────────┬──────────────────────────────────────────┤
│          │                                          │
│ 📊 Dash  │ Welcome, [Dealer Name]                   │
│ 📦 Catalog│                                          │
│ 🛒 Orders│ ┌────────────┐ ┌────────────┐ ┌────────┐│
│ 📄 Docs  │ │ Open Orders│ │ Tier Status│ │ New    ││
│ 📚 Training│ │     3      │ │ PREFERRED │ │Training││
│ 📁 Assets│ │            │ │ 85% → next│ │  2 new ││
│ 🏆 Programs│ └────────────┘ └────────────┘ └────────┘│
│ ⚙ Account│                                          │
│          │ Recent Orders                             │
│          │ ┌─────────────────────────────────────┐  │
│          │ │ #12345 │ Jan 15 │ Shipped │ $1,234  │  │
│          │ │ #12344 │ Jan 12 │ Delivered│ $567   │  │
│          │ │ #12343 │ Jan 10 │ Backorder│ $890   │  │
│          │ └─────────────────────────────────────┘  │
│          │                                          │
│          │ Active Campaigns                         │
│          │ ┌─────────────────────────────────────┐  │
│          │ │ Spring Towing Promo │ Eligible ✓    │  │
│          │ │ [View details]      │ [Get assets]  │  │
│          │ └─────────────────────────────────────┘  │
└──────────┴──────────────────────────────────────────┘
```

### D2. Catalog Search

```
┌─────────────────────────────────────────────────────┐
│ [Dealer Portal Nav]                                  │
├──────────┬──────────────────────────────────────────┤
│ Sidebar  │                                          │
│          │ ┌──────────────────────────────────────┐ │
│          │ │ 🔍 Search SKU, name, or cross-ref... │ │
│          │ └──────────────────────────────────────┘ │
│          │                                          │
│          │ Filters: [Category ▼][Brand ▼][In stock]│
│          │                                          │
│          │ ┌──────────────────────────────────────┐ │
│          │ │ [img]  SKU: 48-1234                  │ │
│          │ │        EAZ-Lift WD Hitch 1000lb      │ │
│          │ │        Dealer: $XXX.XX   ● In Stock  │ │
│          │ │        Qty: [1] [Add to Cart]         │ │
│          │ │        [♡ Favorite] [+ List]          │ │
│          │ ├──────────────────────────────────────┤ │
│          │ │ [img]  SKU: 48-5678                  │ │
│          │ │        EAZ-Lift WD Hitch 1200lb      │ │
│          │ │        Dealer: $XXX.XX   ○ ETA: 2/28 │ │
│          │ │        Qty: [1] [Add to Cart]         │ │
│          │ │        [♡ Favorite] [+ List]          │ │
│          │ └──────────────────────────────────────┘ │
└──────────┴──────────────────────────────────────────┘
```

### D3. Cart & Ordering

```
┌─────────────────────────────────────────────────────┐
│ [Dealer Portal Nav]                                  │
├──────────┬──────────────────────────────────────────┤
│ Sidebar  │                                          │
│          │ Shopping Cart: [My Spring Order ▼]       │
│          │ [New Cart] [Duplicate] [Clear Cart]       │
│          │                                          │
│          │ ┌──────────────────────────────────────┐ │
│          │ │ Item          │ Qty │ Price  │ Total │ │
│          │ ├───────────────┼─────┼────────┼───────┤ │
│          │ │ EAZ-Lift 1000 │ 5   │ $XX.XX │$XX.XX│ │
│          │ │ [Remove] [Edit qty]               [↕]│ │
│          │ ├───────────────┼─────┼────────┼───────┤ │
│          │ │ Camco Filter  │ 24  │ $X.XX  │$XX.XX│ │
│          │ │ [Remove] [Edit qty]               [↕]│ │
│          │ ├───────────────┴─────┴────────┼───────┤ │
│          │ │                     Subtotal  │$XXX.XX│ │
│          │ │              Est. Freight     │$XX.XX │ │
│          │ │              Dealer Discount  │-$X.XX │ │
│          │ │              ─────────────────┼───────┤ │
│          │ │              TOTAL            │$XXX.XX│ │
│          │ └──────────────────────────────────────┘ │
│          │                                          │
│          │ ⚠ 1 item backordered (ETA: Mar 15)      │
│          │ [☐] I acknowledge backordered items      │
│          │                                          │
│          │ [Save Cart] [Request Quote] [Place Order] │
└──────────┴──────────────────────────────────────────┘
```

---

## Surface E: Event Mode

### E1. QR Landing (Kiosk/Tablet)

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│                    [Camco Logo]                      │
│                                                     │
│          Welcome to the Camco Experience!           │
│                                                     │
│          What brings you here today?                │
│                                                     │
│  ┌─────────────────┐  ┌─────────────────┐          │
│  │                  │  │                  │          │
│  │  🔧 TOWING &    │  │  🚿 SANITATION  │          │
│  │    HITCHES       │  │    & WATER      │          │
│  │                  │  │                  │          │
│  │  [Get started]   │  │  [Get started]  │          │
│  └─────────────────┘  └─────────────────┘          │
│                                                     │
│  ┌─────────────────┐  ┌─────────────────┐          │
│  │                  │  │                  │          │
│  │  ⚡ POWER &     │  │  📐 LEVELING &  │          │
│  │    ELECTRICAL    │  │   STABILIZATION │          │
│  │                  │  │                  │          │
│  │  [Get started]   │  │  [Get started]  │          │
│  └─────────────────┘  └─────────────────┘          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### E2. Event Capture Form (15–20 seconds)

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│          Get your personalized recommendations      │
│          and a free RV checklist!                   │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │                                             │   │
│  │  Email or phone number *                    │   │
│  │  ┌───────────────────────────────────────┐  │   │
│  │  │ you@email.com                         │  │   │
│  │  └───────────────────────────────────────┘  │   │
│  │                                             │   │
│  │  First name (optional)                      │   │
│  │  ┌───────────────────────────────────────┐  │   │
│  │  │                                       │  │   │
│  │  └───────────────────────────────────────┘  │   │
│  │                                             │   │
│  │  What do you RV in? (optional)              │   │
│  │  [Travel trailer] [Fifth wheel]             │   │
│  │  [Motorhome]      [Pop-up/other]            │   │
│  │                                             │   │
│  │  ☑ Send me tips, deals & RV guides          │   │
│  │                                             │   │
│  │  ┌───────────────────────────────────────┐  │   │
│  │  │          GET MY CHECKLIST →           │  │   │
│  │  └───────────────────────────────────────┘  │   │
│  │                                             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## Responsive Behavior

| Breakpoint | Layout Changes |
|------------|---------------|
| < 640px (mobile) | Single column. Nav collapses to hamburger. Buy Box stacks vertically. Locator: list view primary, map on toggle. |
| 640–1024px (tablet) | 2-column grid. Locator: side-by-side list + map. Portal sidebar collapses to top nav. |
| 1024px+ (desktop) | Full layout as wireframed. Portal sidebar always visible. |
| Kiosk/Event mode | Forces large touch targets (min 48px), hides nav, fullscreen journey. |
