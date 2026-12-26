# Pharma ePOS Bangladesh — Competitive Research, Section Inspiration & SaaS Architecture Guide

> **Status:** Research & Inspiration Phase (pre-design guide)  
> **Research Date:** December 20, 2026  
> **Scope:** Read-only audit of all **9 provided competitors** (Bangladeshi & international) + **2 global POS benchmarks** (`Loyverse`, `Square POS`) + **additional market/regulatory context** (`Mediasoft RetailPharma`, `SoftHubd`, `Marg ERP`, `RetailGraph`, `Odoo POS`, DGDA Model Pharmacy, and Bangladesh payment gateways).  
> **Screenshots:** All 19 verified desktop captures live in [`./screenshots/`](./screenshots/).

---

## 1. Executive Summary & Your Winning Wedge

Across all 9 competitors inspected, **not a single one** combines all five things Bangladeshi small-to-medium pharmacy owners want most:

1. **Instant, card-free 15-day free trial** (self-serve, no waiting on a phone call or Super Admin approval — longer than MediPOS/PharmaHisab/AT Pharma's 7d and POSify Rx's 10d!)
2. **Simple self-serve bKash, Nagad & Card billing** with **৳0 signup/installation fee**
3. **Transparent, unlimited single-branch pricing** (**৳599/month** or **৳6,000/year** — effectively **৳500/month**, saving **৳1,188/year**, ~2 months free!)
4. **True offline-first billing with automatic cloud sync** (critical during broadband drops & load-shedding)
5. **Native Android app + Web POS + Single-account Multi-Branch Enterprise**

### Where Every Competitor Falls Short

| Competitor | Region | Trial | Signup Fee | Entry Monthly | Yearly Option | Offline Mode | Android App | Self-Serve bKash/Nagad/Card | Multi-Branch | EN/বাংলা Switcher |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[MediPOS](https://medipos.app/)** | BD | 7 days | **৳5,000–৳18,000** | ৳500 (mobile) / ৳1,000 (PC) | None (1st yr free promo w/ ৳18k fee) | Yes (sync button) | Yes (Google Play) | No (click-to-call only) | Yes (reports) | No (EN only) |
| **[PharmaHisab](https://pharmahisab.com/)** | BD | 7 days | ৳0 | ৳700 *(caps invoice?)* | ৳7,000/yr | Yes (local + sync) | Yes (Google Play) | Yes (bKash/Nagad/Rocket/card) | **No** | In-app only *(site EN+mix)* |
| **[POSify Rx](https://posifyrx.com/)** | BD | 10 days *(conflicts w/ 30d copy)* | ৳0 | ৳799 *(FAQ says ৳899)* | None | Yes (local-first) | Mentioned in schema only | **Not shown** | Yes (Pro/Ent) | Yes (`EN / বাং`) |
| **[MitiMed](https://mitimed.com/)** | BD | **No auto trial** (7d manual) | ৳0 | ৳499 *(1,000 SKU cap!)* | ৳4,790/yr (1,000 SKUs) | **No (internet required)** | **No (browser only)** | Manual TxnID (no cards yet) | Yes (Business+) | Yes (`EN / বাংলা`) |
| **[MediPharma24](https://medipharma24.com/)** | BD | 30 days *(WhatsApp-gated)* | ৳0 | ৳500 *(1,500 invoice cap)* / ৳1,000 | None | **No (cloud only)** | Owner mobile app | **Not shown** | Yes (per shop) | Yes (`বাংলা / EN`) |
| **[AT Pharma](https://altamampharma.com/)** | BD/KSA | 7 days | ৳0 | ৳1,000 *(1,000 SKU typo)* | ৳10,000/yr | Pro tier only | Branded customer app | **Not shown** | Yes (2–∞) | No (EN only) |
| **[Riser POS](https://riserpos.com/pharmacy.html)** | BD | **No trial** | **৳5,000+** | ৳1,000 *(200 SKU cap!)* / ৳2,000 | None | Yes | Yes | No (offline invoice) | Yes (Pro) | Broken pill (EN only) |
| **[PioneerRx](https://www.pioneerrx.com/)** | US | Hidden | Quote | Hidden (404 `/pricing`) | Hidden | No (cloud) | Tablet/mobile add-ons | US only (Heartland/Apple Pay) | Yes | No |
| **[PrimeRx](https://www.primerx.io/)** | US | Hidden | Quote | Hidden | Hidden | No (cloud) | Yes (Android POS) | US only (Worldpay) | Yes | No |
| **[Loyverse](https://loyverse.com/)** *(Benchmark)* | Global | Free core / 14d add-ons | $0 | Free core ($5–$25 add-ons) | Yes (*"Save 2 months"*) | **Yes (strong)** | **Yes (Play + App Store)** | Global | Yes (Free) | Multi-lang |
| **[Square POS](https://squareup.com/us/en/point-of-sale)** *(Benchmark)* | Global | **30-day trial** on Plus/Premium | $0 | $0 / $49 / $149 | N/A | Limited (24h cap) | Yes | Global | Yes | Multi-lang |
| **YOUR PRODUCT** | **BD** | **15 days, instant, no card** | **৳0** | **৳599 (unlimited!)** | **৳6,000/yr (save ৳1,188)** | **Yes (offline-first + auto-sync)** | **Yes (Android + Web)** | **Yes (bKash, Nagad, Cards)** | **Enterprise (1 account)** | **Yes (`বাংলা / EN`)** |

> **Pricing Sweet Spot Insight:**  
> - **৳599/mo** undercuts PharmaHisab (৳700), POSify Rx (৳799), AT Pharma (৳1,000), Riser POS (৳1,000–৳2,000), and MediPharma24's unlimited tier (৳1,000) — while offering **unlimited invoices + unlimited SKUs + offline + Android**.  
> - **৳6,000/yr** = **৳500/mo effective**, matching MitiMed & MediPharma24's cheapest *capped* plans while removing every cap and saving **৳1,188 (16.5% / ~2 months free)** vs monthly billing.

---

## 2. Section-by-Section Visual Inspiration & Design Suggestions

Each section below pairs curated screenshots from our crawl with **what to steal**, **what to avoid**, and **exact suggestions for our app**.

---

### A. Hero Section (Above the Fold)

The hero must answer **four questions in 3 seconds** for a busy Bangladeshi pharmacy owner: *What is it? Does it work offline & on Android? Is it really in Bangla + Taka? Can I try it free right now with no card?*

#### 1. Local Storytelling Benchmark — `MediPharma24` (`medipharma24.com`)
![MediPharma24 Hero](./screenshots/medipharma24-hero.png)
- **Why it works:** The single smartest hero graphic in the entire Bangladeshi market. Instead of a generic dashboard screenshot, it shows **one real transaction (`০০০১৬৭`)** flowing simultaneously into the **thermal receipt** (bKash + বাকি), the **Day Book** (balanced Debit/Credit), and the **Customer Baki card** (`নুসরাত জাহান ৳৮৯.০০`). Bangla-first headline is ultra-readable.
- **What to improve:** Still lacks an Android phone/tablet frame and an offline indicator.

#### 2. Editorial SaaS Polish Benchmark — `POSify Rx` (`posifyrx.com`)
![POSify Rx Hero](./screenshots/posifyrx-hero.png)
- **Why it works:** Warm cream-to-sage background + deep forest green (`#0E3328`) + editorial serif display headline (`Noto Serif` / `Hind Siliguri` for Bangla) feels **premium and calm**, immediately standing out from cheap blue corporate templates. Top utility bar + working `EN / বাং` toggle + crisp dual CTAs (`Start free trial →` + `See live demo`). Realistic BD medicines (`Napa Extra`, `Seclo 20mg`, `Fexo 120mg`).
- **What to improve:** Keep the mockup straight or subtly angled without hiding text under floating alert cards on smaller screens.

#### 3. Local Dual-Device Hero — `PharmaHisab` (`pharmahisab.com`)
![PharmaHisab Hero](./screenshots/pharmahisab-hero.png)
- **Why it works:** Combines Bangla H1 + concise English subtitle, **desktop browser + overlapping phone POS** (`Cash / bKash / Nagad` pills right inside the phone!), **Google Play badge**, and 3 micro-trust bullets (`No card needed · Works offline · Thermal receipt printing`).
- **What to improve:** Avoid placing the floating green WhatsApp bubble over content/footer edges; give the site a real `EN / বাংলা` toggle instead of mixing both languages on the same canvas.

#### 4. Global Hardware Simplicity — `Loyverse` (`loyverse.com`)
![Loyverse Hero](./screenshots/loyverse-hero.png)
- **Why it works:** Soft mint canvas, effortless typography, crisp orange-red primary CTA reserved *exclusively* for conversion, and a single isolated countertop visual (tablet POS + printer/drawer base + barcode scanner + payment reader). A shopkeeper instantly recognizes their own counter.

#### 5. Global Editorial Warmth — `Square POS` (`squareup.com/us/en/point-of-sale`)
![Square POS Hero](./screenshots/square-hero.png)
- **Why it works:** Proves POS software doesn't have to look sterile. A tactile collage with a real merchant smiling, a printed itemized receipt, and crisp split typography creates instant human warmth and brand memorability.
- **Adaptation idea:** In a future brand photoshoot, a smiling Bangladeshi pharmacist holding a smartphone/tablet next to a 58/80mm thermal medicine receipt + strip boxes would completely crush every vector-only competitor!

#### 6. Clinical Restraint — `MitiMed` (`mitimed.com`)
![MitiMed Hero](./screenshots/mitimed-hero.png)
- **Why it works:** Calm medical-teal aesthetic, crystal-clear `EN | বাংলা` toggle, honest framed product screenshot of an actual Inventory batch/expiry table.

#### 7. Hero Weaknesses to Avoid — `MediPOS`, `AT Pharma`, `Riser POS`, `PioneerRx`, `PrimeRx`
````markdown
Quick visual scan of what NOT to copy in our Hero:
````
| MediPOS | AT Pharma | Riser POS |
| :---: | :---: | :---: |
| ![MediPOS Hero](./screenshots/medipos-hero.png) | ![AT Pharma Hero](./screenshots/altamampharma-hero.png) | ![Riser POS Hero](./screenshots/riserpos-hero.png) |

| PioneerRx | PrimeRx |
| :---: | :---: |
| ![PioneerRx Hero](./screenshots/pioneerrx-hero.png) | ![PrimeRx Hero](./screenshots/primerx-hero.png) |

- **Avoid (MediPOS):** Missing primary CTA inside the hero block itself; clashing 4-color feature cards; typo `"pharmary"`; floating Messenger/WhatsApp icons covering right-edge cards.
- **Avoid (AT Pharma):** Mixed regional identity (BDT + Uttara + Saudi `SAR`/`Mada` + `+966`); suspicious unverified `"1 million happy customers"` pill badge that hurts credibility in BD.
- **Avoid (Riser POS):** Wall of dense SEO paragraphs above the fold pushing CTAs down; restaurant template leftovers (`"orders at the table"`).
- **Avoid (PioneerRx):** Dark neon-rocket `"PROFIT BOOSTER"` cliché feels dated and disconnected from running a neighborhood medicine shop; typos (`"convenince"`, `"softare"`).
- **Avoid (PrimeRx):** Double-stacked header with 4 loud pill buttons + giant blank dark iframe rectangle when video fails to load; zero pricing transparency.

#### ✅ **Our Hero Recommendation**
Combine **MediPharma24's transaction storytelling** + **POSify Rx's calm forest-emerald/warm-ivory craft** + **PharmaHisab's Web + Android dual-device proof**:
- **Top bar (single slim row, clean):** Logo · `Features` · `Offline & Sync` · `Pricing` · `FAQ` · **`বাংলা | EN`** toggle · `Log in` · **`Start 15-day free trial`**
- **Headline (Bangla default or matched toggle):**
  - EN: *"Sell faster, even offline. Built for Bangladeshi pharmacies."*
  - BN: *"ইন্টারনেট না থাকলেও বিক্রি চলবে। বাংলাদেশের ফার্মেসির জন্য তৈরি।"*
- **Subhead:** Billing, FEFO batch & expiry, customer *baki*, supplier ledger, bKash/Nagad tracking & multi-branch sync — on Web and Android.
- **CTAs:** Solid **`Start 15-day free trial →`** (no credit card needed) + outlined **`Try live demo`** (sandbox pharmacy, zero signup) + compact `Get it on Google Play` badge.
- **Trust micro-strip:** `✓ 15 days free · No card` · `✓ Works offline` · `✓ ৳0 setup fee` · `✓ bKash / Nagad / Card`
- **Right visual:** Split **Desktop POS + overlapping Android Phone** showing a **live-style offline/online status badge** (`● Synced · 24ms` switching via micro-animation to `◐ Offline · Saved locally → 3 pending`), a thermal receipt (`Napa Extra + Seclo 20mg`), and `Cash / bKash / Nagad / বাকি` buttons!

---

### B. Android App & Offline-First Showcase Section

Since **offline-first + Android** is one of your strongest differentiators (MitiMed, MediPharma24, PioneerRx, and PrimeRx all fail here!), give it its own **signature spotlight section** instead of hiding it as one bullet card.

#### Reference — `PharmaHisab` Android Section
![PharmaHisab Android Section](./screenshots/pharmahisab-android.png)
- **Why it works:** Deep teal showcase card with strong contrast, crisp phone frame speaking real Bangla (`শুভ সন্ধ্যা, রহিম ভাই`, `আজকের বিক্রি ৳১৮,৪৫০`, `বাকি`, `কম স্টক ৫টি`, `মেয়াদ ৩টি ব্যাচ`, `+ নতুন বিক্রি`), paired with 4 bullet outcomes (`Camera barcode scan`, `Bluetooth thermal printing`, `Low-stock & expiry alerts`, `Day close & cash count`) + Google Play badge.

#### ✅ **Our Android + Offline Section Suggestion**
Build a **two-part interactive showcase**:
1. **The "Internet Drop Simulator" (Unique!):** A tiny interactive toggle right inside the section (`Online` ↔ `Simulate Internet Cut`). When toggled offline, the demo phone/POS card smoothly switches badge to **`Offline Mode — 100% Working`**, lets a visitor see a mock Napa sale get saved locally (`Queued: #INV-4092`), and flipping back online animates **`Synced in 0.8s ✓`**. Nobody in Bangladesh does this!
2. **Android Capabilities Card:** Show **Android phone + tablet** (for small counter tablets) highlighting:
   - **Search-first fast lookup** (brand + generic + typos + inline alternate brands) + **optional phone camera scan** for sealed OTC/cosmetics/syrups (no scanner hardware needed!)
   - 58mm / 80mm Bluetooth thermal Bangla receipt printing
   - Owner live dashboard from anywhere (sales, cash, bKash, Nagad, *baki*, low-stock, expiry)
   - Push notifications (morning expiry digest, void/discount alerts, offline sync complete)
   - **Small-shop friendly:** Runs smoothly on budget 3–4 GB RAM Android phones!

---

### C. Multi-Branch Enterprise Section (Single Account)

Since **Enterprise (multi-branch under a single account)** is one of your core packages — and **PharmaHisab doesn't even support multi-branch!** — make this visual and exciting.

#### Reference — `AT Pharma` Multi-Branch Interactive Tabs
![AT Pharma Multi-Branch Section](./screenshots/altamampharma-multibranch.png)
- **Why it works:** Left vertical tab selector (7 clear tasks: *Separate Branch Inventory*, *Branch-wise Sales Reports*, *Central Product Management*, *Employee Access Control*, *Stock Transfer Between Branches*, *Consolidated Business Analytics*, *Branch Performance Comparison*) drives a single clean dashboard card showing real Dhaka branches (**Uttara, Dhanmondi, Mirpur, Banani**), a central **`STOCK HUB`** node diagram (`4 online`), and an **`Active Stock Transfer · In transit`** bar!

#### ✅ **Our Enterprise Multi-Branch Section Suggestion**
Adapt this vertical-tab + hub-diagram pattern with **offline-aware branch status**:
- Hub node: **`One Owner Account`** connecting `Branch 1 (Mirpur · ● Synced)`, `Branch 2 (Dhanmondi · ● Synced)`, `Branch 3 (Uttara · ◐ Offline, 6 queued)`, `Central Warehouse`.
- Keep tabs tight (**5 crisp tabs**, borrowing Square's progressive disclosure restraint):
  1. `Consolidated Dashboard` (today's sales across all branches)
  2. `Branch Stock Transfer` (approve → in-transit → received, batch/expiry preserved!)
  3. `Central Price & Catalog` (update MRP once, syncs everywhere)
  4. `Staff Roles & Audit Log` (Owner, Branch Manager, Pharmacist, Cashier)
  5. `Branch P&L Comparison` (spot which branch has dead/expiring stock)
- Clear CTA: **`Talk to us for Enterprise`** (WhatsApp / phone + short callback form).

---

### D. Pricing & Trial Framing Section

This is where you **decisively beat the market** visually and commercially. Look at the contrast across competitors:

#### 1. Best Emotional Trial Framing — `MediPharma24` (`medipharma24.com/en/pricing/`)
![MediPharma24 Pricing Cash Memo](./screenshots/medipharma24-pricing.png)
- **Why it works:** Turning the free trial into a **Bangladeshi "CASH MEMO"** with a tilted red **`First 15 days free`** rubber stamp, every feature row priced at **`৳0`**, and bold total **`Due today: ৳0`** is **unforgettable and culturally native**. Shopkeepers immediately trust it because it looks like a receipt they hand customers every day.

#### 2. Best 3-Card Visual Hierarchy — `POSify Rx` (`posifyrx.com/#pricing`)
![POSify Rx Pricing](./screenshots/posifyrx-pricing.png)
- **Why it works:** High-contrast middle featured card (deep forest green with warm gold CTA + sand pill badge) flanked by clean white cards. Super easy to scan.
- **What to avoid:** **No annual toggle**, and text contradictions (`৳799` on card vs `৳899` in FAQ; `10 days` vs `30 days`!).

#### 3. Clean Billing Cycle Toggle — `MitiMed` (`mitimed.com/pricing`)
![MitiMed Pricing](./screenshots/mitimed-pricing.png)
- **Why it works:** Crisp segmented toggle (`Monthly | 6 months | 12 months | 24 months`) with exact math (`= ৳399/month · save ৳1,198`). Tabular Taka numerals align beautifully.
- **What to avoid:** Too many options (4 plans × 4 cycles = 16 mental calculations!), restrictive `1,000 products` cap on Starter, `"1 users"` typo, and manual-only payment note.

#### 4. Best Minimal List Pattern — `Loyverse` (`loyverse.com/pricing`)
![Loyverse Pricing](./screenshots/loyverse-pricing.png)
- **Why it works:** One clean card with hairline dividers, icon + title + 1-line summary, right-aligned price. Zero comparison-table fatigue. Also uses a brilliant **`Save 2 months`** pill on its Annual toggle!

#### 5. Pricing Anti-Patterns to Avoid — `MediPOS` & `PharmaHisab`
| MediPOS (High Hidden Setup Fee + Call-Only) | PharmaHisab (Broken Blank Card + Orphan Row) |
| :---: | :---: |
| ![MediPOS Pricing](./screenshots/medipos-pricing.png) | ![PharmaHisab Pricing](./screenshots/pharmahisab-pricing.png) |

- **Avoid (MediPOS):** Shock **৳18,000 / ৳5,000 signup charges**, confusing `"Tk 1,000/mo (1st year free)"` phrasing, and zero online checkout (only `tel:` buttons!).
- **Avoid (PharmaHisab):** Shipping a completely **blank "Two Month package" card** labeled `/month` instead of `/2 months`, orphaned 5th card (`Lifetime`) wrapping onto row 2, and inconsistent comparison checkmarks.

#### ✅ **Our Recommended Pricing Layout (2 Clean Cards + Enterprise + Cash Memo Trial Strip)**
Use **zero confusion** — literally **3 side-by-side cards** (matching your exact packages!) + a compact **Cash Memo Trial Callout** above or beside them, and **explicit bKash / Nagad / Visa / Mastercard badges** right beneath the CTA:

- **Top Pill Strip (Cash Memo Style):**  
  `First 15 days = ৳0` stamped receipt summary: *All single-branch features · Unlimited medicines & invoices · Web + Android · Offline sync · ৳0 setup fee · No card needed.*
- **Card 1 — Monthly (Single Branch):**  
  **`৳599`** `/ month` · *Cancel or pause anytime*  
  - 1 Branch · Unlimited invoices, medicines & customers  
  - Offline-first Web + Android app (auto-sync)  
  - 30,000+ preloaded BD medicines + batch/FEFO expiry  
  - Customer *baki*, supplier ledger & bKash/Nagad reconciliation  
  - Thermal receipt (58/80mm Bangla/EN) + WhatsApp QR share  
  - Staff roles, shift cash close & daily backups  
  - CTA: **`Start 15-day free trial`**
- **Card 2 — Yearly (Single Branch) — ★ Highlighted Dark Forest-Emerald Card (`BEST VALUE · Save ~2 Months`):**  
  **`৳6,000`** `/ year` *(strikethrough `৳7,188`)*  
  *`= ৳500/month effective · Save ৳1,188 (16.5% off)`*  
  - Everything in Monthly — zero limits, zero setup fees  
  - Priority WhatsApp & phone onboarding support  
  - Free initial Excel/stock migration assistance  
  - Locked-in rate for 12 months  
  - CTA (warm amber/gold button): **`Start 15-day free trial`**
- **Card 3 — Enterprise (Multi-Branch · Single Account):**  
  **`Custom`** *(e.g. "Multiple branches under one login" — decide later whether to publish a starting anchor like `From ৳1,499/mo for 3 branches`)*  
  - Manage 2 to 50+ branches from one owner account  
  - Consolidated dashboard, branch P&L & offline branch monitoring  
  - Inter-branch stock transfer (batch & expiry preserved)  
  - Central catalog, MRP updates & custom permissions/audit log  
  - Dedicated setup & SLA support  
  - CTA: **`Talk to sales`** (WhatsApp + short callback form)
- **Payment Trust Row (directly below the 3 cards):**  
  `"Pay easily when your 15-day trial ends —"` **`[bKash]` `[Nagad]` `[Rocket]` `[Visa]` `[Mastercard]` `[Amex / DBBL Nexus]`** · *No auto-debit surprise. Instant activation. VAT invoice downloadable.*

*(Note: Verify every single price & trial number identically across Bangla, English, FAQ, checkout, and dashboard — avoid the POSify Rx mismatch!)*

---

## 3. Unique Feature Ideas to Stand Out Beyond Price

From our deep research across Bangladeshi & global leaders (`MediPharma24`, `Marg ERP`, `RetailGraph`, `DGDA Model Pharmacy`, `Loyverse`, `Square`, `Odoo`), here are the **highest-impact differentiators** worth considering for our Design Guide:

1. **Always-Visible Sync & Connectivity Pill (Offline Trust UI):**  
   In both Web POS and Android, show a calm persistent pill: `● Online · Synced` (green), `◐ Offline · 12 bills queued` (amber), `↻ Syncing 12…` (teal), `⚠ 1 conflict` (red, rare). Never leave the cashier wondering *"Did that sale save?"*
2. **Search-First, Barcode-Optional Hybrid Counter (BD Reality × Speed):**  
   Inner Bangladeshi blister strips rarely carry scannable barcodes (and *Drugs and Cosmetics Act 2023* has no blanket domestic GS1 serialization mandate yet). So make **typo-tolerant brand/generic search** (`F2`, `F4` unit cycle, `F8` *baki*, `F9` split pay, `Enter` print) the **#1 workflow**, keep **exact-match USB/BT scanner-as-keyboard auto-add** for sealed OTC/cosmetics/syrups, and keep **Android camera scan** as a small optional icon inside the search bar. Auto-generated internal barcodes + custom barcode sticker printing (`38×25mm` / `50×25mm` rolls or A4) are planned for Phase 2.
3. **"Start Selling in 10 Minutes" (30,000+ Preloaded BD Medicine DB + Gradual Stock Count):**  
   Inspired by MediPharma24 & DGDA Model Pharmacy specs: let shops start billing immediately on day 1 with preloaded brand/generic/strength/company/MRP data, and enter opening shelf counts gradually over their first week instead of forcing 3 days of Excel pain.
4. **Smart Generic / Alternate Brand Finder Right Inside POS Search:**  
   Show **same-generic alternate brands** inline *while searching* (subtle when in stock, highlighted when out of stock — e.g. `Seclo 20mg` ↔ `Losectil 20mg`, `Napa Extend` → `Ace XR`) with live shelf stock and margin.
5. **Hard Expiry Block + FEFO Auto-Pick + DGDA Model Pharmacy Compliance Ready:**  
   Automatically pick the earliest-expiring batch (First-Expired, First-Out), amber-badge batches expiring in ≤60 days, and **hard-block expired batches** from being sold (with audit-logged owner override if ever needed for return/write-off).
6. **True Cash / bKash / Nagad / Card / *Baki* Drawer Reconciliation:**  
   Split payments on one bill (e.g., ৳500 cash + ৳200 bKash + ৳89 *baki*), store optional bKash/Nagad TxnID, and offer **blind shift close** so owners catch discrepancies instantly.
7. **WhatsApp + QR Receipt Share (Saves Thermal Paper!):**  
   For quick ৳20–৳50 sales or regular customers, offer `Print 58/80mm` *or* `Send on WhatsApp / QR` — cuts thermal roll cost and naturally spreads your brand footer (*"Powered by [YourBrand]"* — free viral growth!).
8. **Graceful Trial Expiry (Never Hostage-Lock Shop Data!):**  
   On day 10/13/14 show polite banners; if unpaid after day 15 (+ 7-day grace), shift to **Read-Only + Exportable Mode** (they can still check their *baki* ledger & download Excel backups anytime!) until they pay ৳599 or ৳6,000 via bKash/Nagad/card. This builds enormous word-of-mouth trust in BD!
9. **Bonus-Pack Unit Costing & Strip/Box/Loose-Tablet Math:**  
   Bangladeshi pharma distributors regularly give `"10 + 1 bonus"` or `"box of 100 tabs"`. Handle buy-in-box + bonus, sell-by-piece/strip accurately so profit margins never lie.
10. **Phase 2 Ideas (Post-MVP, Don't Bloat v1!):**  
    AI supplier invoice photo-to-draft-PO, SMS due reminders (separate SMS credit bundle), QR customer storefront, and morning WhatsApp/push owner digest.

---

## 4. Visual Direction Preview (Summary to Discuss Next)

Before we write the full Design Guide, here is the high-level direction supported by our screenshot audit:

- **Palette Direction:** **Avoid** generic purple/magenta gradients (`MediPOS`) or pure corporate bright-blue (`PrimeRx`/`AT Pharma`). Choose a **calm clinical-modern palette** inspired by the best of `POSify Rx` + `MediPharma24` + `Loyverse`:
  - Background: Soft warm ivory / crisp off-white (`#F8FAF8` / `#FFFFFF`)
  - Primary Brand: Deep Forest Emerald / Clinical Teal (`#0B4F43` / `#0F766E`) — conveys healthcare trust + money reliability
  - Conversion Accent (used sparingly!): Warm Amber / Marigold (`#D97706` / `#F59E0B`) — stands out sharply against emerald (great for `"Start 15-day free trial"` on dark sections and `"Save ~2 months"` badges!)
  - Semantic Pharma Colors: Emerald (Valid/Synced), Amber (Near-Expiry ≤60d / Offline Queued), Coral-Red (Expired / Hard-Blocked / Overdue *Baki*), Slate (Neutral)
- **Typography Pairing:**
  - **English Headings & UI:** Clean geometric/humanist sans (`Plus Jakarta Sans` or `DM Sans` — or `Noto Serif` *only* for marketing hero if we want editorial feel like `POSify Rx`) + **tabular numerals (`tabular-nums`)** for every `৳` price, stock count, and Day Book row!
  - **Bangla:** **`Hind Siliguri`** or **`Noto Sans Bengali`** — crisp legibility in both marketing headlines and tiny 58mm thermal receipt / POS row labels.
- **Navigation Restraint:** Max 5–6 top nav links + `বাংলা | EN` pill + `Log in` + `Start free`. One single WhatsApp support button tucked cleanly with bottom padding so it never overlaps cards.
- **Zero-Defect Rule:** Proofread every Bangla & English string; never ship mismatched prices/trial durations, dead `#` legal links, or unverified vanity stats.

---

## 5. SaaS Architecture & Repository Guide (For a First-Time SaaS Builder)

You asked two super important questions — here are direct, practical answers tailored to a **first-time SaaS builder launching in Bangladesh with Web + Android + Offline Sync + bKash/Nagad/Cards**.

### Question 1: Should you have a separate website for accounts & payments?

**YES — 100% recommend separating them by URL/purpose (with ONE shared backend & login).**

```text
yourbrand.com              -> Marketing site + Pricing + Account Signup + Billing Portal (bKash/Nagad/Cards)
app.yourbrand.com          -> The actual Web ePOS App (offline-first PWA, keyboard shortcuts, thermal print)
api.yourbrand.com          -> Single Backend API (Auth, Sync Engine, Multi-tenant DB, Payment Webhooks)
admin.yourbrand.com        -> Internal Super Admin (later: support, pharmacy lookup, trial extensions, revenue)
Android App (Google Play)  -> Offline-first Mobile/Tablet ePOS connecting to api.yourbrand.com
```

#### Why this split is ideal for SaaS:
1. **Google Play Store Policy & 15–30% Fee Avoidance:** If users buy/renew a digital subscription *inside* an Android app using bKash/Nagad/card directly, Google Play billing policies can flag or reject your app. By handling **subscription checkout on `yourbrand.com/billing`** (web) and letting the Android app simply **sign in** to the active workspace, you avoid Play's fee and keep renewals smooth! *(Tip: Verify Google Play's latest B2B/multi-platform billing wording before Play submission — specifically avoid aggressive in-app "buy on our website" checkout buttons if flagged.)*
2. **SEO & Speed:** `yourbrand.com` can be a blazing-fast static/SSR site in Bangla + English (ranking for `"pharmacy software Bangladesh"`), completely separate from the heavy offline POS JS bundle in `app.yourbrand.com`.
3. **Reliability & Security:** A bug in a POS receipt printer screen can **never** break your signup or payment webhook! You can deploy marketing copy 10 times a day without risking active pharmacy cashiers.
4. **One Single Account Everywhere:** Users sign up **once** on `yourbrand.com` (or inside the Android app for the free 15-day trial with phone OTP/email + password). The same account logs into `app.yourbrand.com`, Android, and `yourbrand.com/billing`.
5. **Payment Gateway Approval Requirement:** Bangladeshi gateways (`SSLCommerz`, `aamarPay`, `ShurjoPay`, `bKash Tokenized`) **legally require** a public website URL showing clear pricing in BDT, Terms of Service, Privacy Policy, Refund/Cancellation Policy, and Digital Delivery Policy *before* they activate your live merchant keys! Having `yourbrand.com` handles this cleanly.

---

### Question 2: Should the website, web app, backend, and mobile app live in different repos?

**No — don't split everything into 4–5 separate repos on day 1.** For a first-time SaaS builder (solo or 2–3 devs), too many repos creates version drift and slows you down brutally.

Here is the **exact recommended structure** depending on what mobile tech you pick:

#### ✅ Option A — ONE Monorepo (Best if using TypeScript + React/Next.js + React Native / Expo)
```text
pharma-epos/
├── apps/
│   ├── web-marketing/     # Next.js (yourbrand.com — Landing, Pricing, Signup, Billing)
│   ├── web-pos/           # React + Vite PWA (app.yourbrand.com — Offline-first POS)
│   ├── mobile-android/    # Expo / React Native (Android Play Store — Offline SQLite POS)
│   └── api/               # Node.js / NestJS or Fastify / Hono (api.yourbrand.com)
├── packages/
│   ├── shared-types/      # TypeScript types + Zod schemas (Medicine, Batch, Sale, SyncEvent)
│   ├── business-logic/    # Pure math: FEFO picking, strip/box/bonus cost, vat, baki balance
│   ├── i18n/              # Shared বাংলা + English translation dictionaries
│   └── ui-tokens/         # Brand colors, spacing, typography shared across web apps
├── docs/
│   ├── inspiration.md     # ← This file
│   └── screenshots/
└── turbo.json / pnpm-workspace.yaml
```
- **Why this rocks:** You change a database/invoice field **once**, update API + Web POS + Android + Marketing billing in **one pull request**, and never get weird mismatches between Bangla strings or FEFO calculations!
- **Wait — does monorepo mean everything deploys together?** **NO!** Turborepo/Vercel/CI deploys only what changed. Your marketing site deploys separately from your API and your Android APK/AAB!

#### ✅ Option B — 2-Repo Hybrid (Best if using Flutter or Native Kotlin for Android)
- **Repo 1 (`pharma-epos-platform` — Monorepo):** `web-marketing`, `web-pos`, `api`, `shared-types`, `i18n`, `docs`
- **Repo 2 (`pharma-epos-android`):** Flutter or Kotlin/Jetpack Compose (Room/SQLite + WorkManager outbox sync)
- **How to keep them in sync:** Your backend automatically emits an **`openapi.json`** spec; Repo 2 generates strongly-typed API/DTO models from it so payloads never drift.

#### ❌ Avoid (Polyrepo of 4–5 Separate Repos)
Separate repos for marketing, billing, web POS, backend, and mobile sounds "enterprise," but as a first-time SaaS builder you'll spend half your energy copy-pasting models, juggling auth tokens across repos, and fixing broken deployments. Wait until you have 10+ engineers before even considering splitting!

---

### First-Time SaaS Foundations Checklist (Plan These From Day 1!)

You don't need to build these today — just make sure our Design Guide & Tech Plan include them:

| Pillar | What to Design From Day 1 | Why It Saves You Later |
| :--- | :--- | :--- |
| **Multi-Tenancy** | Every table has `org_id` + `branch_id` (even for single-branch shops!) | Makes upgrading a single-branch customer to Enterprise multi-branch a **zero-migration toggle**! |
| **Offline-First Sync Engine** | **Local DB first** (SQLite on Android, IndexedDB/SQLite-WASM on Web) + **Outbox `sync_queue`** + server **idempotency key (`client_tx_id`)** | Prevents duplicate sales if internet flickers mid-upload; bills never freeze during load-shedding! |
| **Stock Conflict Rule** | Append-only **inventory ledger** (`stock_movements`: `+purchase`, `-sale`, `±adjust`, `±transfer`), never just overwriting `qty = 50` | Two cashiers selling offline at the same time both sync cleanly without losing a sale! Flag negative stock for owner review instead of crashing. |
| **Subscription State Machine** | `trialing` (15d) → `active` → `grace_period` (7d warning) → `read_only` (expired, export allowed!) | Handles Bangladeshi manual/semi-recurring renewals cleanly without ever corrupting or locking shop data. |
| **BD Payment Reality** | **Aggregator (`SSLCommerz` or `aamarPay`)** for Cards + Nagad + Rocket + bKash **+ optional direct `bKash Tokenized Checkout`** | Remember BD 2FA/OTP rules: silent auto-debit rarely works reliably on local cards. Build **smart renewal reminders** (in-app banner + SMS/WhatsApp + 1-click payment link) at Day -7, -3, -1, 0! |
| **Gateway Compliance** | Need **Trade License, TIN, VAT/BIN (check threshold), Business Bank Account**, plus real **Terms, Privacy, Refund, Digital Delivery Policy** pages on `yourbrand.com` | Required by SSLCommerz/aamarPay/bKash before issuing live API credentials. Start paperwork early (takes 1–4 weeks!). |
| **Auth & Roles** | Phone/email + password + optional OTP; roles: `Owner`, `Branch Manager`, `Cashier/Staff` | Needed immediately even in small pharmacies where the owner checks sales from home while staff run the counter. |
| **Data Backups & Exports** | Automated daily cloud PostgreSQL backups + 1-click Excel/CSV export for owners | Pharmacy owners' #1 fear is losing their *baki* khata and stock records. |

---

## 6. Decisions Locked (See `docs/PROJECT_MEMORY.md`)

All initial open questions have been resolved and synced across [AGENTS.md](../AGENTS.md), [PROJECT_MEMORY.md](./PROJECT_MEMORY.md), [design-guide.md](./design-guide.md), [technical-plan.md](./technical-plan.md), and [design-preview/index.html](./design-preview/index.html):
- **Palette:** Employo sky-to-cobalt gradient (`#0B7EB5 → #0369A1 → #1E67AF`) on primary CTAs + `#4CC3F0 → #29ABE2` sky-cyan charts + warm paper (`#FAF9F7`/`#F2EFE9`) + coral/gold accents *(superseding the initial emerald concept above)*.
- **Language:** Bangla (`bn`) default with 100% English (`en`) parity and `Noto Sans Bengali`.
- **Pricing:** Published Enterprise pricing (no custom sales gating; live chat/WhatsApp open).
- **Stack:** `pnpm` + Turborepo monorepo (`Next.js`, `Vite PWA`, `Expo Android`, `Fastify + Prisma + PostgreSQL`).
- **Counter Strategy:** **Search-First, Barcode-Optional** — typo-tolerant `bn`/`en` search + inline generic alternate brands first; USB/BT exact-match barcode scan in MVP; optional Android camera scan in Phase 4; auto-generated internal barcodes & custom sticker printing planned for Phase 2.
