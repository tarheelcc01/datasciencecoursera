# Camco Digital Platform — Shopify Multi-Store Governance

## 1. Store Ecosystem Overview

Camco operates multiple Shopify stores, each with a distinct mission and audience. SKU governance ensures no channel conflict by enforcing strict eligibility rules at the store level.

```
┌─────────────────────────────────────────────────────┐
│               SHOPIFY STORE ECOSYSTEM                │
│                                                      │
│  ┌─────────────────────────────────────────────────┐│
│  │ CONSUMER-FACING (DTC-APPROVED ONLY)             ││
│  │                                                  ││
│  │  ┌──────────┐ ┌──────────────┐ ┌─────────────┐ ││
│  │  │  Parts   │ │ Consumables  │ │ Warranty /  │ ││
│  │  │  Store   │ │ Subscription │ │ Protection  │ ││
│  │  │          │ │    Store     │ │   Store     │ ││
│  │  └──────────┘ └──────────────┘ └─────────────┘ ││
│  │                                                  ││
│  │  ┌──────────────────────────────────────────┐   ││
│  │  │        Pop-up / Event Store               │   ││
│  │  │        (Temporary, event-scoped)          │   ││
│  │  └──────────────────────────────────────────┘   ││
│  └─────────────────────────────────────────────────┘│
│                                                      │
│  ┌─────────────────────────────────────────────────┐│
│  │ B2B                                              ││
│  │                                                  ││
│  │  ┌──────────────────────────────────────────┐   ││
│  │  │         Dealer Portal                     │   ││
│  │  │         (Shopify Plus B2B Channel)        │   ││
│  │  └──────────────────────────────────────────┘   ││
│  └─────────────────────────────────────────────────┘│
│                                                      │
│  ┌─────────────────────────────────────────────────┐│
│  │ INTERNAL (IP/SSO RESTRICTED)                     ││
│  │                                                  ││
│  │  ┌──────────┐ ┌──────────────┐ ┌─────────────┐ ││
│  │  │ Employee │ │ CX Warranty  │ │   Sales     │ ││
│  │  │  Store   │ │ Fulfillment  │ │  Samples    │ ││
│  │  └──────────┘ └──────────────┘ └─────────────┘ ││
│  └─────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────┘
```

---

## 2. Store Definitions

### 2.1 Parts Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Sell replacement parts that are NOT available through retail/dealer channels |
| **Audience** | Consumers who need specific replacement components |
| **SKU Eligibility** | `dtc_approved = true AND dtc_category = 'parts' AND channel_restricted = false` |
| **Pricing** | MSRP (UMAP not enforced in consumer UI) |
| **Shopify Configuration** | Separate Shopify store; Products synced via API |
| **Identity** | Shared Camco login (Shopify customer accounts + unified identity) |
| **Discovery** | Linked from Confidence Engine PDP "replacement parts" section, support hub, account area |

**Channel conflict safeguard:** If a part SKU becomes available through a retail/dealer channel, it must be removed from this store. The admin console flags conflicting SKUs.

### 2.2 Consumables Subscription Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Subscription and reorder for consumable products (filters, chemicals, anode rods, etc.) |
| **Audience** | Consumers with registered products or known consumable needs |
| **SKU Eligibility** | `is_consumable = true AND dtc_approved = true` |
| **Pricing** | MSRP with subscription discount (e.g., 10% off for auto-ship) |
| **Shopify Configuration** | Shopify + Recharge (or Shopify native subscriptions) for recurring orders |
| **Identity** | Shared Camco login; subscription linked to product registration |
| **Discovery** | Linked from account area "recommended consumables," post-registration flows, maintenance reminders |

**Subscription mechanics:**
- Frequencies: monthly, bi-monthly, quarterly, semi-annual
- User can pause, skip, cancel
- Smart recommendations based on registered products and rig profile

### 2.3 Warranty / Protection Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Sell extended warranties and service plans |
| **Audience** | Consumers who have purchased or registered Camco products |
| **SKU Eligibility** | `dtc_category = 'warranty'` (protection plan SKUs only) |
| **Pricing** | Plan pricing (tiered by product category and coverage duration) |
| **Shopify Configuration** | Separate Shopify store; Plans as products with metadata for terms |
| **Identity** | Shared Camco login; warranty linked to product registration |
| **Discovery** | Linked from product registration confirmation, account warranty section, PDP "protect your purchase" |

### 2.4 Pop-up / Event Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Temporary event-specific commerce (NASCAR, RV shows, campground activations) |
| **Audience** | Event attendees |
| **SKU Eligibility** | Curated per event: `sku_id IN events.approved_skus WHERE event_id = [current_event]` |
| **Pricing** | MSRP or event-specific promotional pricing |
| **Shopify Configuration** | Single Shopify store with event-tagged collections; products toggled per event |
| **Identity** | Shared Camco login; event attribution captured |
| **Discovery** | QR codes at event, event landing page, event email follow-ups |

**Event store lifecycle:**
1. Trade marketing creates event in admin console
2. Selects approved SKUs for the event
3. SKUs are tagged and published to event store collection
4. QR codes generated linking to event-specific collection
5. Post-event: collection unpublished, SKUs remain in catalog but hidden

### 2.5 Employee Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Internal employee purchases at employee pricing |
| **Audience** | Camco employees (authenticated via SSO) |
| **SKU Eligibility** | All SKUs (no restrictions) |
| **Pricing** | Employee discount pricing (e.g., cost + margin or fixed discount %) |
| **Shopify Configuration** | Separate store; SSO-gated; IP restriction optional |
| **Identity** | Corporate SSO (Okta/Azure AD) linked to Camco unified identity |
| **Access Control** | SSO required; optionally restricted to corporate network/VPN |

### 2.6 CX Warranty Fulfillment Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Internal operations: CX team fulfills warranty replacement orders |
| **Audience** | Customer support / CX agents |
| **SKU Eligibility** | Warranty-eligible replacement SKUs |
| **Pricing** | $0 or internal cost (warranty fulfillment, no consumer payment) |
| **Shopify Configuration** | Internal store; draft orders created by CX agents |
| **Identity** | Internal SSO |
| **Access Control** | Internal only; CX role required |

**Workflow:**
1. Consumer submits warranty claim (via website or phone)
2. CX agent reviews and approves claim
3. CX agent creates fulfillment order in CX store (selecting replacement SKU)
4. Order ships directly to consumer
5. Claim status updated in consumer's account

### 2.7 Sales Samples Store

| Attribute | Value |
|-----------|-------|
| **Mission** | Sales team orders product samples for demos, dealer visits, trade shows |
| **Audience** | Sales reps / Key Account Managers |
| **SKU Eligibility** | Sample-eligible SKUs (tagged by product team) |
| **Pricing** | Internal cost or $0 (budget-tracked) |
| **Shopify Configuration** | Internal store; approval workflow for orders above threshold |
| **Identity** | Internal SSO |
| **Access Control** | Internal only; sales role required |

---

## 3. SKU Governance Rules Engine

### 3.1 Rule Structure

Each store has a set of eligibility rules evaluated against SKU attributes:

```typescript
interface EligibilityRule {
  id: string;
  storeCode: StoreCode;         // 'parts_store' | 'consumables_store' | ...
  ruleType: 'include' | 'exclude';
  conditions: Condition[];       // AND logic within a rule
  priority: number;             // Higher = evaluated first
  active: boolean;
}

interface Condition {
  field: string;                // SKU field name
  operator: 'eq' | 'ne' | 'in' | 'not_in' | 'gt' | 'lt';
  value: any;                   // Comparison value
}

type StoreCode =
  | 'parts_store'
  | 'consumables_store'
  | 'warranty_store'
  | 'event_store'
  | 'employee_store'
  | 'cx_fulfillment'
  | 'sales_samples'
  | 'dealer_portal';
```

### 3.2 Default Rules

```
PARTS STORE:
  INCLUDE WHERE dtc_approved = true
    AND dtc_category = 'parts'
    AND channel_restricted = false

CONSUMABLES STORE:
  INCLUDE WHERE is_consumable = true
    AND dtc_approved = true

WARRANTY STORE:
  INCLUDE WHERE dtc_category = 'warranty'

EVENT STORE:
  INCLUDE WHERE sku_id IN (SELECT approved_skus FROM events WHERE status = 'active')
  NOTE: Dynamic per-event; curated by trade marketing

EMPLOYEE STORE:
  INCLUDE WHERE status = 'active'
  (All active SKUs eligible)

CX FULFILLMENT:
  INCLUDE WHERE dtc_approved = true
    AND dtc_category IN ('parts', 'consumable')
  NOTE: Limited to warranty-eligible replacements

SALES SAMPLES:
  INCLUDE WHERE sample_eligible = true

DEALER PORTAL:
  INCLUDE WHERE status = 'active'
  (Full catalog; dealer pricing applied)
```

### 3.3 Conflict Detection

The governance engine runs conflict detection on every SKU update:

```typescript
interface ConflictCheck {
  sku: string;
  conflicts: ConflictDetail[];
}

interface ConflictDetail {
  type: 'channel_conflict' | 'pricing_leak' | 'audience_mismatch';
  description: string;
  severity: 'error' | 'warning';
  stores_affected: StoreCode[];
}
```

**Channel conflict detection rules:**

| Check | Logic | Severity |
|-------|-------|----------|
| DTC part sold in retail | SKU is `dtc_approved` AND `channel_restricted` is being set to `true` | Error |
| Consumable in non-approved store | SKU is `is_consumable` but appears in `parts_store` | Warning |
| Non-DTC SKU in consumer store | SKU without `dtc_approved` in any consumer-facing store | Error |
| UMAP exposure | UMAP price visible in consumer store product data | Error |

### 3.4 Enforcement Points

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  SKU Update   │───>│  Rules       │───>│  Store Sync  │
│  (Admin/ERP)  │    │  Evaluation  │    │  (Shopify)   │
└──────────────┘    └──────┬───────┘    └──────────────┘
                           │
                    ┌──────▼───────┐
                    │  Conflict    │
                    │  Detection   │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Alert /     │
                    │  Block       │
                    └──────────────┘
```

**Enforcement flow:**
1. SKU attribute changes in admin or via ERP sync
2. Eligibility rules engine re-evaluates the SKU against all store rules
3. Conflict detection runs
4. If `error` severity conflict: block the change and notify admin
5. If `warning` severity: allow but log and notify
6. If clean: update `eligible_stores` array on SKU record
7. Shopify sync service publishes/unpublishes products in each store accordingly

---

## 4. Shopify Store Sync Architecture

### 4.1 Product Sync Service

```typescript
// Runs on SKU eligibility change
async function syncSkuToStores(sku: SKU): Promise<void> {
  const eligibleStores = evaluateEligibility(sku);

  for (const store of ALL_STORES) {
    const shopifyClient = getShopifyClient(store.code);
    const isEligible = eligibleStores.includes(store.code);
    const existsInStore = await shopifyClient.productExists(sku.sku_code);

    if (isEligible && !existsInStore) {
      // Create product in store with store-specific pricing
      await shopifyClient.createProduct(
        mapSkuToShopifyProduct(sku, store)
      );
    } else if (isEligible && existsInStore) {
      // Update product data
      await shopifyClient.updateProduct(
        mapSkuToShopifyProduct(sku, store)
      );
    } else if (!isEligible && existsInStore) {
      // Remove from store (unpublish, don't delete)
      await shopifyClient.unpublishProduct(sku.sku_code);
    }
  }
}
```

### 4.2 Pricing by Store

| Store | Pricing Source | Display |
|-------|---------------|---------|
| Parts Store | MSRP | Consumer sees MSRP |
| Consumables Store | MSRP (subscription: MSRP - discount%) | Consumer sees MSRP + subscription price |
| Warranty Store | Plan price | Consumer sees plan price |
| Event Store | MSRP or promo price | Consumer sees listed price |
| Employee Store | Employee price (cost + X% or MSRP - Y%) | Employee sees employee price |
| CX Fulfillment | $0 or internal cost | CX agent sees internal cost |
| Sales Samples | $0 or internal cost | Sales rep sees internal cost |
| Dealer Portal | Dealer cost / tier pricing | Dealer sees their negotiated price |

### 4.3 Identity Integration

All Shopify stores use Shopify's Multipass (Shopify Plus) or Shopify Customer Account API to enable single sign-on with the Camco unified identity:

```
┌─────────────────┐
│ Camco Identity   │
│ (Auth Service)   │
└────────┬────────┘
         │ JWT / Multipass token
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│Store 1 │ │Store 2 │ ... (all stores)
│Customer│ │Customer│
│Account │ │Account │
└────────┘ └────────┘
```

**Flow:**
1. User authenticates on Confidence Engine (or any surface)
2. Auth service issues JWT
3. When user navigates to a Shopify store, Multipass token is generated server-side
4. User is auto-logged into the Shopify store with their Camco identity
5. Purchase history from all stores aggregated in unified profile

---

## 5. Shopify Store Configuration Checklist

### Per Store Setup

- [ ] Shopify store created with appropriate plan (Plus for B2B, Standard for others)
- [ ] Theme customized or headless storefront configured
- [ ] Multipass enabled (Plus stores) or Customer Account API configured
- [ ] Products synced via Product Sync Service
- [ ] Pricing rules configured per store type
- [ ] Checkout customizations (consent capture, event attribution)
- [ ] Order webhooks → central order service for unified reporting
- [ ] Access restrictions (SSO, IP range) for internal stores
- [ ] Analytics: Segment integration for purchase events

### SKU Onboarding Checklist

For each new SKU entering the system:

- [ ] Product data complete (name, description, images, specs)
- [ ] `dtc_approved` flag set correctly
- [ ] `dtc_category` assigned if DTC-approved
- [ ] `channel_restricted` flag set correctly
- [ ] `is_consumable` flag set if applicable
- [ ] `is_subscription_eligible` flag set if applicable
- [ ] Pricing set: MSRP, dealer cost, employee price, UMAP (if applicable)
- [ ] Legacy cross-reference codes entered
- [ ] Eligibility rules evaluated → `eligible_stores` computed
- [ ] Conflict detection passed
- [ ] Product synced to eligible Shopify stores

---

## 6. UMAP Considerations (Future-Ready)

### Current State (MVP)
- UMAP price stored in SKU data model (`umap_price` field)
- UMAP is **never** displayed to consumers on any surface
- UMAP is available in admin console for internal reference
- UMAP visibility in dealer portal controlled by feature flag (OFF in MVP)

### Future Enforcement
When UMAP enforcement is activated:

1. **Dealer Portal:** UMAP shown alongside dealer cost as "Minimum Advertised Price"
2. **Monitoring:** Automated scraping or API checks of retailer prices vs UMAP
3. **Alerting:** Dashboard showing UMAP violations by retailer/dealer
4. **Enforcement Actions:** Logged in admin console; triggers for compliance workflows
5. **Consumer Surfaces:** Never show UMAP; Buy Box does not show prices (or shows MSRP only with explicit approval)

### Data Model Support
```sql
-- Already in SKU table:
umap_price NUMERIC(10,2)

-- Future addition:
CREATE TABLE umap_violations (
  id          UUID PRIMARY KEY,
  sku_id      UUID REFERENCES skus(id),
  retailer    TEXT,                    -- 'amazon', 'walmart', 'dealer_[id]'
  observed_price NUMERIC(10,2),
  umap_price  NUMERIC(10,2),
  violation_pct NUMERIC(5,2),         -- how far below UMAP
  detected_at TIMESTAMPTZ,
  resolved    BOOLEAN DEFAULT FALSE,
  resolved_at TIMESTAMPTZ,
  notes       TEXT
);
```
