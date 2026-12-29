# Technical Plan — Offline-First Pharmacy ePOS SaaS (Bangladesh)

> **Stack Selected:** **Next.js (App Router)** · **React + Vite PWA** · **Node.js (Fastify)** · **PostgreSQL** · **TypeScript** · **Expo (React Native for Android)** · **pnpm + Turborepo Monorepo**  
> **Primary Language:** Bangla (`bn`) default + English (`en`) parity across all surfaces.

---

## 1. Database Choice: PostgreSQL vs MongoDB (Why PostgreSQL Wins Here)

You asked for a recommendation between **PostgreSQL** and **MongoDB**. For a pharmacy ePOS SaaS, **PostgreSQL is strongly recommended** — by a wide margin:

| Requirement | PostgreSQL ✅ | MongoDB ⚠️ |
| :--- | :--- | :--- |
| **Financial & *Baki* Accounting** | True multi-row **ACID transactions** ensure a sale, payment split, customer *baki*, cash ledger, and stock deduction either ALL commit or ALL roll back | Multi-document transactions add overhead, caveats, and subtle bugs for beginners |
| **FEFO Batch & Stock Movements** | Relational foreign keys (`batches -> medicines`, `stock_movements -> batches`) guarantee no orphan stock or phantom batches | Easy to drift out of sync across embedded arrays & separate collections |
| **Reports (P&L, Day Book, Expiry, Multi-Branch)** | SQL `SUM`, `GROUP BY`, window functions, and indexes are fast, exact, and trivial to audit | Complex aggregation pipelines that become hard to maintain & debug |
| **Typo-Tolerant Medicine Search (30k+ SKUs)** | Built-in **`pg_trgm` trigram similarity index** handles misspellings (`npaa` → `Napa`, `seklo` → `Seclo`) with zero extra search server! | Requires Atlas Search or external Elasticsearch |
| **Multi-Tenant Security** | Composite indexes `(org_id, branch_id, ...)` + optional **Row-Level Security (RLS)** prevent cross-pharmacy data leaks at the DB engine level | Application-level filtering only |
| **Flexible Payloads (when needed)** | **`JSONB` columns** handle sync payloads, printer templates, and audit diffs right alongside strict relational tables | Native strength, but unnecessary trade-off |
| **Managed Hosting & Cost** | Affordable managed Postgres everywhere (**Neon, Supabase, Railway, DigitalOcean, or self-hosted VPS + pgBackRest**) | Similar cost, less ecosystem fit for accounting/Prisma |

**Verdict:** Use **PostgreSQL 16+** with **Prisma ORM** (great TypeScript safety & migrations for first-time SaaS builders) + raw SQL migrations only for `pg_trgm` indexes and constraints.

---

## 2. Monorepo & Deployment Architecture

One **`pnpm` + Turborepo** repository keeps marketing, POS, mobile, backend, and shared math perfectly synchronized — while deploying each surface **independently**:

```text
pharma-epos/
├── apps/
│   ├── web-marketing/        # Next.js 15 App Router → oshudkhata.com
│   │                         #   • SEO Bangla/English landing pages (SSG/ISR)
│   │                         #   • Signup / Login / Password reset
│   │                         #   • Subscription & Billing Portal (bKash / Nagad / Card checkout)
│   │                         #   • Required Legal pages (Terms, Privacy, Refund, Delivery)
│   │                         #   • Optional /admin route group (internal Super Admin in Phase 1.5)
│   │
│   ├── web-pos/              # React + Vite + PWA → app.oshudkhata.com
│   │                         #   • Ultra-fast SPA cached via Service Worker (Workbox)
│   │                         #   • Local DB: Dexie.js (IndexedDB) + Outbox sync queue
│   │                         #   • Typo-tolerant search first + USB/BT scanner auto-add on Enter
│   │                         #   • Keyboard shortcuts (F2/F4/F6/F8/F9), 58/80mm print, QR receipt
│   │
│   ├── mobile-android/       # Expo (SDK 52+/53+) React Native → Google Play Store (AAB)
│   │                         #   • Local DB: expo-sqlite (WAL mode) + Outbox sync queue
│   │                         #   • Search-first POS + optional expo-camera scan icon (never blocking)
│   │                         #   • Bluetooth ESC/POS thermal print, expo-secure-store tokens
│   │
│   └── api/                  # Node.js 22 + Fastify + TypeScript + Prisma → api.oshudkhata.com
│                             #   • REST + OpenAPI (/docs), Zod validation, JWT + Refresh rotation
│                             #   • Idempotent sync engine (/v1/sync/push & /v1/sync/pull)
│                             #   • Payment gateway webhooks + background jobs (pg-boss / node-cron)
│
├── packages/
│   ├── config/               # brand.ts, plans.ts (single source of truth for prices & limits!)
│   ├── shared-types/         # Zod schemas & TS DTOs shared by API, Web, and Mobile
│   ├── business-logic/       # Pure functions: FEFO picker, unit conversion, bonus-pack WAC cost,
│   │                         #   split payment validator, baki balance, Bangla/EN invoice builder
│   ├── i18n/                 # bn.json (default), en.json, formatCurrency(), formatDigits()
│   └── ui-tokens/            # CSS vars (Tailwind preset) + React Native theme object
│
├── AGENTS.md
├── docs/
├── pnpm-workspace.yaml
└── turbo.json
```

### Why Vite PWA for `web-pos` instead of Next.js?
- **`web-marketing` MUST be Next.js** for SEO ranking in Bangla (`ফার্মেসি সফটওয়্যার বাংলাদেশ`), fast initial paint, server-side payment redirects, and OpenGraph tags.
- **`web-pos` works 10× cleaner as a Vite React PWA** because an offline-first counter app never needs SSR — Workbox caches the entire static app bundle cleanly so the cashier can open `app.oshudkhata.com` with **zero internet** and start billing immediately!

### Hosting Strategy (Cost-Effective for Early Launch in Bangladesh)
- **Web Marketing (`next.js`):** Vercel (or Cloudflare/VPS) — cheap, global edge + fast in BD via Singapore PoP.
- **Web POS (`vite static PWA`):** Cloudflare Pages / Vercel static CDN (free/near-free, instant offline install!).
- **API (`fastify`):** Railway / Fly.io / Hetzner or DigitalOcean **Singapore (`sgp1`)** droplet (`~20–45ms` RTT from Dhaka!) with Docker.
- **PostgreSQL 16:** Managed Postgres in **Singapore** (Neon / Supabase / DO Managed DB / VPS w/ automated daily encrypted backups to S3/R2).
- **Android Builds:** **Expo EAS Build** (produces signed `.aab` for Google Play and `.apk` for direct pilot testing at Dhaka pharmacies!).

---

## 3. Core PostgreSQL Schema (Multi-Tenant From Day 1)

**Golden Rules:**
1. Every business row includes **`org_id UUID`** (and `branch_id UUID` when branch-scoped). Single-branch shops simply have 1 branch row — upgrading to Enterprise multi-branch later requires **zero migration**.
2. **Money** = `BIGINT` in **paisa** (`৳599.00` = `59900`). Never floating-point!
3. **Stock quantity** = `INTEGER` in **base atomic unit** (e.g., 1 tablet, 1 bottle, 1 piece). Display converts dynamically using `units_per_strip` and `strips_per_box`.
4. **Offline sync** columns on synced tables: `id UUID` (client-generated UUIDv7/v4), `updated_at TIMESTAMPTZ`, `deleted_at TIMESTAMPTZ` (soft delete only!), `server_seq BIGSERIAL` (monotonic cursor for fast delta pull!).

```sql
-- 1. TENANCY & SUBSCRIPTIONS
organizations (
  id, name, slug, phone, email, locale_default DEFAULT 'bn',
  numeral_style DEFAULT 'bn',            -- 'bn' (০১২) or 'en' (012)
  drug_license_no, trade_license_no,
  created_at, updated_at
)

subscriptions (
  id, org_id, plan_code,                 -- 'monthly_single' | 'yearly_single' | 'enterprise_multi'
  billing_cycle,                         -- 'monthly' | 'yearly'
  status,                                -- 'trialing' | 'active' | 'grace_period' | 'read_only'
  trial_ends_at, current_period_start, current_period_end,
  grace_ends_at, branch_limit DEFAULT 1, extra_branches DEFAULT 0,
  updated_at
)

payment_transactions (
  id, org_id, subscription_id,
  gateway,                               -- 'sslcommerz' | 'aamarpay' | 'bkash_tokenized' | 'nagad'
  gateway_tx_id, gateway_val_id, method, -- 'bkash' | 'nagad' | 'rocket' | 'visa' | 'mastercard'
  amount_paisa, currency DEFAULT 'BDT',
  status,                                -- 'initiated' | 'verified' | 'failed' | 'refunded'
  raw_verify_payload JSONB, created_at
)

branches (
  id, org_id, name, code, address, phone, receipt_footer_bn, receipt_footer_en,
  is_active, created_at, updated_at, server_seq
)

users (
  id, org_id, name, phone UNIQUE, email, password_hash,
  role,                                  -- 'owner' | 'branch_manager' | 'pharmacist' | 'cashier'
  allowed_branch_ids UUID[],             -- null/all for owner
  is_active, last_login_at, created_at
)

-- 2. GLOBAL + CUSTOM MEDICINE CATALOG (30,000+ BD Medicines!)
global_medicines (                       -- Shared read-only master catalog synced to orgs
  id, brand_name, generic_name, dosage_form, strength, manufacturer,
  pack_size_label, units_per_strip, strips_per_box,
  mrp_paisa_per_unit, barcode, is_otc, updated_at
)
-- Index: CREATE INDEX idx_gm_trgm ON global_medicines USING gin (brand_name gin_trgm_ops, generic_name gin_trgm_ops);

org_products (                           -- Unified per-org catalog: medicines + cosmetics/OTC + surgical/devices
  id, org_id, global_medicine_id NULL,
  product_type DEFAULT 'medicine',       -- 'medicine' | 'cosmetics' | 'surgical'
  brand_name, generic_name NULL,         -- NULL for non-medicine cosmetics/surgical items
  dosage_form,                           -- 'Tablet'|'Capsule'|'Syrup'|'Cream'|'Injection'|'Drops'|'Inhaler'|'Sachet'|'Bottle'|'Tube'|'Piece'|'Pack'|'Jar'
  strength_or_size NULL,                 -- '500mg+65mg', '60 ml', '10 gm', 'Medium 24pcs', '5 ml'
  category, manufacturer, default_supplier_id NULL REFERENCES suppliers(id),
  rx_type NULL,                          -- 'otc' | 'rx' | 'narcotic' | NULL
  barcode NULL,
  barcode_source,                        -- 'manufacturer' | 'auto_generated' | NULL (ready for Phase 2 stickers!)
  pack_mode DEFAULT 'three_tier',        -- 'three_tier' (Box->Strip->Piece) | 'single_tier' (Box/Carton->Bottle/Tube/Vial/Piece)
  base_unit DEFAULT 'piece',             -- 'piece'|'bottle'|'tube'|'vial'|'inhaler'|'sachet'|'drop'|'pack'|'jar'
  units_per_strip DEFAULT 10,            -- 1 when pack_mode = 'single_tier'
  strips_per_box DEFAULT 10,             -- units per wholesale box/carton when pack_mode = 'single_tier' (1 if bought singly)
  allow_loose_sale BOOLEAN DEFAULT true, -- false for syrups/creams/sealed packs
  track_expiry BOOLEAN DEFAULT true,     -- false for durable devices (e.g. BP machine, digital thermometer)
  default_sale_paisa_per_unit,           -- base unit MRP in integer paisa
  strip_mrp_paisa NULL, box_mrp_paisa NULL,
  reorder_level_units DEFAULT 10, shelf_location NULL,
  is_active, updated_at, deleted_at, server_seq
)
-- Indexes for <15ms duplicate check & search across 30k+ SKUs:
-- CREATE UNIQUE INDEX uq_org_prod_barcode ON org_products (org_id, lower(barcode)) WHERE barcode IS NOT NULL AND deleted_at IS NULL;
-- CREATE UNIQUE INDEX uq_org_prod_identity ON org_products (org_id, lower(brand_name), lower(COALESCE(strength_or_size,'')), lower(dosage_form)) WHERE deleted_at IS NULL;
-- CREATE INDEX idx_org_prod_trgm ON org_products USING gin ((brand_name || ' ' || COALESCE(generic_name,'') || ' ' || COALESCE(manufacturer,'')) gin_trgm_ops);

-- 3. BATCHES & APPEND-ONLY INVENTORY LEDGER (FEFO + Conflict-Safe!)
product_batches (
  id, org_id, branch_id, product_id, supplier_id NULL REFERENCES suppliers(id),
  batch_no, expiry_date DATE,            -- Hard-blocked at POS if < today!
  purchase_cost_paisa_per_unit,          -- Includes bonus-pack weighted average cost (WAC)
  mrp_paisa_per_unit, shelf_location,
  created_at, updated_at, server_seq
)

file_attachments (                       -- Decoupled R2/S3 metadata ONLY (never store raw blobs in Postgres!)
  id, org_id, entity_type,               -- 'product' | 'purchase' | 'stock_movement'
  entity_id UUID NOT NULL,
  file_name, mime_type,                  -- Allowlist: image/jpeg | image/png | image/webp | application/pdf (<= 5MB)
  size_bytes INTEGER, storage_key, thumb_key NULL,
  upload_status DEFAULT 'uploaded',      -- 'pending_upload' (offline queue) | 'uploaded'
  uploaded_by, created_at
)

stock_movements (                        -- APPEND-ONLY! Never overwrite qty blindly from offline clients
  id, org_id, branch_id, product_id, batch_id,
  client_tx_id UUID,                     -- Idempotency key! UNIQUE(org_id, client_tx_id, id)
  movement_type,                         -- 'OPENING' | 'PURCHASE_IN' | 'SALE_OUT' | 'RETURN_IN'
                                         -- | 'SUPPLIER_RETURN' | 'TRANSFER_OUT' | 'TRANSFER_IN'
                                         -- | 'EXPIRED_WRITEOFF' | 'ADJUSTMENT'
  qty_delta_units INTEGER NOT NULL,      -- + for in, - for out (atomic base units)
  ref_type, ref_id UUID, note, created_by, created_at, server_seq
)
-- Materialized / cached branch_batch_balance updated atomically inside the SAME Postgres tx!
-- Negative balances insert a row into `reconciliation_flags` for owner review.

-- 4. SALES, SPLIT PAYMENTS, RECEIPTS & DAY BOOK
sales (
  id, org_id, branch_id, client_tx_id UUID NOT NULL,
  invoice_no,                            -- Local device prefix e.g. M1-D2-000167 (collision-free offline!)
  customer_id NULL, cashier_id,          -- NULL = Walk-in default; due_paisa > 0 REQUIRES non-null customer_id
  subtotal_paisa, discount_type,         -- 'percent' (default) | 'fixed'
  discount_value NUMERIC(8,2) DEFAULT 0, -- raw input (e.g. 5 for 5% or 3 for ৳3 round-off)
  discount_paisa, vat_paisa DEFAULT 0, total_paisa,
  paid_paisa, due_paisa,                 -- due_paisa > 0 posts automatically to customer baki ledger!
  status,                                -- 'completed' | 'voided' | 'refunded'
  sold_at TIMESTAMPTZ, synced_at TIMESTAMPTZ, receipt_token TEXT UNIQUE,
  UNIQUE (org_id, client_tx_id)
)

sale_items (
  id, sale_id, product_id, batch_id,
  unit_sold,                             -- 'piece' (maps to product.base_unit: pc/bottle/tube/vial/sachet/pack) | 'strip' | 'box'
  qty_sold_display, qty_base_units,
  unit_price_paisa, cost_paisa_snapshot, line_discount_paisa, line_total_paisa
)

payment_entries (                        -- Supports Cash + bKash + Nagad + Card + Baki on ONE bill!
  id, org_id, branch_id, sale_id NULL, customer_id NULL, supplier_id NULL,
  direction,                             -- 'in' | 'out'
  method,                                -- 'cash' | 'bkash' | 'nagad' | 'rocket' | 'card' | 'bank'
  amount_paisa, mfs_txn_id NULL, created_by, client_tx_id UUID, created_at
)

-- 5. CUSTOMER BAKI, SUPPLIERS, PURCHASES & TRANSFERS
customers (id, org_id, name, phone, credit_limit_paisa, cached_due_paisa, updated_at, server_seq)
suppliers (id, org_id, name, company, phone, cached_due_paisa, updated_at, server_seq)
purchases (id, org_id, branch_id, supplier_id, invoice_no, total_paisa, paid_paisa, due_paisa, bonus_notes, purchased_at)
stock_transfers (id, org_id, from_branch_id, to_branch_id, status, items_json JSONB, sent_at, received_at)
expenses (id, org_id, branch_id, category, amount_paisa, method, note, spent_at, client_tx_id)
cash_shifts (id, org_id, branch_id, user_id, opened_at, closed_at, expected_cash_paisa, counted_cash_paisa, variance_paisa)
audit_logs (id, org_id, branch_id, actor_id, action, entity_type, entity_id, diff JSONB, source, created_at)
reconciliation_flags (id, org_id, branch_id, type, details JSONB, status, resolved_by, created_at)
```

---

## 4. Offline-First Sync Engine Design

Simple, battle-tested **Outbox Push + Monotonic Cursor Pull** (no fragile CRDT complexity!):

### Local Write Flow (Web Dexie & Android `expo-sqlite`)
1. Cashier clicks **`বিল সম্পন্ন করুন`** (even with Wi-Fi completely OFF).
2. In **one local DB transaction**:
   - Insert `sales`, `sale_items`, `payment_entries`, local `stock_movements` (decrements visible stock immediately).
   - Assign **device-prefixed invoice number**: `{branchCode}-{deviceShortId}-{localCounter}` (e.g. `MR1-A2-001042`) — **guaranteed unique** across 10 offline devices without asking the server!
   - Insert row into `outbox_queue` with `client_tx_id` (UUIDv4), `entity_type`, `payload_json`, `status = 'pending'`, `retry_count = 0`.
3. UI updates **instantly (<50ms)** and Sync Pill displays `◐ অফলাইন · ১টি বিল অপেক্ষায়`.

### Background Sync Worker
- Triggers on: app foreground, network reconnect (`online` event / Expo `NetInfo`), every 30 seconds when online + queue non-empty, or manual tap on Sync Pill.
- **Step 1 — Push (`POST /v1/sync/push`):** Sends up to 50 pending outbox events sorted by `created_at`.
  - Server runs each event inside a **Postgres transaction**, checking `UNIQUE(org_id, client_tx_id)` first! Duplicate = return `already_applied` (HTTP 200 idempotent success).
  - Returns per-event result: `applied` | `already_applied` | `flagged` (e.g. negative stock conflict) | `rejected` (validation error).
- **Step 2 — Pull (`GET /v1/sync/pull?branchId=...&cursor=<last_server_seq>`):**
  - Downloads all server changes with `server_seq > cursor` (price updates, another branch's transfers, updated balances, new users, catalog deltas) in paginated chunks of 500 rows.
  - Updates `last_server_seq` cursor only after local commit succeeds.
- **Initial Download (First Login):**
  - Download the **30,000+ `global_medicines` seed catalog** as one **gzipped static JSON/SQLite snapshot** (`~1.5–2.5 MB` compressed!) from CDN — takes **~2 seconds on 4G** instead of 30,000 slow API calls!

### Conflict Rules (Deterministic & Pharmacy-Safe)
- **Sales / Returns / Payments / Expenses:** Append-only — **never conflict, never drop a sale**.
- **Two offline tills sell the last strip:** Both sales succeed! Balance becomes `-1`, creating a **`reconciliation_flag`** visible to the owner with timestamp/cashier details.
- **Product MRP / name edited on two devices:** **Last-write-wins** by server timestamp, recorded in `audit_logs`.
- **Expired batch block:** Evaluated locally on device clock *(warn if device clock drifts >12h vs last server header `Date`!)*.

---

## 5. Authentication, Security & Subscription Billing

### Auth Architecture
- Login with **BD Phone (`+8801XXXXXXXXX`) or Email + Password** (Argon2id hashing) + optional **SMS OTP** for signup verification & password reset.
- Short-lived **JWT Access Token** (`15 min`) carrying `{ sub, org_id, role, branch_ids }` + rotating **Refresh Token** (`30–90 days` stored hashed in DB so owners can revoke a lost phone remotely!).
- **Offline Login Support:** After first online login, store a local salted verifier (or encrypted unlock PIN for staff) so cashiers can reopen the POS during an internet outage without getting kicked to a login wall.
- **API Hardening:** Rate limiting (`@fastify/rate-limit`), strict Zod validation, Helmet/CORS locked to `*.oshudkhata.com`, parameterized Prisma queries, RBAC middleware checking both `role` and `branch_id` ownership, daily encrypted DB backups.

### Bangladesh Payment Gateway Strategy (Self-Serve!)
> **Important Reality Check:** Local BD cards and MFS wallets require 2FA/OTP by regulation, so silent background auto-debits fail frequently. Design for **Frictionless Assisted Renewal**, NOT fragile silent pulling!

1. **Primary Aggregator (Day 1 Launch):** **SSLCommerz** (widest trust in BD) *or* **aamarPay** — **one integration** unlocks **bKash, Nagad, Rocket, Visa, Mastercard, Amex, DBBL Nexus**.
2. **Phase 1.5 Enhancement:** Add **direct `bKash Tokenized Checkout`** for lower MFS fees & faster repeat 1-tap renewals (since most BD pharmacies pay by bKash!).
3. **Critical Webhook Security:**
   - User selects plan on `oshudkhata.com/billing` → API creates `payment_transactions` row (`initiated`) → redirects to gateway.
   - On callback/IPN webhook, API **calls the gateway's Server-to-Server Validation API** to verify `status === 'VALID'`, `amount_paisa === expected`, and `currency === 'BDT'` before flipping `subscriptions.status = 'active'`!
   - **Idempotent IPN:** Duplicate webhooks safely do nothing.
4. **Trial & Renewal Lifecycle (Automated Daily Job):**
   - Day 0: Instant **`trialing`** (`15 days`, no card needed)
   - Day 10 / 13 / 14 / 15: In-app banner + email/SMS/push with 1-click link to `oshudkhata.com/billing`
   - Day 16–22: **`grace_period`** (7 days: loud banner, billing STILL works so a busy night rush isn't disrupted!)
   - Day 23+: **`read_only`** (can view all sales, *baki* ledger, print past bills, and export Excel/CSV — cannot create new sales until renewed).
5. **Google Play Store Compliance:** The Android app does **not** render direct bKash/Nagad/card subscription checkout flows inside the Play build; renewals happen on the owner's web portal account (`oshudkhata.com/billing`). Verify current Google Play B2B multi-platform billing guidelines before Play submission.
6. **Paperwork to Start NOW (Takes 1–4 Weeks in Parallel With Coding!):**
   - Updated **Trade License**, **TIN Certificate**, **VAT/BIN** (consult CA on threshold), **Business Bank Account**
   - Public pages on `oshudkhata.com`: Pricing in BDT, Terms & Conditions, Privacy Policy, Refund & Cancellation Policy, Digital Service Delivery Policy, Business Address & Phone.

---

## 6. Key Pharmacy Business Logic (`packages/business-logic`)

1. **Multi-Unit Conversion, Pack Modes & Bonus-Pack Costing:**  
   - **3-Tier (`three_tier` — Tablets/Capsules):** `Box → Strip (পাতা) → Piece (পিস)` (e.g. `10×10 = 100 pcs` or MedEx `12×11 = 132 pcs`). `allow_loose_sale` controls whether cashiers can break strips.
   - **2-Tier (`single_tier` — Syrups/Bottles, Creams/Tubes, Vials, Inhalers, Sachets, Cosmetics & Surgicals):** `Box/Carton → Base Sellable Unit (bottle / tube / vial / inhaler / sachet / piece / pack / jar)` with `units_per_strip = 1` (hides strip controls everywhere in forms and POS cart).
   - **Bonus-Pack WAC:** Buy `10 + 1 bonus` boxes (`10 strips/box × 10 tabs/strip`) for `৳1,000` total → `1,100 base units` → unit cost = `90.9 paisa/tab` (`Weighted Average Cost` recalculated atomically!). Sell `5 tabs` = `5 base units`, `2 strips` = `20 base units`, `1 box` = `100 base units`.
   - **Live Duplicate Guard & Quick Stock-In:** Before creating a product, check O(1) local `barcodeMap` + normalized `(brand_name, strength_or_size, dosage_form)` offline in `<2ms` (backed by unique partial indexes in Postgres). Existing matches surface an inline **`+ Add Stock (Quick Stock-In)`** action that appends an immutable `stock_movements` (`PURCHASE_IN` or `OPENING`) row in natural Box/Strip/Base units — never creating duplicate SKUs or overwriting `stock_qty` directly.
2. **FEFO Auto-Selection:**  
   Sorts available batches by `expiry_date ASC` excluding `expiry_date < today`. Splits line items automatically across 2 batches if the earliest batch only has 4 tabs and the customer wants 10!
3. **Hard Expiry Block:**  
   Returns a typed `BATCH_EXPIRED` error on normal checkout; expired batches remain visible only under `মেয়াদোত্তীর্ণ স্টক` for **Supplier Return** or **Write-Off** (audited).
4. **Search-First Lookup + Generic Alternate Brands While Searching:**  
   - **Exact barcode match first:** If the search input matches `org_products.barcode` or `global_medicines.barcode` exactly (e.g., USB/Bluetooth scanner typing digits + `Enter` for sealed OTC, cosmetics, syrups, baby care, or devices), immediately add the matched item to cart.
   - **Typo-tolerant fuzzy search:** Otherwise query `pg_trgm` (server) / normalized local trigram + alias index (offline Dexie / `expo-sqlite`) across `brand_name`, `generic_name`, and `manufacturer` in Bangla & English.
   - **Dedicated alternative-brands section below search:** Every search response returns direct matches plus a separate `alternatives` array of other brands sharing the exact same `generic_name` + `strength` + `dosage_form`, sorted by **in-stock qty DESC** — displayed cleanly below the main search results in Web POS and Android!
5. **Optional Auto-Generated Internal Barcodes (Schema Ready Day 1; Sticker Printing in Phase 2):**  
   If a shop enables auto-generated barcodes for loose/in-house items lacking manufacturer barcodes, generate a collision-free internal **EAN-13 (`200`–`299` in-store restricted prefix)** or **Code-128** SKU (`barcode_source = 'auto_generated'`). Phase 2 adds batch thermal label printing (`38×25mm` / `50×25mm` rolls and A4 sticker sheets with Shop Name, Brand, Strength, MRP, and Expiry).
6. **Blind Shift Cash Close:**  
   Cashier enters counted drawer cash *before* seeing expected cash (`opening_cash + cash_sales + cash_baki_collected - cash_expenses - cash_refunds`); system logs `variance_paisa` for owner transparency.

---

## 7. Phased MVP Roadmap (Recommended Order)

| Phase | Target | Deliverable |
| :--- | :--- | :--- |
| **Phase 0: Foundation** | Week 1 | `pnpm` + Turborepo scaffold, `packages/config` (plans + brand), `ui-tokens`, `i18n` (`bn`/`en`), `shared-types`, `business-logic` + unit tests, Postgres + Prisma migrations, `global_medicines` seed script (30k BD CSV import) |
| **Phase 1: Core API + Sync** | Weeks 2–3 | Fastify auth (JWT + refresh + org/branch scoping), catalog & batch CRUD, purchases w/ bonus-pack WAC, idempotent `/v1/sync/push` & `/v1/sync/pull`, sales/split payments/*baki*/suppliers/shifts, audit logs, OpenAPI docs |
| **Phase 2: Web POS (PWA)** | Weeks 4–6 | Vite + Dexie offline-first counter (**search-first** w/ inline generic alternate brands + exact-match USB/BT barcode scanner auto-add), keyboard shortcuts, FEFO + hard expiry block, 58/80mm Bangla/EN thermal receipt + WhatsApp QR share, Owner Dashboard & Day Book, multi-branch selector & transfer screen |
| **Phase 3: Marketing + Billing** | Week 7 | Next.js `web-marketing` (Bangla-first landing matching approved preview), instant 15-day self-serve signup, SSLCommerz/aamarPay sandbox → live billing portal, trial expiry cron, 4 legal policy pages |
| **Phase 4: Expo Android App** | Weeks 8–10 | Expo SQLite offline **search-first** POS + owner dashboard + *baki* khata + expiry alerts, **optional** `expo-camera` scan icon inside search bar (sealed OTC/cosmetics/syrups; no forced camera permission), Bluetooth 58/80mm thermal printer, EAS internal APK → 3–5 real Dhaka pilot pharmacies → Play Store AAB |
| **Phase 5: Launch & Polish** | Week 11–12 | Real pilot feedback, typo/contrast/Bangla QA, backup restore drill, load testing, SSLCommerz live activation, soft launch! |
| **Phase 2 Backlog (Post-MVP)** | Later | **Auto-generated internal barcodes & custom barcode sticker printing** (`38×25mm` / `50×25mm` thermal rolls + A4 sheets), AI supplier invoice photo-to-PO, direct bKash Tokenized auto-prompt, SMS due-reminder credits, QR customer storefront, morning WhatsApp owner digest, custom Enterprise contracts, **GS1 2D DataMatrix batch/expiry parsing** (when domestic BD packaging adopts it) |

---

## 8. Key Risks & Mitigations

| Risk | Mitigation |
| :--- | :--- |
| **Bangla glyphs break on cheap thermal printers** | Render Bangla receipt section as a **crisp monochrome raster bitmap** (`canvas`/image ESC/POS) when printer lacks built-in Bengali Unicode firmware! Include printer compatibility guide (Xprinter 58/80mm). |
| **Lost offline data if browser clears IndexedDB** | Request `navigator.storage.persist()` on Web POS, show loud reminder if `>24h` unsynced, and recommend **Expo Android App** (true SQLite filesystem) for primary mobile tills. |
| **30,000-medicine dataset licensing / accuracy** | Build from verified public/licensed pharma datasets or DGDA public lists; allow owner edits/overrides per org & batch-level MRP (since BD MRPs update periodically!). |
| **Payment gateway onboarding delay** | Start Trade License / bank / SSLCommerz or aamarPay application during **Week 1** while coding with sandbox keys. |
| **First-time SaaS scope creep** | Strictly enforce Phase 0–5 MVP scope above; defer custom barcode sticker printing, GS1 2D parsing, AI scan, storefront, and SMS marketing until first 25 paying pharmacies! |
