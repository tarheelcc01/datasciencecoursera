# Camco Digital Platform — Data Model + Event Taxonomy

## 1. Core Data Model

### 1.1 Entity Relationship Overview

```
┌──────────┐     ┌──────────┐     ┌──────────────┐
│   User   │────<│  RigProfile│────<│RegisteredProduct│
└──────────┘     └──────────┘     └──────────────┘
     │                                    │
     │           ┌──────────┐             │
     ├──────────<│  Consent  │             │
     │           └──────────┘             │
     │                                    │
     │           ┌──────────┐      ┌──────▼──────┐
     ├──────────<│DevicePair │      │   Product   │
     │           └──────────┘      └─────────────┘
     │                                    │
     │           ┌──────────┐      ┌──────▼──────┐
     ├──────────<│BuyBoxEvent│      │     SKU     │
     │           └──────────┘      └─────────────┘
     │                                    │
     │           ┌────────────┐    ┌──────▼──────┐
     ├──────────<│LocatorEvent│    │StoreEligibility│
     │           └────────────┘    └─────────────┘
     │
     │           ┌──────────┐
     └──────────<│EventCapture│
                 └──────────┘


┌──────────┐     ┌──────────┐     ┌──────────────┐
│  Dealer  │────<│DealerLoc  │────<│DealerBadge   │
└──────────┘     └──────────┘     └──────────────┘
     │                │
     │                │           ┌──────────────┐
     │                ├──────────<│DealerInventory│
     │                │           └──────────────┘
     │                │
     │           ┌────▼─────┐     ┌──────────────┐
     ├──────────<│DealerUser │    │SponsoredPlace │
     │           └──────────┘     └──────────────┘
     │
     │           ┌──────────┐
     └──────────<│TrainingRecord│
                 └──────────┘
```

### 1.2 User (Consumer Identity)

```sql
CREATE TABLE users (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  anonymous_id    TEXT,               -- cookie/device-based ID before login
  email           TEXT UNIQUE,
  phone           TEXT UNIQUE,
  password_hash   TEXT,               -- nullable (magic link users don't need one)
  first_name      TEXT,
  last_name       TEXT,
  avatar_url      TEXT,

  -- Progressive profiling level
  profile_level   SMALLINT DEFAULT 0, -- 0=anon, 1=email/phone, 2=rig details, 3=full account

  -- Auth metadata
  auth_provider   TEXT,               -- 'email_magic', 'phone_magic', 'password', 'google', 'apple'
  email_verified  BOOLEAN DEFAULT FALSE,
  phone_verified  BOOLEAN DEFAULT FALSE,

  -- RBAC
  role            TEXT DEFAULT 'consumer', -- consumer, dealer_owner, dealer_parts, dealer_tech, dealer_marketing, internal_sales, internal_cx, internal_admin

  -- Lifecycle
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW(),
  last_login_at   TIMESTAMPTZ,

  -- Acquisition
  acquisition_source  TEXT,           -- 'organic', 'event', 'campaign', 'dealer_referral'
  acquisition_event_id UUID,          -- FK to events table if acquired at event
  acquisition_campaign TEXT
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_anonymous_id ON users(anonymous_id);
```

### 1.3 Consent & Preferences

```sql
CREATE TABLE user_consents (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),
  consent_type    TEXT NOT NULL,       -- 'email_marketing', 'sms_marketing', 'analytics', 'third_party'
  granted         BOOLEAN NOT NULL,
  granted_at      TIMESTAMPTZ,
  revoked_at      TIMESTAMPTZ,
  source          TEXT,                -- 'event_form', 'account_settings', 'checkout'
  ip_address      INET,
  user_agent      TEXT
);

CREATE TABLE user_preferences (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),
  category_interests TEXT[],           -- ['hitches', 'sanitation', 'power']
  rig_type        TEXT,                -- 'travel_trailer', 'fifth_wheel', 'motorhome', 'popup'
  experience_level TEXT,               -- 'new', 'intermediate', 'experienced'
  diy_preference  TEXT,                -- 'diy', 'install_for_me', 'either'
  communication_frequency TEXT,        -- 'weekly', 'monthly', 'occasional'
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.4 Rig Profile

```sql
CREATE TABLE rig_profiles (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),
  name            TEXT,                -- user-given name, e.g., "Our Weekend Warrior"

  -- Tow Vehicle
  vehicle_year    INT,
  vehicle_make    TEXT,
  vehicle_model   TEXT,
  vehicle_trim    TEXT,
  vehicle_tow_capacity_lbs INT,
  vehicle_receiver_class TEXT,         -- 'I', 'II', 'III', 'IV', 'V'

  -- Trailer / RV
  trailer_type    TEXT,                -- 'travel_trailer', 'fifth_wheel', 'gooseneck', 'popup', 'motorhome_a', 'motorhome_b', 'motorhome_c', 'boat', 'utility'
  trailer_year    INT,
  trailer_make    TEXT,
  trailer_model   TEXT,
  trailer_weight_lbs INT,
  trailer_length_ft NUMERIC(4,1),

  -- Metadata
  is_primary      BOOLEAN DEFAULT FALSE,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_rig_profiles_user ON rig_profiles(user_id);
```

### 1.5 Product & SKU

```sql
CREATE TABLE products (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug            TEXT UNIQUE NOT NULL,
  name            TEXT NOT NULL,
  brand           TEXT,                -- 'Camco', 'EAZ-Lift', 'Olympian', 'Fasten Master'
  category        TEXT NOT NULL,       -- 'hitches_towing', 'sanitation', 'water', 'power', 'leveling', etc.
  subcategory     TEXT,
  description     TEXT,
  short_description TEXT,

  -- Content
  media_urls      JSONB,               -- [{type: 'image', url: '...'}, {type: 'video', url: '...'}]
  specs           JSONB,               -- {weight: '15 lbs', capacity: '10000 lbs', ...}
  manuals         JSONB,               -- [{title: 'Install Guide', url: '...'}, ...]

  -- Classification
  good_better_best TEXT,               -- 'good', 'better', 'best'
  product_family  TEXT,                -- groups related products for GBB comparisons
  compatible_product_ids UUID[],

  -- Fitment
  fitment_data    JSONB,               -- vehicle/trailer compatibility data

  -- Lifecycle
  status          TEXT DEFAULT 'active', -- 'active', 'discontinued', 'coming_soon'
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE skus (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id      UUID REFERENCES products(id),
  sku_code        TEXT UNIQUE NOT NULL,
  upc             TEXT,

  -- Channel eligibility
  dtc_approved    BOOLEAN DEFAULT FALSE,
  dtc_category    TEXT,                -- 'parts', 'consumable', 'warranty', 'event', NULL
  channel_restricted BOOLEAN DEFAULT FALSE, -- TRUE = sold through retail/dealer channels

  -- Store eligibility (computed from rules but cached)
  eligible_stores TEXT[],              -- ['parts_store', 'consumables_store', 'event_store', ...]

  -- Pricing (internal reference; not consumer-facing)
  msrp            NUMERIC(10,2),
  -- UMAP field ready but not enforced in consumer UI
  umap_price      NUMERIC(10,2),
  dealer_cost     NUMERIC(10,2),

  -- Inventory
  is_consumable   BOOLEAN DEFAULT FALSE,
  is_subscription_eligible BOOLEAN DEFAULT FALSE,

  -- Legacy
  legacy_codes    TEXT[],              -- cross-reference codes

  status          TEXT DEFAULT 'active',
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_skus_product ON skus(product_id);
CREATE INDEX idx_skus_code ON skus(sku_code);
CREATE INDEX idx_skus_dtc ON skus(dtc_approved);
```

### 1.6 Product Registration & Warranty

```sql
CREATE TABLE product_registrations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),
  product_id      UUID REFERENCES products(id),
  sku_id          UUID REFERENCES skus(id),
  rig_profile_id  UUID REFERENCES rig_profiles(id),

  serial_number   TEXT,
  purchase_date   DATE,
  purchase_channel TEXT,               -- 'amazon', 'walmart', 'camping_world', 'dealer', 'dtc'
  purchase_dealer_id UUID,             -- FK to dealers if bought at dealer

  registered_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE warranties (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  registration_id UUID REFERENCES product_registrations(id),
  user_id         UUID REFERENCES users(id),

  warranty_type   TEXT,                -- 'standard', 'extended'
  start_date      DATE,
  end_date        DATE,
  status          TEXT DEFAULT 'active', -- 'active', 'expired', 'claimed'

  -- Extended warranty (if purchased)
  plan_sku_id     UUID REFERENCES skus(id),
  plan_purchase_date DATE,

  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE warranty_claims (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  warranty_id     UUID REFERENCES warranties(id),
  user_id         UUID REFERENCES users(id),

  issue_description TEXT,
  status          TEXT DEFAULT 'submitted', -- 'submitted', 'in_review', 'approved', 'fulfilled', 'denied'
  resolution      TEXT,
  fulfillment_order_id TEXT,           -- Shopify order ID if replacement shipped

  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.7 Dealer & Location

```sql
CREATE TABLE dealers (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,
  slug            TEXT UNIQUE NOT NULL,

  -- Tier
  tier            TEXT DEFAULT 'authorized', -- 'authorized', 'certified', 'preferred'
  tier_score      NUMERIC(5,2),        -- computed score for ranking

  -- Parent group (for multi-location dealers)
  parent_dealer_id UUID REFERENCES dealers(id),

  -- Contact
  website_url     TEXT,
  primary_email   TEXT,
  primary_phone   TEXT,

  -- Program
  program_compliance_score NUMERIC(5,2),
  inventory_sharing_active BOOLEAN DEFAULT FALSE,

  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE dealer_locations (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  dealer_id       UUID REFERENCES dealers(id),

  -- Address
  address_line1   TEXT,
  address_line2   TEXT,
  city            TEXT,
  state           TEXT,
  postal_code     TEXT,
  country         TEXT DEFAULT 'US',

  -- Geo
  latitude        NUMERIC(10,7),
  longitude       NUMERIC(10,7),
  geo_point       GEOGRAPHY(POINT, 4326), -- PostGIS for spatial queries

  -- Hours
  hours           JSONB,               -- {mon: {open: '08:00', close: '18:00'}, ...}

  -- Contact (location-specific overrides)
  phone           TEXT,
  email           TEXT,

  is_primary      BOOLEAN DEFAULT FALSE,
  status          TEXT DEFAULT 'active',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_dealer_locations_geo ON dealer_locations USING GIST(geo_point);

CREATE TABLE dealer_badges (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  dealer_id       UUID REFERENCES dealers(id),
  location_id     UUID REFERENCES dealer_locations(id), -- nullable; some badges are dealer-wide

  badge_type      TEXT NOT NULL,       -- 'install_capable', 'inventory_shared', 'event_partner', 'service_center'
  awarded_at      TIMESTAMPTZ DEFAULT NOW(),
  expires_at      TIMESTAMPTZ,
  status          TEXT DEFAULT 'active'
);

CREATE TABLE dealer_inventory (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  dealer_id       UUID REFERENCES dealers(id),
  location_id     UUID REFERENCES dealer_locations(id),
  sku_id          UUID REFERENCES skus(id),

  quantity_on_hand INT,
  last_updated    TIMESTAMPTZ,
  source          TEXT,                -- 'api_feed', 'manual', 'ids_export'

  UNIQUE(location_id, sku_id)
);

CREATE INDEX idx_dealer_inventory_sku ON dealer_inventory(sku_id);
CREATE INDEX idx_dealer_inventory_location ON dealer_inventory(location_id);
```

### 1.8 Dealer Users & RBAC

```sql
CREATE TABLE dealer_users (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),
  dealer_id       UUID REFERENCES dealers(id),

  dealer_role     TEXT NOT NULL,       -- 'owner_gm', 'parts_counter', 'service_tech', 'marketing_admin'
  locations       UUID[],             -- accessible location IDs; NULL = all

  status          TEXT DEFAULT 'active',
  invited_at      TIMESTAMPTZ,
  accepted_at     TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.9 Dealer Training & Certification

```sql
CREATE TABLE training_courses (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title           TEXT NOT NULL,
  slug            TEXT UNIQUE NOT NULL,
  description     TEXT,
  category        TEXT,
  tier_required   TEXT,                -- minimum tier to access; NULL = all tiers
  duration_minutes INT,
  content_type    TEXT,                -- 'tutorial', 'qa_short', 'live_event', 'recording'
  content_url     TEXT,

  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE training_records (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  dealer_user_id  UUID REFERENCES dealer_users(id),
  course_id       UUID REFERENCES training_courses(id),

  started_at      TIMESTAMPTZ,
  completed_at    TIMESTAMPTZ,
  score           NUMERIC(5,2),        -- quiz score if applicable
  certification_awarded BOOLEAN DEFAULT FALSE,

  UNIQUE(dealer_user_id, course_id)
);
```

### 1.10 Sponsored Placements

```sql
CREATE TABLE sponsored_placements (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  dealer_id       UUID REFERENCES dealers(id),
  location_id     UUID REFERENCES dealer_locations(id),

  -- Targeting
  geo_radius_miles INT,
  geo_center_lat  NUMERIC(10,7),
  geo_center_lng  NUMERIC(10,7),

  -- Schedule
  start_date      DATE NOT NULL,
  end_date        DATE NOT NULL,
  budget_cents    INT,
  spent_cents     INT DEFAULT 0,

  -- Guardrails
  max_above_fold_pct NUMERIC(3,1) DEFAULT 15.0,
  can_outrank_instock BOOLEAN DEFAULT FALSE, -- always FALSE per business rules

  status          TEXT DEFAULT 'active',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.11 Events

```sql
CREATE TABLE events (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,
  slug            TEXT UNIQUE NOT NULL,
  event_type      TEXT,                -- 'nascar', 'rv_show', 'campground', 'dealer_event'

  -- Location
  venue_name      TEXT,
  city            TEXT,
  state           TEXT,
  latitude        NUMERIC(10,7),
  longitude       NUMERIC(10,7),

  -- Schedule
  start_date      DATE,
  end_date        DATE,

  -- Campaign
  campaign_id     TEXT,

  -- Config
  active_journeys TEXT[],              -- ['towing', 'sanitation', 'power', 'leveling']
  event_store_enabled BOOLEAN DEFAULT FALSE,
  approved_skus   UUID[],             -- SKUs available in event pop-up store

  status          TEXT DEFAULT 'upcoming', -- 'upcoming', 'active', 'completed'
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE event_qr_codes (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id        UUID REFERENCES events(id),
  journey_type    TEXT NOT NULL,       -- 'towing', 'sanitation', 'power', 'leveling'
  qr_code_url     TEXT NOT NULL,       -- full URL encoded in QR
  short_code      TEXT UNIQUE,         -- short code for manual entry

  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE event_captures (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id        UUID REFERENCES events(id),
  qr_code_id      UUID REFERENCES event_qr_codes(id),
  user_id         UUID REFERENCES users(id), -- linked after identity resolution

  -- Captured data
  email           TEXT,
  phone           TEXT,
  first_name      TEXT,
  rig_type        TEXT,
  primary_interest TEXT,

  -- Consent
  marketing_consent BOOLEAN DEFAULT FALSE,

  -- Attribution
  journey_type    TEXT,
  captured_at     TIMESTAMPTZ DEFAULT NOW(),

  -- Post-event tracking
  follow_up_sent  BOOLEAN DEFAULT FALSE,
  follow_up_opened BOOLEAN DEFAULT FALSE,
  channel_selected TEXT                -- if they later chose a buy box channel
);
```

### 1.12 Device Pairing (Mobile Apps)

```sql
CREATE TABLE device_pairings (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID REFERENCES users(id),

  device_type     TEXT NOT NULL,       -- 'refrigerator', 'heater', 'fan', 'monitor'
  device_model    TEXT,
  device_serial   TEXT,
  firmware_version TEXT,

  -- Connection
  connection_type TEXT,                -- 'bluetooth', 'wifi'
  paired_at       TIMESTAMPTZ DEFAULT NOW(),
  last_connected  TIMESTAMPTZ,

  -- Linked product
  product_id      UUID REFERENCES products(id),
  registration_id UUID REFERENCES product_registrations(id),

  status          TEXT DEFAULT 'paired' -- 'paired', 'unpaired', 'disconnected'
);
```

### 1.13 Store Eligibility Rules

```sql
CREATE TABLE store_eligibility_rules (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  store_code      TEXT NOT NULL,       -- 'parts_store', 'consumables_store', 'warranty_store', 'event_store', 'employee_store', 'cx_fulfillment', 'sales_samples'

  rule_type       TEXT NOT NULL,       -- 'include', 'exclude'
  field           TEXT NOT NULL,       -- 'dtc_approved', 'dtc_category', 'is_consumable', 'channel_restricted', 'sku_code'
  operator        TEXT NOT NULL,       -- 'eq', 'ne', 'in', 'not_in'
  value           JSONB NOT NULL,      -- the comparison value

  priority        INT DEFAULT 0,       -- higher = evaluated first
  active          BOOLEAN DEFAULT TRUE,

  created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Example rules:
-- Parts Store: dtc_approved = true AND dtc_category = 'parts' AND channel_restricted = false
-- Consumables Store: is_consumable = true AND dtc_approved = true
-- Warranty Store: dtc_category = 'warranty'
-- Event Store: sku_code IN (event-specific list from events.approved_skus)
-- Employee Store: (all SKUs, no restrictions)
-- CX Fulfillment: (warranty-eligible replacements)
-- Sales Samples: (sample-eligible SKUs)
```

---

## 2. Event Taxonomy

### 2.1 Event Naming Convention

Format: `{domain}.{object}.{action}`

### 2.2 Page & Navigation Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `page.view` | `page_type`, `page_path`, `category`, `referrer` | Every page load |
| `page.scroll_depth` | `depth_pct` (25, 50, 75, 100) | Scroll milestones |
| `nav.category_click` | `category`, `source_page` | Category nav click |
| `nav.search` | `query`, `results_count`, `source` | Site search |
| `nav.search_result_click` | `query`, `result_position`, `result_type` | Click search result |

### 2.3 Buy Box Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `buybox.impression` | `sku`, `product_id`, `page_source`, `channels_shown[]`, `geo`, `campaign_id` | Buy Box rendered and visible |
| `buybox.channel_click` | `sku`, `channel`, `page_source`, `geo`, `campaign_id`, `position` | User clicks a channel option |
| `buybox.install_intent` | `sku`, `install_type` ('diy' / 'install_for_me'), `page_source` | Install path selected |
| `buybox.instock_intent` | `sku`, `page_source`, `geo` | "In stock now" filter selected |

### 2.4 Dealer Locator Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `locator.search` | `query`, `geo`, `radius`, `filters[]`, `sku_context`, `results_count` | Locator search executed |
| `locator.result_view` | `dealer_id`, `position`, `tier`, `is_sponsored`, `has_inventory` | Dealer appears in results |
| `locator.dealer_click` | `dealer_id`, `action` ('profile' / 'directions' / 'call' / 'website'), `position`, `is_sponsored` | User clicks on dealer |
| `locator.dealer_profile_view` | `dealer_id`, `tier`, `badges[]`, `source` | Dealer profile page viewed |

### 2.5 Tool Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `tool.hitch_selector.start` | `source_page` | User starts hitch selection |
| `tool.hitch_selector.step` | `step_number`, `step_name`, `input_data` | Completes a step |
| `tool.hitch_selector.complete` | `vehicle_data`, `trailer_data`, `recommended_products[]` | Gets recommendations |
| `tool.hitch_selector.save_rig` | `rig_data`, `user_id` | Saves rig from tool |
| `tool.compare.start` | `products[]`, `category` | Opens comparison |
| `tool.fitment.query` | `vehicle`, `category`, `results_count` | Fitment lookup |

### 2.6 Content Engagement Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `content.article_view` | `article_id`, `category`, `content_type`, `source` | Article opened |
| `content.video_play` | `video_id`, `content_type` ('tutorial' / 'qa_short'), `category` | Video starts |
| `content.video_complete` | `video_id`, `watch_pct`, `duration_sec` | Video completes (>90%) |
| `content.faq_expand` | `question_id`, `category` | FAQ expanded |
| `content.download` | `asset_id`, `asset_type`, `category` | PDF/asset downloaded |

### 2.7 Identity & Profile Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `identity.signup` | `method`, `source`, `profile_level` | Account created |
| `identity.login` | `method`, `source` | User logs in |
| `identity.profile_update` | `fields_updated[]`, `profile_level` | Profile data changed |
| `identity.rig_created` | `rig_id`, `vehicle_make`, `trailer_type` | New rig profile |
| `identity.product_registered` | `product_id`, `sku`, `purchase_channel` | Product registered |
| `identity.progressive_capture` | `level_from`, `level_to`, `trigger` | Profile level advances |

### 2.8 Event (Physical Event) Tracking

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `event.qr_scan` | `event_id`, `qr_code_id`, `journey_type` | QR code scanned |
| `event.journey_start` | `event_id`, `journey_type` | Journey begins |
| `event.capture_submit` | `event_id`, `fields_captured[]`, `consent_given` | Capture form submitted |
| `event.journey_complete` | `event_id`, `journey_type`, `next_action` | Journey finished |
| `event.followup_sent` | `event_id`, `user_id`, `channel` ('email' / 'sms') | Follow-up triggered |
| `event.followup_opened` | `event_id`, `user_id`, `channel` | Follow-up opened |

### 2.9 Dealer Portal Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `portal.catalog_search` | `query`, `filters[]`, `results_count` | Catalog search |
| `portal.product_view` | `product_id`, `sku` | Product detail viewed |
| `portal.cart_add` | `sku`, `quantity`, `cart_name` | Added to cart |
| `portal.order_placed` | `order_id`, `total`, `items_count`, `has_backorder` | Order submitted |
| `portal.training_start` | `course_id`, `course_type` | Training started |
| `portal.training_complete` | `course_id`, `score`, `certification` | Training completed |
| `portal.asset_download` | `asset_id`, `asset_type` | Asset downloaded |
| `portal.campaign_view` | `campaign_id` | Campaign details viewed |

### 2.10 Mobile App Events

| Event Name | Properties | Trigger |
|------------|-----------|---------|
| `app.device_paired` | `device_type`, `device_model`, `connection_type` | Device paired |
| `app.device_control` | `device_id`, `action`, `value` | Device setting changed |
| `app.checklist_started` | `checklist_type` | Checklist opened |
| `app.checklist_completed` | `checklist_type`, `items_checked` | Checklist finished |
| `app.maintenance_reminder_set` | `product_id`, `reminder_type`, `frequency` | Reminder configured |

---

## 3. Analytics Implementation

### 3.1 Funnel Definitions

#### Education → Purchase Funnel

```
Stage 1: Discovery
  page.view WHERE page_type IN ('home', 'category_hub')
    ↓
Stage 2: Education
  content.article_view OR content.video_play OR tool.*.start
    ↓
Stage 3: Consideration
  buybox.impression
    ↓
Stage 4: Channel Selection
  buybox.channel_click
    ↓
Stage 5: (Downstream - tracked via channel partner attribution or post-purchase registration)
```

#### Locator → Dealer Conversion

```
Stage 1: Search
  locator.search
    ↓
Stage 2: Browse Results
  locator.result_view (count unique dealers viewed)
    ↓
Stage 3: Engage
  locator.dealer_click WHERE action = 'profile'
    ↓
Stage 4: Action
  locator.dealer_click WHERE action IN ('directions', 'call', 'website')
```

#### Event → Conversion

```
Stage 1: Scan
  event.qr_scan
    ↓
Stage 2: Capture
  event.capture_submit
    ↓
Stage 3: Follow-up Engagement
  event.followup_opened
    ↓
Stage 4: Channel Selection
  buybox.channel_click WHERE event_attribution IS NOT NULL
```

### 3.2 LTV Proxy Scoring

Since we don't own the full transaction for most purchases, LTV is estimated via engagement signals:

| Signal | Points | Rationale |
|--------|--------|-----------|
| Account created | 10 | Basic identity commitment |
| Rig profile completed | 15 | Deep investment |
| Product registered | 20 | Ownership confirmed |
| Warranty activated | 10 | Ongoing relationship |
| Buy Box channel click | 5 | Purchase intent |
| Repeat Buy Box click (30d) | 15 | Returning buyer |
| Training content viewed | 3 | Engagement depth |
| Tool completed (hitch selector) | 10 | High-intent |
| Event capture | 8 | In-person engagement |
| App device paired | 12 | Product ecosystem lock-in |
| Maintenance checklist completed | 5 | Active ownership |

Composite score calculated daily per user. Cohort comparisons by acquisition source, rig type, category interest.

### 3.3 Dealer Enablement Analytics

| Metric | Calculation |
|--------|-------------|
| Training completion rate | completed / assigned per dealer per tier |
| Certification rate | certifications / eligible dealers |
| Training → ordering correlation | Order value delta: 30d post-training vs 30d pre-training |
| Content engagement score | Downloads + views + video completions per dealer |
| Program compliance | Score based on assortment + execution + training |

### 3.4 Implementation Notes

- **CDP:** Segment (or mParticle) as event router
- **Warehouse:** Events replicated to BigQuery/Snowflake for analysis
- **Activation:** Segment → Klaviyo for email/SMS, Segment → ad platforms for retargeting
- **Dashboards:** Looker/Metabase connected to warehouse
- **Real-time:** Key events (Buy Box clicks, locator actions) available in near-real-time for internal dashboards
