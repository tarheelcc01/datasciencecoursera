# Camco Digital Platform — Content Taxonomy & Supply Chain

## 1. Content Atom Model

Every piece of content originates as a **content atom** — a single source of truth from which all derivatives are generated.

### 1.1 Content Atom Structure

```typescript
interface ContentAtom {
  id: string;
  title: string;
  slug: string;
  status: 'draft' | 'review' | 'published' | 'archived';

  // Taxonomy
  category: ProductCategory;
  subcategory: string;
  productFamilies: string[];           // linked product families
  productIds: string[];                // specific products referenced
  contentType: ContentType;
  audience: Audience[];
  lifecycleStage: LifecycleStage[];
  skillLevel: SkillLevel;

  // Source content
  sourceVideo: MediaAsset | null;      // original full-length recording
  sourceDocument: MediaAsset | null;   // original written content
  sourceImages: MediaAsset[];

  // Derivatives (generated from source)
  derivatives: ContentDerivative[];

  // Metadata
  author: string;
  createdAt: string;
  updatedAt: string;
  publishedAt: string | null;
  tags: string[];                      // free-form tags for search
}
```

### 1.2 Taxonomy Dimensions

```typescript
type ProductCategory =
  | 'hitches_towing'
  | 'sanitation'
  | 'water'
  | 'power_electrical'
  | 'leveling_stabilization'
  | 'kitchen_cooking'
  | 'climate_comfort'
  | 'covers_protection'
  | 'general';

type ContentType =
  | 'tutorial'           // 5-7 min educational
  | 'qa_short'           // 60-120 sec Q&A
  | 'install_guide'      // step-by-step installation
  | 'troubleshooting'    // problem → solution
  | 'comparison'         // product comparison
  | 'educational'        // general education
  | 'campaign'           // promotional/campaign content
  | 'one_pager'          // single-page summary
  | 'signage'            // physical signage/display
  | 'syndication'        // retailer content pack

type Audience =
  | 'consumer'
  | 'dealer'
  | 'internal';

type LifecycleStage =
  | 'education'          // learning / considering
  | 'purchase'           // ready to buy
  | 'ownership'          // post-purchase, active use
  | 'service';           // repair, maintenance, warranty

type SkillLevel =
  | 'beginner'
  | 'intermediate'
  | 'advanced';
```

---

## 2. Content Derivative Types

From each content atom, these derivatives are produced:

### 2.1 Derivative Specifications

| Derivative | Format | Duration/Length | Source | Use Cases |
|------------|--------|-----------------|--------|-----------|
| **Tutorial** | Video (MP4) + transcript (MD) | 5–7 minutes | Full source video, edited | Website video library, portal training, app support |
| **Q&A Shorts** (5–15 per atom) | Video (MP4) + caption | 60–120 sec each | Clips from source video | Website Q&A section, social media, event kiosk, portal |
| **Consumer One-Pager** | PDF + web (HTML) | 1 page | Source document + images | Website downloads, event handouts, email attachments |
| **Dealer One-Pager** | PDF + web (HTML) | 1 page | Source document + dealer-specific info | Portal asset library, dealer sales tool |
| **Signage/Layout Assets** | Print-ready (PDF, AI, PNG) | Various sizes | Source images + branding | Dealer physical spaces, event booths |
| **Syndication Pack** | Retailer-specific formats | Per retailer spec | Source content reformatted | Amazon A+, Walmart Rich Media, etc. |

### 2.2 Derivative Generation Workflow

```
┌──────────────────┐
│  CONTENT ATOM    │
│  (source video   │
│   + document     │
│   + images)      │
└────────┬─────────┘
         │
    ┌────▼────┐
    │ Content │
    │ Pipeline│
    └────┬────┘
         │
    ┌────┴─────────────────────────────────────────┐
    │                                               │
    ▼                ▼                ▼             ▼
┌────────┐   ┌────────────┐   ┌──────────┐  ┌──────────┐
│Tutorial│   │ Q&A Shorts │   │One-Pagers│  │Syndication│
│(1 × 5-7│   │(5-15 × 60- │   │(2: cons +│  │Pack      │
│ min)    │   │ 120 sec)   │   │ dealer)  │  │(per      │
└─────┬──┘   └──────┬─────┘   └────┬─────┘  │retailer) │
      │              │              │         └────┬─────┘
      │              │              │              │
      ▼              ▼              ▼              ▼
┌──────────────────────────────────────────────────────┐
│                   CMS / DAM                           │
│  Tagged with shared taxonomy                          │
│  Audience-gated (consumer vs dealer vs internal)      │
└──────────────────────────────────────────────────────┘
         │                    │                │
         ▼                    ▼                ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Confidence  │   │   Dealer     │   │  Retailer    │
│  Engine      │   │   Portal     │   │  Channels    │
│  (consumer)  │   │   (dealer)   │   │  (Amazon,    │
│              │   │              │   │   Walmart)   │
└──────────────┘   └──────────────┘   └──────────────┘
```

---

## 3. Tagging Schema

### 3.1 Required Tags (All Content)

Every content item must have these tags:

| Tag | Type | Required | Example |
|-----|------|----------|---------|
| `category` | Enum (ProductCategory) | Yes | `hitches_towing` |
| `content_type` | Enum (ContentType) | Yes | `tutorial` |
| `audience` | Enum[] (Audience) | Yes | `['consumer', 'dealer']` |
| `lifecycle_stage` | Enum[] (LifecycleStage) | Yes | `['education', 'ownership']` |
| `skill_level` | Enum (SkillLevel) | Yes | `beginner` |

### 3.2 Optional Tags

| Tag | Type | Example |
|-----|------|---------|
| `product_families` | String[] | `['eaz-lift-wd-hitches']` |
| `product_ids` | UUID[] | Product references |
| `subcategory` | String | `weight_distribution` |
| `format` | Enum | `video`, `pdf`, `web`, `image` |
| `season` | Enum | `spring`, `summer`, `fall`, `winter`, `all` |
| `campaign_id` | String | Campaign reference |
| `event_id` | UUID | Event reference |
| `free_tags` | String[] | `['first-time-towing', 'anti-sway']` |

### 3.3 Audience Gating Rules

| Audience Tag | Visible On |
|-------------|-----------|
| `consumer` | Confidence Engine, Mobile App, Event Mode |
| `dealer` | Dealer Portal only |
| `consumer, dealer` | Both surfaces (content may differ in presentation) |
| `internal` | Admin console only |

---

## 4. Content Surfaces & Display Rules

### 4.1 Confidence Engine (Consumer)

| Section | Content Types Shown | Filters Applied |
|---------|-------------------|-----------------|
| Category hub: education blocks | `tutorial`, `educational`, `qa_short` | `audience: consumer`, `category: [hub category]` |
| Category hub: FAQ | `educational` (Q&A format) | `audience: consumer`, `category: [hub category]` |
| PDP: install steps | `install_guide` | `audience: consumer`, `product_ids: [product]` |
| PDP: troubleshooting | `troubleshooting` | `audience: consumer`, `product_ids: [product]` |
| Support hub: knowledge base | All consumer types | `audience: consumer` |
| Support hub: video library | `tutorial`, `qa_short` | `audience: consumer` |
| Event kiosk | `qa_short`, `educational` | `audience: consumer`, `category: [journey]` |

### 4.2 Dealer Portal

| Section | Content Types Shown | Filters Applied |
|---------|-------------------|-----------------|
| Training library | `tutorial`, `qa_short` | `audience: dealer` or `audience: consumer, dealer` |
| Asset library | `one_pager`, `signage` | `audience: dealer` |
| Product detail: sell sheets | `one_pager` (dealer variant) | `audience: dealer`, `product_ids: [product]` |
| Campaign assets | `campaign` | `audience: dealer`, `campaign_id: [campaign]` |

### 4.3 Retailer Syndication

| Retailer | Format | Content Types |
|----------|--------|--------------|
| Amazon | A+ Content (HTML modules) | Product descriptions, feature bullets, comparison tables, images |
| Walmart | Rich Media (Walmart spec) | Product descriptions, images, enhanced content |
| Camping World | Standard product feed | Descriptions, specs, images |

---

## 5. Content Data Model

```sql
CREATE TABLE content_atoms (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title           TEXT NOT NULL,
  slug            TEXT UNIQUE NOT NULL,
  status          TEXT DEFAULT 'draft',  -- 'draft', 'review', 'published', 'archived'

  -- Taxonomy
  category        TEXT NOT NULL,
  subcategory     TEXT,
  content_type    TEXT NOT NULL,
  audience        TEXT[] NOT NULL,        -- ['consumer', 'dealer']
  lifecycle_stages TEXT[] NOT NULL,
  skill_level     TEXT NOT NULL,

  -- Linked products
  product_family_slugs TEXT[],
  product_ids     UUID[],

  -- Source content
  body_markdown   TEXT,                   -- written content
  source_video_url TEXT,
  source_images   JSONB,                  -- [{url, alt, caption}]

  -- Metadata
  author          TEXT,
  tags            TEXT[],
  season          TEXT,
  campaign_id     TEXT,
  event_id        UUID,

  -- Timestamps
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW(),
  published_at    TIMESTAMPTZ
);

CREATE INDEX idx_content_category ON content_atoms(category);
CREATE INDEX idx_content_type ON content_atoms(content_type);
CREATE INDEX idx_content_audience ON content_atoms USING GIN(audience);
CREATE INDEX idx_content_tags ON content_atoms USING GIN(tags);
CREATE INDEX idx_content_products ON content_atoms USING GIN(product_ids);

CREATE TABLE content_derivatives (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  atom_id         UUID REFERENCES content_atoms(id),

  derivative_type TEXT NOT NULL,         -- 'tutorial', 'qa_short', 'one_pager_consumer', 'one_pager_dealer', 'signage', 'syndication'
  title           TEXT NOT NULL,
  format          TEXT NOT NULL,         -- 'video', 'pdf', 'html', 'image', 'print'

  -- Content
  file_url        TEXT,
  duration_seconds INT,                  -- for video derivatives
  transcript      TEXT,                  -- for video derivatives

  -- Targeting
  audience        TEXT[] NOT NULL,
  retailer_target TEXT,                  -- for syndication: 'amazon', 'walmart', etc.

  -- Status
  status          TEXT DEFAULT 'draft',
  published_at    TIMESTAMPTZ,

  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_derivatives_atom ON content_derivatives(atom_id);
CREATE INDEX idx_derivatives_type ON content_derivatives(derivative_type);
```

---

## 6. Content Pipeline Automation

### 6.1 From Source Video to Derivatives

```
1. UPLOAD
   Source video uploaded to DAM/CMS
   └─ Triggers: transcription service (Whisper/Rev)

2. TRANSCRIBE
   Auto-generated transcript + timestamps
   └─ Triggers: content atom creation with metadata

3. SEGMENT
   Content team reviews transcript, marks clip boundaries
   └─ For each clip: start_time, end_time, question, answer

4. GENERATE
   Automated pipeline:
   ├─ Tutorial: trim source to 5-7 min, add intro/outro, compress
   ├─ Q&A Shorts: extract each clip, add title card, compress
   ├─ Transcripts: format as markdown articles
   └─ Thumbnails: extract key frames

5. TAG
   Content team applies taxonomy tags (some auto-suggested from transcript)

6. REVIEW
   Editor reviews all derivatives for quality

7. PUBLISH
   Publishing pushes content to all relevant surfaces based on audience tags
```

### 6.2 From Source Document to Derivatives

```
1. AUTHOR
   Write source content in CMS (markdown + structured fields)

2. GENERATE
   ├─ Consumer one-pager: apply consumer template, export PDF + HTML
   ├─ Dealer one-pager: apply dealer template (add technical specs, pricing guidance), export PDF + HTML
   ├─ Signage: extract key messages, apply signage templates
   └─ Syndication: reformat per retailer spec

3. TAG + REVIEW + PUBLISH (same as video flow)
```

---

## 7. Syndication Pack Format

### 7.1 Amazon A+ Content Pack

| Component | Source | Format |
|-----------|--------|--------|
| Product title | Product data | Text (200 char max) |
| Bullet points (5) | Content atom summary | Text (500 char each) |
| Product description | Content atom body | HTML (2000 char) |
| A+ modules | Content atom + images | HTML modules per Amazon spec |
| Images (7+) | Source images | JPEG, 1000×1000px min |
| Video | Tutorial derivative | MP4, < 5 min |

### 7.2 Walmart Rich Media Pack

| Component | Source | Format |
|-----------|--------|--------|
| Product title | Product data | Text |
| Key features | Content atom summary | Structured text |
| Rich media modules | Content atom + images | Per Walmart content API spec |
| Images (4+) | Source images | JPEG, 2000×2000px |

### 7.3 Standard Feed (Other Retailers)

| Component | Source | Format |
|-----------|--------|--------|
| Product data | SKU database | CSV/XML per feed spec |
| Images | Source images | URLs to CDN |
| Descriptions | Content atom body | Plain text |
| Specs | Product specs table | Structured key-value |
