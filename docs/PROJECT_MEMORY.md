# PROJECT_MEMORY.md — Living Handoff & Decision Log

> **Purpose:** Ultra-short cross-session memory so any fresh AI conversation picks up instantly without re-asking or undoing earlier decisions.  
> **Rule:** Keep this file under ~100 lines. Link to specs instead of copying them. Update **Current Phase**, **Completed**, and **Open Decisions** at the end of every phase.

---

## 1. Current State (Last Updated: 2026-12-24)

- **Stage:** **Design & Planning Complete — Ready for Phase 0 (Foundation)**
- **Repo Contents:** Docs & interactive preview only (`AGENTS.md`, `docs/*`). **No `apps/`, `packages/`, `package.json`, or git commits yet.**
- **Next Task:** Execute **Phase 0** from [technical-plan.md](./technical-plan.md) (`pnpm` + Turborepo scaffold, shared packages `config`, `shared-types`, `business-logic` + unit tests, `i18n`, `ui-tokens`, Prisma PostgreSQL schema & migrations, sample BD medicine seed).

---

## 2. Locked Decisions & "Why" (Do Not Undo!)

| Decision | Choice | Why / Gotcha |
| :--- | :--- | :--- |
| **Working Name** | `OshudKhata` / `ওষুধখাতা` | Placeholder only — centralize in `packages/config` & `packages/i18n` for 1-edit rename. |
| **Languages** | **`bn` default**, 100% `en` parity | True for marketing, signup/billing, Web POS, Android & receipts. `বাংলা \| EN` switcher stays in the **main navbar** of every surface. |
| **Bangla Font** | **`Noto Sans Bengali`** | User explicitly replaced `Hind Siliguri`. Keep generous line-height (`1.3–1.4` headings, `1.55–1.65` body). Latin: `Plus Jakarta Sans` + optional `Fraunces`; codes: `JetBrains Mono`. |
| **Colors (Blues Only)** | **Option 1 Gradient:** `#0B7EB5 → #0369A1 → #1E67AF` | Derived from Employo dashboard blues. White text on raw `#29ABE2` fails WCAG (`2.62:1`) — use `#29ABE2` / `#4CC3F0 → #29ABE2` **only** for charts, progress bars, non-text accents, or dark `#0F172B` ink. Dark surfaces `#0F172B`; Warm Paper `#FAF9F7`/`#F2EFE9`; Coral `#C94A38`; Gold-on-dark `#F2C94C`; Sage `#0F7A52`; Ochre `#A16207`; Crimson `#B91C1C`. Never revert to generic green AI templates or neon purple-pink gradients. |
| **Anti-AI Craft** | Plain subtitles, uniform buttons, real logos | **No** pill eyebrow badges, **no** diamonds/dashes/icons, and **no** `০১ —`/`01 —` numbering on section subtitles. Unified button paddings (`13px 24px` / `46px`, `10px 18px` / `40px`, `48dp` Android; no shrinking ghost override). Real official SVG payment logos live in `docs/design-preview/assets/payments/` (pure vector; `mastercard.svg` already has `viewBox` fixed). |
| **CSS Gotcha** | Horizontal scrolling tab bars | Never pair `overflow-x: auto` with `bottom: -1px` on active underlines (triggers vertical scrollbar on Windows). Use `box-shadow: inset 0 -1px 0`, `bottom: 0; left: 0;`, `overflow-y: hidden`. |
| **Pricing & Trial** | `30d` instant card-free trial, `৳0` setup, `৳599/mo`, `৳6,000/yr`, **published Enterprise** | Single source of truth in `packages/config/plans.ts`. **No** `"Custom / Talk to sales"` gating on Enterprise (keep live chat/WhatsApp open). |
| **Payments & Play Store** | Web portal (`SSLCommerz`/`aamarPay` + optional `bKash Tokenized`) | Never put direct digital subscription checkout inside the Google Play Android build. Always verify webhooks server-side. Trial expiry: `trialing → active → grace_period (7d) → read_only` (data/exports never locked). |
| **Stack & DB** | `pnpm` + Turborepo · Next.js · Vite PWA (`Dexie`) · Expo (`expo-sqlite`) · Fastify + Prisma + **PostgreSQL** | Strictly **PostgreSQL** (NOT MongoDB) for ACID double-entry ledgers, FEFO batch integrity & `pg_trgm` typo-tolerant search. Money = `BIGINT` paisa; stock = atomic base units via append-only `stock_movements`; offline idempotency via `(org_id, client_tx_id)`. |
| **Scope Guard** | MVP Phases 0–5 only | Do **not** build Phase 2 backlog (AI invoice scan, SMS campaigns, QR storefront) unless asked. |

---

## 3. Source-of-Truth Files

- [AGENTS.md](../AGENTS.md) — Engineering rules & invariants (auto-loaded by AI IDEs)
- [docs/inspiration.md](./inspiration.md) — 11-site competitor audit + 19 screenshots in `docs/screenshots/`
- [docs/design-guide.md](./design-guide.md) — Full tokens, typography, component specs & QA checklist
- [docs/technical-plan.md](./technical-plan.md) — Monorepo layout, SQL schema, sync engine, BD billing & roadmap
- [docs/design-preview/index.html](./design-preview/index.html) — Approved 4-surface interactive prototype (`JS OK`, `173/173` i18n keys, `6/6` SVG logos)
- [docs/start-build-prompt.md](./start-build-prompt.md) — Copy-paste prompt for fresh sessions

---

## 4. Open Owner Decisions (Non-Blocking for Phase 0)

- [ ] Final product name & `.com` / `.com.bd` domain (replace `OshudKhata / ওষুধখাতা` in `packages/config` & `packages/i18n`)
- [ ] Confirm suggested Enterprise pricing (`৳1,499/mo` or `৳15,000/yr` up to 3 branches; `+৳400/extra branch`)
- [ ] Real contact phone, WhatsApp number, support email, and Dhaka office address
- [ ] Source/license for the real 30,000+ Bangladeshi medicine CSV catalog (use a clean sample seed in Phase 0)
- [ ] Begin BD merchant paperwork in parallel: Trade License, TIN, VAT/BIN, Business Bank Account, SSLCommerz/aamarPay application
