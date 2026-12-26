# AGENTS.md — Repository & Engineering Guide

> **Working Codename:** `OshudKhata` / `ওষুধখাতা` (placeholder brand name — **centralize brand strings in `packages/i18n` & `packages/config`** so renaming takes one edit).  
> **Product:** Offline-first, Bangla-first SaaS ePOS for Bangladeshi small-to-medium pharmacies (Web POS + Android Expo App + Marketing/Billing Site + Multi-Branch Enterprise).

Read these documents before making architecture, UI, or product changes:
1. [docs/PROJECT_MEMORY.md](./docs/PROJECT_MEMORY.md) — Living handoff, current phase & locked decisions (update after each phase!)
2. [docs/inspiration.md](./docs/inspiration.md) — Competitor audit, screenshots & positioning wedge
3. [docs/design-guide.md](./docs/design-guide.md) — Design tokens, Bangla/English typography, components & screen specs
4. [docs/technical-plan.md](./docs/technical-plan.md) — Monorepo, PostgreSQL schema, offline sync engine, BD billing & roadmap
5. [docs/design-preview/index.html](./docs/design-preview/index.html) — Approved interactive UI reference (4 surfaces)

---

## 1. Non-Negotiable Product Decisions

- **Languages:** **Bangla (`bn`) is the PRIMARY/DEFAULT language** everywhere — marketing site, signup/billing portal, Web POS, Android app, receipts, emails, and error messages. **English (`en`)** must have 100% parity via one shared dictionary in `packages/i18n`. Never hardcode user-facing copy inside JSX/TSX components.
- **Pricing & Trial (single source of truth in `packages/config/plans.ts`):**
  - **Free Trial:** **15 days**, instant self-serve activation, **no credit card required**, **৳0 setup/installation fee**.
  - **Monthly (Single Branch):** **৳599 / month** — unlimited medicines, invoices & customers.
  - **Yearly (Single Branch):** **৳6,000 / year** *(effective ৳500/mo; saves ৳1,188 vs ৳7,188 / ~2 months free)*.
  - **Enterprise (Multi-Branch, Single Account):** Transparent published plan — **do NOT gate behind "Custom / Talk to sales" forms**. Default config: `৳1,499/mo` or `৳15,000/yr` (up to 3 branches; editable in one config constant). Keep **WhatsApp / live chat** clearly accessible for questions.
- **Payments:** Self-serve **bKash, Nagad, Rocket & Cards** handled on the **web billing portal** (`apps/web-marketing`), **never** as direct digital checkout inside the Google Play Android app (to avoid Play billing policy issues and 15–30% fees).
- **Trial Expiry Safety:** Never hard-lock a pharmacy out of its own data. Lifecycle: `trialing` (15d) → `active` → `grace_period` (7d) → `read_only` (viewing *baki* ledger & CSV/Excel exports always remain enabled).

---

## 2. Monorepo Structure & Tech Stack

Use **one `pnpm` + Turborepo monorepo** with strict TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`):

```text
pharma-epos/
├── apps/
│   ├── web-marketing/    # Next.js (App Router) — SEO landing, pricing, auth, billing portal
│   ├── web-pos/          # React + Vite PWA — Offline-first counter ePOS (IndexedDB/Dexie)
│   ├── mobile-android/   # Expo (React Native) — Android POS & Owner App (expo-sqlite)
│   └── api/              # Node.js + Fastify + TypeScript + Prisma + PostgreSQL + Zod
├── packages/
│   ├── config/           # Brand name, pricing constants, feature flags, payment labels
│   ├── shared-types/     # Zod schemas & TS DTOs (Medicine, Batch, Sale, SyncEvent, Tenant)
│   ├── business-logic/   # Pure tested math: FEFO picker, strip/box/bonus cost, baki, VAT
│   ├── i18n/             # Shared bn (default) & en message catalogs + digit formatter
│   └── ui-tokens/        # Semantic colors, spacing, radius, typography (Web CSS + RN)
├── docs/                 # Research, guides, preview HTML, prompts
├── AGENTS.md             # ← This file
├── pnpm-workspace.yaml
└── turbo.json
```

### Key Tech Rules
- **Database:** **PostgreSQL** (strict ACID for double-entry cash/MFS/baki ledgers, stock movements, and batch FEFO). Use `pg_trgm` for typo-tolerant medicine search. **Do NOT introduce MongoDB.**
- **Money & Quantities:** Store money as **`BIGINT` paisa** (1 BDT = 100 paisa) or `NUMERIC(14,2)` — **never JS floating point** for persisted totals or ledger math. Store stock quantities in **base atomic units** (e.g., individual tablets/pieces/ml) plus pack metadata (`unitsPerStrip`, `stripsPerBox`).
- **Multi-Tenancy:** **Every** business table MUST include `org_id` and (where scoped) `branch_id` from day 1 — even for single-branch shops — and every query MUST filter by `org_id` from the authenticated session token (never trust `org_id` from request bodies).
- **API Contracts:** Define all request/response payloads with Zod in `packages/shared-types`. Emit OpenAPI JSON from Fastify so endpoints stay documented and typed.

---

## 3. Offline-First & Pharmacy Safety Invariants

1. **Local-First Writes:** Both `web-pos` (Dexie/IndexedDB) and `mobile-android` (`expo-sqlite`) write every sale, return, expense, and *baki* collection to the local DB **first**, in the same transaction as an outbox `sync_queue` row containing a UUIDv4 **`client_tx_id`** (idempotency key).
2. **Idempotent Server Ingestion:** `POST /v1/sync/push` MUST deduplicate by `(org_id, client_tx_id)`. Replaying the same batch 5 times MUST produce **exactly one** sale and **one** set of stock movements.
3. **Append-Only Inventory Ledger:** Never mutate `stock_qty = 50` from an offline client. Always emit `stock_movements` (`PURCHASE_IN`, `SALE_OUT`, `RETURN_IN`, `TRANSFER_OUT`, `TRANSFER_IN`, `EXPIRED_WRITEOFF`, `ADJUSTMENT`). Concurrent offline sales resolve cleanly; temporary negative stock triggers an owner reconciliation flag instead of crashing the till.
4. **Hard Expiry Block & FEFO:** Automatically suggest/deduct the **earliest-expiring valid batch** (First-Expired, First-Out). **Block** expired batches from normal checkout (`batch.expiryDate < today`) unless an owner/manager performs an explicit audited write-off or supplier return.
5. **Search-First, Barcode-Optional Counter UX:** Because domestic Bangladeshi strips rarely carry scannable barcodes, **fast typo-tolerant brand + generic search** (`bn`/`en`, `F2`, with **inline generic-based alternate brand suggestions**) MUST be the primary checkout path on Web and Android. Keep nullable `barcode` columns, exact-match USB/Bluetooth scanner-as-keyboard auto-add in MVP, and **optional** Android camera scan (`expo-camera` icon inside search bar, never blocking permissions). Auto-generated internal barcodes + custom barcode sticker printing belong to Phase 2 (keep schema ready).
6. **Sync Visibility:** Every POS screen (Web & Android) MUST keep the persistent **Sync Status Pill** visible (`online_synced`, `offline_queued`, `syncing`, `conflict`).

---

## 4. UI / Design & Code Quality Conventions

- **Colors:** Use semantic tokens from `packages/ui-tokens` — Employo Sky-to-Cobalt Gradient (`linear-gradient(135deg, #0B7EB5 0%, #0369A1 55%, #1E67AF 100%)` on primary buttons/CTAs with white text, AA+ contrast; `#0B7EB5` primary, `#0369A1` ocean pressed/info, `#1E67AF` cobalt, `#0F172B` deep slate-navy dark surfaces, `#E5F5FF` ice-blue active tint, `#F7F9FB` pale sky surface wash), lighter **Sky-Cyan Charts** (`#4CC3F0 → #29ABE2` for chart/progress bars with matched legend swatches), Warm Paper (`#FAF9F7`), Editorial Terracotta (`#C94A38`), Soft Gold-on-Dark (`#F2C94C`), Valid Sage (`#0F7A52`), Near-Expiry Ochre (`#A16207`), Expired/Due Crimson (`#B91C1C`). No generic forest-green AI templates, no tacky neon purple-pink gradients, and no clashing multi-color cards.
- **Typography:** Load **`Noto Sans Bengali`** (Bangla primary) + **`Plus Jakarta Sans`** (Latin UI) + **`Fraunces`** (optional editorial Latin display accent) + **`JetBrains Mono`** (batch codes/IDs/SKUs). Always apply `tabular-nums` on prices (`৳`), counts, and ledgers.
- **Human-Crafted UI Rule (Avoid AI Clichés):** Plain, clean section subtitles only — **no** pill-shaped eyebrow badges, **no** icons/diamonds/dashes, and **no** numbering prefixes (`০১ —`, `01 —`). Keep the `বাংলা | EN` switcher inside the **main navbar** of every surface. Use uniform button paddings (`13px 24px` / `46px` standard, `10px 18px` / `40px` compact, `48dp` Android touch; no shrinking ghost overrides). Reserve tonal corner arcs for 1–2 large callout cards only. Avoid card-inside-card soup; use hairline rules, subtle paper texture, smooth `IntersectionObserver` reveals (with visible fallback), and `prefers-reduced-motion`-safe parallax.
- **Accessibility & Touch:** WCAG AA contrast (`>= 4.5:1`). No emojis as structural UI icons (use Phosphor or Lucide vector icons). Android touch targets `>= 48dp`. Keyboard shortcuts on Web POS (`F2` search, `F4` unit cycle, `F8` *baki*, `F9` payment).
- **Zero-Defect Copy Rule:** Keep `bn` and `en` pricing, trial duration (`15 days` / `১৫ দিন`), and feature claims strictly synchronized via `packages/config/plans.ts`. No dead `#` legal links. No fake customer counts or testimonials.
- **Secrets & Compliance:** Never commit `.env`, API keys, bKash/Nagad/SSLCommerz secrets, or real patient prescriptions. Always validate payment webhooks server-side via gateway verification API + signature check — never mark a subscription `active` from a client redirect URL alone.

---

## 5. Verification Before Finishing Any Task

- Run `pnpm typecheck`, `pnpm lint`, and `pnpm test` (specifically unit tests for `packages/business-logic` covering FEFO, bonus-pack unit math, split payments, and sync idempotency).
- Verify both **`bn` (default)** and **`en`** UI views render with zero overflow, missing keys, or clipped Bangla glyphs.
- Verify offline flows explicitly: simulate offline sale → reload → confirm persistence → reconnect → confirm idempotent sync once.
- When changing pricing, auth, or payment code, confirm `packages/config/plans.ts` is the only source of truth and webhooks remain verified server-side.
- Commit small, focused changes. Do not add unrequested Phase 2 features (custom barcode sticker printing, auto-generated barcode label sheets, GS1 2D DataMatrix batch parsing, AI invoice scan, SMS marketing, QR storefront) during MVP implementation unless explicitly instructed.
