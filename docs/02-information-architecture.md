# Camco Digital Platform — Information Architecture

## 1. Platform Surface Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CAMCO DIGITAL PLATFORM                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              CONSUMER SURFACES                               │   │
│  │                                                              │   │
│  │  ┌──────────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ Confidence Engine │  │ Mobile Apps  │  │  Event Mode  │  │   │
│  │  │   (Next.js)      │  │  (Native)    │  │  (Next.js)   │  │   │
│  │  └────────┬─────────┘  └──────┬───────┘  └──────┬───────┘  │   │
│  │           │                    │                  │          │   │
│  │  ┌────────┴────────────────────┴──────────────────┴───────┐ │   │
│  │  │              SHARED SERVICES LAYER                      │ │   │
│  │  │  ┌──────────┐ ┌──────────────┐ ┌────────────────────┐ │ │   │
│  │  │  │ Buy Box  │ │Dealer Locator│ │ Identity/Profile   │ │ │   │
│  │  │  │ Service  │ │   Service    │ │    Service         │ │ │   │
│  │  │  └──────────┘ └──────────────┘ └────────────────────┘ │ │   │
│  │  │  ┌──────────┐ ┌──────────────┐ ┌────────────────────┐ │ │   │
│  │  │  │Analytics │ │   Content    │ │  Progressive       │ │ │   │
│  │  │  │ Service  │ │   Service    │ │  Profiling Engine  │ │ │   │
│  │  │  └──────────┘ └──────────────┘ └────────────────────┘ │ │   │
│  │  └────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              B2B SURFACES                                    │   │
│  │                                                              │   │
│  │  ┌──────────────────────────────────────────────────────┐   │   │
│  │  │          Dealer Portal (Shopify Plus B2B)             │   │   │
│  │  │  Catalog │ Ordering │ Training │ Assets │ Programs   │   │   │
│  │  └──────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              DTC SHOPIFY STORES                              │   │
│  │                                                              │   │
│  │  ┌────────┐┌───────────┐┌─────────┐┌───────┐┌───────────┐  │   │
│  │  │ Parts  ││Consumables││Warranty/ ││Pop-up/││ Internal  │  │   │
│  │  │ Store  ││Subscription││Protection││Event ││ Stores x3 │  │   │
│  │  └────────┘└───────────┘└─────────┘└───────┘└───────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              ADMIN / INTERNAL                                │   │
│  │                                                              │   │
│  │  ┌──────────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ Locator Admin    │  │  Buy Box     │  │  Content     │  │   │
│  │  │ Console          │  │  Admin       │  │  Manager     │  │   │
│  │  └──────────────────┘  └──────────────┘  └──────────────┘  │   │
│  │  ┌──────────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ Dealer Tier      │  │  Event       │  │  Analytics   │  │   │
│  │  │ Manager          │  │  Manager     │  │  Dashboard   │  │   │
│  │  └──────────────────┘  └──────────────┘  └──────────────┘  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              INTEGRATION LAYER                               │   │
│  │                                                              │   │
│  │  ERP (SAP/Oracle) │ WMS │ CDP (Segment) │ Klaviyo │ CMS    │   │
│  │  Shopify APIs │ Maps API │ Vehicle DB │ Inventory Feeds     │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Confidence Engine — Site Map

```
camco.com/
├── / (Home)
│   ├── Hero + rotating word
│   ├── Job-to-be-done pathways
│   ├── Featured content / campaigns
│   └── Dealer Locator CTA
│
├── /categories/
│   ├── /hitches-towing/
│   │   ├── Problem entry ("What are you trying to do?")
│   │   ├── Education blocks
│   │   ├── Compare tool
│   │   ├── Fitment tool
│   │   └── Products grid → PDPs
│   ├── /sanitation/
│   ├── /water/
│   ├── /power-electrical/
│   ├── /leveling-stabilization/
│   ├── /kitchen-cooking/
│   ├── /climate-comfort/
│   └── /covers-protection/
│
├── /products/
│   └── /[slug]/ (PDP)
│       ├── Media gallery
│       ├── Specs + docs
│       ├── Install steps
│       ├── Good-Better-Best
│       ├── Compatible items
│       ├── Buy Box
│       └── Reviews
│
├── /tools/
│   ├── /hitch-selector/ (MVP)
│   ├── /what-fits-my-rig/ (future)
│   └── /compare/ (comparison tool)
│
├── /support/
│   ├── /knowledge-base/
│   │   └── /[article-slug]/
│   ├── /troubleshooting/
│   │   └── /[flow-slug]/
│   ├── /videos/
│   │   └── /[video-slug]/
│   ├── /warranty/
│   │   ├── /register/
│   │   └── /claim/
│   └── /contact/
│
├── /dealers/ (Dealer Locator)
│   ├── / (map + search)
│   └── /[dealer-slug]/ (dealer profile)
│
├── /account/ (authenticated)
│   ├── /profile/
│   ├── /rigs/
│   │   └── /[rig-id]/
│   ├── /products/ (registered)
│   ├── /warranty/
│   ├── /checklists/
│   └── /settings/
│
├── /events/
│   ├── /[event-slug]/ (event landing)
│   └── /[event-slug]/[journey-slug]/ (QR journey)
│
├── /auth/
│   ├── /login/
│   ├── /register/
│   └── /verify/
│
└── /api/
    ├── /buybox/
    │   ├── render
    │   └── track
    ├── /locator/
    │   ├── search
    │   └── dealer/[id]
    ├── /identity/
    │   ├── auth
    │   ├── profile
    │   └── progressive-capture
    ├── /tools/
    │   └── hitch-selector
    ├── /content/
    │   ├── categories
    │   ├── products
    │   └── articles
    └── /analytics/
        └── track
```

---

## 3. Dealer Portal — Site Map

```
dealers.camco.com/
├── / (Dashboard)
│   ├── Order summary
│   ├── Tier status + progress
│   ├── Active campaigns
│   └── New training available
│
├── /catalog/
│   ├── / (search + browse)
│   ├── /[product-slug]/
│   └── /cross-reference/
│
├── /orders/
│   ├── /cart/
│   ├── /history/
│   │   └── /[order-id]/
│   ├── /quotes/
│   ├── /favorites/
│   └── /shopping-lists/
│
├── /documents/
│   ├── /invoices/
│   ├── /packing-slips/
│   └── /tracking/
│
├── /training/
│   ├── / (library)
│   ├── /[course-slug]/
│   ├── /events/ (live Teams sessions)
│   └── /certifications/
│
├── /assets/
│   ├── /signage/
│   ├── /promo-sheets/
│   ├── /images-videos/
│   └── /layouts/ (stock layouts)
│
├── /programs/
│   ├── /campaigns/
│   │   └── /[campaign-id]/
│   ├── /tier-dashboard/
│   └── /compliance/
│
├── /account/
│   ├── /users/ (manage team)
│   ├── /locations/
│   ├── /billing/
│   └── /settings/
│
└── /api/
    ├── /catalog/
    ├── /orders/
    ├── /inventory/
    ├── /training/
    └── /programs/
```

---

## 4. Event Mode — Flow Map

```
                    ┌──────────────┐
                    │   QR Scan    │
                    │  (physical)  │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │ Event Landing │
                    │  + Journey   │
                    │  Selection   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
      ┌───────▼──┐  ┌─────▼────┐  ┌───▼────────┐
      │ Towing   │  │Sanitation│  │  Power /   │
      │ Journey  │  │ Journey  │  │  Leveling  │
      └───────┬──┘  └─────┬────┘  └───┬────────┘
              │            │            │
              └────────────┼────────────┘
                           │
                    ┌──────▼───────┐
                    │  Quick Reco  │
                    │  + Education │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  CAPTURE     │
                    │  Email/Phone │
                    │  (15-20 sec) │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
      ┌───────▼──┐  ┌─────▼────┐  ┌───▼────────┐
      │ Save     │  │ Buy Box  │  │  Find a    │
      │ Checklist│  │ (choose  │  │  Dealer    │
      │          │  │ channel) │  │            │
      └──────────┘  └──────────┘  └────────────┘
                           │
                    ┌──────▼───────┐
                    │  Post-Event  │
                    │  Automation  │
                    │  (Klaviyo)   │
                    └──────────────┘
```

---

## 5. Mobile App — Screen Map

```
Camco App
├── Splash / Login
│   ├── Email magic link
│   ├── Phone magic link
│   └── Social login
│
├── Home (dashboard)
│   ├── Paired devices
│   ├── Maintenance reminders
│   └── Quick actions
│
├── Devices
│   ├── Pair new device
│   ├── [Device] control panel
│   │   ├── Bluetooth/Wi-Fi controls
│   │   ├── Settings
│   │   └── Status / telemetry
│   └── Device history
│
├── My Rigs
│   ├── Rig list
│   ├── Rig detail
│   │   ├── Vehicle info
│   │   ├── Trailer info
│   │   ├── Registered products
│   │   └── Recommended products
│   └── Add/edit rig
│
├── Support
│   ├── How-to (webview)
│   ├── Troubleshooting (webview)
│   ├── Warranty status
│   └── Contact
│
├── Checklists
│   ├── Pre-trip
│   ├── Setup
│   ├── Winterization
│   └── Custom
│
├── Shop (DTC approved only)
│   └── Buy Box (webview)
│
└── Settings
    ├── Profile
    ├── Notifications
    └── Privacy / consent
```

---

## 6. Data Flow Diagram

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Consumer  │     │  Dealer  │     │ Internal │
│ Surfaces  │     │  Portal  │     │  Admin   │
└─────┬────┘     └─────┬────┘     └─────┬────┘
      │                │                │
      └────────┬───────┴────────┬───────┘
               │                │
        ┌──────▼──────┐  ┌─────▼──────┐
        │   Next.js   │  │  Shopify   │
        │   API Layer │  │  B2B APIs  │
        └──────┬──────┘  └─────┬──────┘
               │                │
        ┌──────▼────────────────▼──────┐
        │       SERVICE LAYER          │
        │                              │
        │  Identity │ Buy Box │ Locator│
        │  Profile  │ Content │ Analytics
        └──────┬────────┬─────────┬────┘
               │        │         │
      ┌────────▼──┐ ┌───▼────┐ ┌─▼────────┐
      │ PostgreSQL│ │  CDP   │ │  ERP     │
      │ (primary) │ │(Segment│ │(SAP/     │
      │           │ │/mPart.)│ │ Oracle)  │
      └───────────┘ └────────┘ └──────────┘
                        │
                   ┌────▼─────┐
                   │ Klaviyo  │
                   │ (email/  │
                   │  SMS)    │
                   └──────────┘
```
