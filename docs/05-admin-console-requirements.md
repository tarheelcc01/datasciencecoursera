# Camco Digital Platform — Admin Console Requirements

## 1. Admin Console Overview

The admin console is an internal-only application for managing the Camco Digital Platform's configurable systems. It is built as a separate Next.js app (or route group) behind SSO authentication with `internal_admin` role requirement.

**URL:** `admin.camco.com` (or `/admin` route group with middleware auth check)

---

## 2. Dealer Locator Admin

### 2.1 Tier Management

| Feature | Details |
|---------|---------|
| View all dealers | Sortable/filterable table: name, tier, score, locations count, badges, status |
| Edit dealer tier | Dropdown: Authorized → Certified → Preferred. Requires confirmation + audit log entry |
| Bulk tier update | CSV import for tier changes (with preview + confirm) |
| Tier criteria display | Reference card showing requirements for each tier |

### 2.2 Badge Management

| Feature | Details |
|---------|---------|
| Badge types CRUD | Create/edit badge types: name, icon, description, criteria |
| Award badges | Assign badge to dealer or specific location. Set expiration if applicable |
| Revoke badges | Remove with reason (logged) |
| Badge audit trail | Full history of badge changes per dealer |

### 2.3 Ranking Configuration

```
┌───────────────────────────────────────────────────────┐
│ Locator Ranking Weights                                │
│                                                       │
│ Factor                          Weight    Preview     │
│ ──────────────────────────────────────────────────    │
│ Distance (baseline)             ████████░░  80%       │
│ Inventory sharing (in-stock)    ██████████  100%      │
│ Training/certification          ██████░░░░  60%       │
│ Program compliance              █████░░░░░  50%       │
│ Service/install capabilities    ██████░░░░  60%       │
│                                                       │
│ [Preview ranking for ZIP: _____ ]                     │
│                                                       │
│ [Save Changes]  [Reset to Defaults]                   │
└───────────────────────────────────────────────────────┘
```

| Feature | Details |
|---------|---------|
| Weight sliders | Adjust 0–100% weight for each ranking factor |
| Preview | Enter a ZIP code to see how ranking would change with new weights |
| Save/revert | Save with audit log; revert to previous configuration |
| A/B test support | Future: ability to run two ranking configs simultaneously with traffic split |

### 2.4 Sponsored Placement Management

| Feature | Details |
|---------|---------|
| Create placement | Select dealer + location, set geo target (center + radius), date range, budget |
| Guardrail enforcement | System prevents: (a) `can_outrank_instock` = true, (b) above-fold share > configured max |
| Active placements list | Table with status, spend, impressions, clicks, CTR |
| Pause/resume | Toggle active status |
| Budget alerts | Notification when budget reaches 80%, 100% |

### 2.5 Locator Analytics Dashboard

| Metric | Visualization |
|--------|--------------|
| Total searches | Time series (daily/weekly/monthly) |
| Searches by region | Heat map overlay |
| Top searched ZIP codes | Ranked table |
| Click-through rate | Results clicks / search impressions |
| Dealer action breakdown | Pie chart: directions vs call vs website vs profile |
| Sponsored performance | Impressions, clicks, CTR, cost per click |
| In-stock intent match rate | % of in-stock searches that found a matched dealer |

---

## 3. Buy Box Admin

### 3.1 Channel Configuration

| Feature | Details |
|---------|---------|
| Channel list | Manage available channels: name, logo, URL template, active status |
| Default channel order | Configure display order (or set to randomized) |
| Channel availability per SKU | Override which channels show for specific SKUs |
| Exclusive campaigns | Create time-bound campaigns where one channel is featured (not sole, just prominent) |

### 3.2 DTC Eligibility Management

| Feature | Details |
|---------|---------|
| DTC-approved SKU list | Searchable table of all DTC-approved SKUs with category |
| Add/remove DTC approval | Toggle DTC eligibility per SKU with category assignment |
| Bulk import | CSV upload for DTC eligibility changes |
| Conflict detection | Warning if a SKU marked DTC-approved is also actively sold in retail/dealer channels |

### 3.3 Buy Box Analytics

| Metric | Visualization |
|--------|--------------|
| Total impressions | Time series |
| Channel selection distribution | Stacked bar chart by channel |
| Channel mix by category | Grouped bar chart |
| Install intent rate | % selecting "install for me" vs "DIY" |
| Top products by Buy Box engagement | Ranked table |
| Conversion by source page | Table: page type → impression → click rate |

---

## 4. Content Admin

### 4.1 Content Management

| Feature | Details |
|---------|---------|
| Content library | All content atoms with taxonomy tags, status, audience, format |
| Create/edit content | Rich text editor + media upload + taxonomy tagging |
| Content derivatives | View all derivatives generated from a content atom |
| Publishing workflow | Draft → Review → Published → Archived |
| Audience gating | Tag content as consumer-only, dealer-only, or both |

### 4.2 Content Taxonomy Management

| Feature | Details |
|---------|---------|
| Category management | CRUD for content categories |
| Tag management | Create/edit/merge tags across all taxonomy dimensions |
| Bulk re-tag | Select multiple content items and apply/remove tags |

---

## 5. Event Admin

### 5.1 Event Management

| Feature | Details |
|---------|---------|
| Create event | Name, type, venue, dates, location, campaign ID |
| Configure journeys | Select which category journeys are active for this event |
| Generate QR codes | Auto-generate QR codes for each active journey; download printable assets |
| Event store config | Toggle event store; select approved SKUs |
| Event status | Upcoming → Active → Completed lifecycle |

### 5.2 Event Analytics

| Metric | Visualization |
|--------|--------------|
| Total QR scans | Counter + time series |
| Capture rate | Captures / scans (%) |
| Captures by journey | Bar chart |
| Consent rate | % granting marketing consent |
| Post-event follow-up performance | Open rate, click rate, channel selection rate |
| Event ROI proxy | Captures × downstream engagement score |

---

## 6. Dealer Portal Admin (Internal View)

### 6.1 Dealer Account Management

| Feature | Details |
|---------|---------|
| Dealer list | All dealers with tier, status, location count, user count |
| Create dealer account | Company info, primary contact, tier assignment |
| Manage dealer users | Invite, role assignment, deactivation |
| Multi-location setup | Add locations under parent dealer, configure access |

### 6.2 Training & Enablement Admin

| Feature | Details |
|---------|---------|
| Course management | CRUD courses, assign tier requirements, upload content |
| Live event scheduling | Create Teams training events, set tier eligibility |
| Certification tracking | View completion rates by dealer, tier, individual |
| Asset library management | Upload/organize dealer-facing assets |
| Layout management | Upload stock layout options (3–5), assign tier eligibility |

### 6.3 Campaign & Program Admin

| Feature | Details |
|---------|---------|
| Create campaigns | Name, dates, eligibility criteria, assets, how-to content |
| Program rules | Define tier progression requirements, compliance criteria |
| Tier dashboard config | Set scoring weights for tier progression |

---

## 7. SKU Governance Admin

### 7.1 Store Eligibility Rules Engine

```
┌───────────────────────────────────────────────────────┐
│ Store Eligibility Rules                                │
│                                                       │
│ Store: [Parts Store ▼]                                │
│                                                       │
│ Rules:                                                │
│ ┌───────────────────────────────────────────────────┐ │
│ │ IF dtc_approved = true                            │ │
│ │ AND dtc_category = 'parts'                        │ │
│ │ AND channel_restricted = false                    │ │
│ │ THEN: INCLUDE in Parts Store                      │ │
│ └───────────────────────────────────────────────────┘ │
│                                                       │
│ [Add Rule]  [Test with SKU: ________ ]  [Preview]     │
│                                                       │
│ Currently eligible SKUs: 342                          │
│ [View full list]                                      │
│                                                       │
│ [Save Rules]                                          │
└───────────────────────────────────────────────────────┘
```

| Feature | Details |
|---------|---------|
| Rules editor | Visual rule builder: field + operator + value, combinable with AND/OR |
| Test SKU | Enter a SKU to see which stores it would be eligible for |
| Preview changes | See how rule changes would affect eligibility counts before saving |
| Audit log | All rule changes logged with user and timestamp |

### 7.2 UMAP Management (Future-Ready)

| Feature | Details |
|---------|---------|
| UMAP price management | Set/update UMAP per SKU (data stored, not consumer-facing) |
| Violation monitoring | Future: detect consumer-facing prices below UMAP |
| Dealer guidance | Show UMAP in dealer portal (when feature activated) |

**Note:** UMAP UI is hidden in MVP. Data model stores UMAP values. Admin can manage values. Consumer surfaces never display UMAP. Feature flag controls dealer portal visibility.

---

## 8. Analytics Dashboard (Cross-Platform)

### 8.1 Executive Dashboard

| Widget | Metrics |
|--------|---------|
| Platform health | Active users (7d/30d), page views, sessions |
| Buy Box performance | Impressions, clicks, conversion rate, channel mix |
| Locator performance | Searches, dealer clicks, action rate |
| Identity growth | New accounts, profile completions, L0→L3 progression |
| Event performance | Recent event captures, follow-up engagement |
| Dealer portal engagement | Active dealers, orders, training completions |

### 8.2 Self-Service Exploration

- Filter by date range, category, channel, dealer tier, event, campaign
- Export to CSV
- Scheduled email reports (weekly/monthly)
- Saved views/bookmarks

---

## 9. Access Control

| Admin Section | Required Role |
|--------------|---------------|
| Dealer Locator Admin | `internal_admin`, `internal_sales` (read-only) |
| Buy Box Admin | `internal_admin`, `internal_sales` (read-only) |
| Content Admin | `internal_admin`, `internal_marketing` |
| Event Admin | `internal_admin`, `internal_marketing` |
| Dealer Portal Admin | `internal_admin`, `internal_sales` |
| SKU Governance | `internal_admin` |
| Analytics Dashboard | `internal_admin`, `internal_sales`, `internal_marketing` (filtered views) |

---

## 10. Audit & Compliance

All admin actions are logged:

```sql
CREATE TABLE admin_audit_log (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID REFERENCES users(id),
  action      TEXT NOT NULL,          -- 'tier_change', 'badge_award', 'rule_update', 'placement_create', ...
  entity_type TEXT NOT NULL,          -- 'dealer', 'sku', 'event', 'campaign', ...
  entity_id   UUID,
  old_value   JSONB,
  new_value   JSONB,
  ip_address  INET,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_log_entity ON admin_audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_user ON admin_audit_log(user_id);
CREATE INDEX idx_audit_log_date ON admin_audit_log(created_at);
```
