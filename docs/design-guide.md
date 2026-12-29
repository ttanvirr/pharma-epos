# Design Guide — Pharmacy ePOS SaaS (Bangladesh)

> **Working Codename:** `OshudKhata` / **`ওষুধখাতা`** (replace via `packages/config/brand.ts` once final name & domain are chosen)  
> **Primary Language:** **Bangla (`bn`)** default · **English (`en`)** full parity across **Website, Web POS, Android App, and Receipts**  
> **Interactive Preview:** Open [`./design-preview/index.html`](./design-preview/index.html) in any browser to test all 4 surfaces live.

---

## 1. Brand Naming Shortlist (Pick One Later)

No product name is locked yet, so every doc and config uses `OshudKhata` / `ওষুধখাতা` as a clean placeholder. Here are 5 strong options tailored for Bangladeshi pharmacies (check `.com` / `.com.bd` domain, Play Store, and DPDT trademark before finalizing):

| Option | Bangla | English | Vibe & Why It Fits |
| :--- | :--- | :--- | :--- |
| **1. OshudKhata** *(working)* | **ওষুধখাতা** | OshudKhata | Immediately familiar ("medicine ledger"), warm, trustworthy like *baki khata* |
| **2. PharmaSathi** | **ফার্মাসাথী** | PharmaSathi | "Pharmacy companion" — friendly, great for small-to-medium owner trust |
| **3. DawaiDesk** | **দাওয়াইডেস্ক** | DawaiDesk | Crisp, modern counter/ePOS feel; sounds great for multi-branch chains too |
| **4. NirbhoyRx** | **নির্ভয় Rx** | NirbhoyRx | "Fearless / worry-free Rx" — ties nicely to offline reliability & expiry safety |
| **5. ShebaPOS** | **সেবাPOS** | ShebaPOS | Short, memorable, broad if you ever expand to clinics/diagnostic shops |

### Brand Voice & Personality
- **Calm, honest, practical** — speaks like a reliable senior pharmacist or smart shop assistant, never hypey Silicon Valley jargon.
- **Show, don't brag** — show real Bangladeshi medicines (`Napa Extra`, `Seclo 20mg`, `Fexo 120mg`, `Monas 10mg`), Taka (`৳`), real *baki* flows, and real offline sync status instead of neon rockets or fake "1 million users" badges.
- **Zero hidden traps** — always clear about ৳0 setup fee, 15-day card-free trial, published Enterprise pricing, and read-only grace expiry.

---

## 2. Color System (Semantic Design Tokens)

Designed to feel **crafted by a real product studio** — Employo-inspired **Sky-to-Cobalt Blues + Deep Slate-Navy on warm stone paper**, deliberately avoiding both the **overused forest-green AI/pharmacy template look** (`POSify Rx`, `MediPharma24`, `MitiMed`) and **tacky neon purple-to-magenta gradients** (`MediPOS`).

### Core Palette

| Token | Hex / Value | Usage | Contrast Verified |
| :--- | :--- | :--- | :--- |
| `--brand-950` | `#0F172B` | Employo deep slate-navy — dark bands, Android chapter, highlighted Yearly card, footer | White text: **17.8:1** (AAA) |
| `--brand-900` | `#0369A1` | Deep ocean blue — pressed/hover states, info text | White text: **5.93:1** (AA+) |
| `--brand-700` | `#0B7EB5` | **Primary Brand (Sky-Ocean Blue)** — links, active tab text, base of button gradient | White text: **4.50:1** (AA) |
| `--brand-600` | `#29ABE2` | Employo sky-cyan accent — decorative rings & chart bars *(never white text on `#29ABE2` — `2.62:1`!)* | Non-text / dark ink (`6.81:1`) |
| `--brand-100` | `#E5F5FF` | Employo ice-blue active tint (hover `#DCEFFF`) | `--brand-950` text: **15.9:1** |
| `--brand-50` | `#F7F9FB` | Employo pale sky-blue surface wash | `--ink-900` text: **16.0:1** |
| `--brand-grad` | `linear-gradient(135deg, #0B7EB5 0%, #0369A1 55%, #1E67AF 100%)` | Primary buttons (`.btn-primary`), active `বাংলা \| EN` pill, active POS category chip, sliding tab underline, phone hero card *(hover: `#096E9E → #025A8B → #175494`)* | White text: **4.50–5.93:1** (AA+) |
| `--chart-blue-h` / `--chart-blue-v` | `#4CC3F0 → #29ABE2` (`90deg` / `180deg`) | Lighter **sky-cyan gradients** exclusively for charts & progress bars (no text overlaid; pair with matched `#29ABE2` vs `#D7D1C6` legend swatches) | Graphical UI |
| `--surface-canvas` | `#FAF9F7` | Warm alabaster paper background (soft, calm for 10-hour counter shifts) | `--ink-900` text: **16.1:1** |
| `--surface-stone` | `#F2EFE9` | Alternating warm editorial band surface (zero card-soup!) | `--ink-900` text: **14.9:1** |
| `--surface-card` | `#FFFFFF` | Paper cards, POS cart panel, modals, tables | `--ink-900` text: **16.8:1** |
| `--surface-sunken` | `#ECE8E0` | Input wells, segmented toggle tracks | `--ink-700` text: **9.2:1** |
| `--border-subtle` | `#E3DFD7` | Hairline rules, editorial dividers | Decorative |
| `--border-strong` | `#C7C1B5` | Focused inputs, physical receipt edges | UI boundary |
| `--ink-900` | `#171429` | Headings, totals, active labels | On white: **16.8:1** |
| `--ink-700` | `#35304A` | Body copy, table cells | On white: **11.4:1** |
| `--ink-500` | `#5A5470` | Captions, metadata, helper text | On white: **6.7:1** (AA+) |
| `--ink-400` | `#7A748E` | Placeholders *(never for important info)* | On white: **4.4:1** |

### Editorial Accents (Use Sparingly — Max 10% of Screen)

| Token | Hex | Usage |
| :--- | :--- | :--- |
| `--coral-600` | `#C94A38` | Editorial terracotta-coral — Bangladeshi Cash Memo rubber stamp, hand-drawn marker underline accent |
| `--gold-400` | `#F2C94C` | Warm butter-gold — high-contrast primary button & badge **only on dark `#0F172B` slate-navy sections** *(always pair with `#0F172B` ink: **11.8:1** contrast!)* |

### Semantic Pharmacy & Payment Colors (Status Only — Never Brand!)

| State | BG Token | Text / Icon Token | Hex Pair | Mandatory Icon + Label (Never Color Alone!) |
| :--- | :--- | :--- | :--- | :--- |
| **Online / Synced / Valid Batch** | `--ok-bg` | `--ok-fg` | `#EBF7F2` / `#0F7A52` | `●` CheckCircle + *"সিঙ্কড"* / *"বৈধ"* |
| **Offline Queued / Near Expiry (≤60d)** | `--warn-bg` | `--warn-fg` | `#FEF7E6` / `#A16207` | `◐` CloudOff / Clock + *"অফলাইন · ৩টি বাকি"* / *"মেয়াদ ৪২ দিন"* |
| **Expired / Hard-Blocked / Overdue *Baki*** | `--danger-bg` | `--danger-fg` | `#FEF2F2` / `#B91C1C` | `⊘` Ban / AlertTriangle + *"মেয়াদোত্তীর্ণ — বিক্রি বন্ধ"* |
| **Syncing / Info / Transfer In-Transit** | `--info-bg` | `--info-fg` | `#EFF6FF` / `#0369A1` | `↻` RefreshCw + *"সিঙ্ক হচ্ছে…"* |
| **Payment Method Tags** | Soft tint | Brand-faithful | Cash `#0F172B` · bKash `#E2136E` · Nagad `#EA580C` · Rocket `#8C3494` · Card `#1E67AF` · *Baki* `#B91C1C` | Text label + subtle dot/badge |

> **Anti-Pattern Rule:** Never place white text directly over `#F2C94C` (fails contrast) or over pale pastel cards. Never copy `POSify Rx`'s dark-band contrast bug (always verify nested white cards explicitly reset text color to `--ink-900`!).

### Motion, Parallax & Anti-AI Craft Rules
- **What made v1 look "AI-made" (banned going forward):** Pill-shaped eyebrow badges above every section; identical box-inside-box symmetry; generic green radial glow; emoji icons; rigid static layout; gradient-card clichés.
- **What makes it look human-designed:**
  - Plain, clean typographic section subtitles (no pill badges, no icons/diamonds/dashes, no `০১ —` / `01 —` numbering prefixes).
  - Official vector payment logos inside uniform crisp white tiles (`126×56px` grid) for bKash, Nagad, Rocket, Visa, Mastercard, and DBBL Nexus (`docs/design-preview/assets/payments/`).
  - Asymmetric warm-paper & dark slate-navy (`#0F172B`) editorial bands with **subtle SVG paper grain** (`opacity: ~0.025`).
  - **Sliding hairline underline tabs** instead of heavy filled pill bars for Feature Pillars (`box-shadow: inset 0 -1px 0 var(--border)`, `.tab-ink` at `left: 0; bottom: 0;`, `overflow-y: hidden; scrollbar-width: none;` — prevents Windows vertical scrollbars!).
  - Reserve **subtle translucent tonal corner arcs** (like Employo's hero/action cards) for **1–2 large callout cards** (e.g., Android mini-phone & home KPI card), not small buttons.
  - **Natural, restrained scroll parallax** (`transform: translate3d` via `requestAnimationFrame`) on hero layered artifacts (Day Book, tilted thermal receipt, *baki* slip), whisper-soft watermark numerals/glyphs, and the Android phone frame inside the dark chapter.
  - **Smooth scroll reveals** (`IntersectionObserver` with safe visible fallback so content never gets trapped invisible!) + smooth `grid-template-rows` FAQ accordions + top `2px` scroll progress hairline.
  - **Accessibility:** Honor `prefers-reduced-motion: reduce` — disable parallax displacement & stagger animations immediately when enabled.

---

## 3. Typography & Bangla/English Numeral System

### Font Stack (Google Fonts — loaded locally/via `next/font` & `expo-font`)

| Role | Bangla (`bn`) | English (`en`) | Codes / Batch / SKUs |
| :--- | :--- | :--- | :--- |
| **Display & Headings** | **`Noto Sans Bengali`** (600, 700, 800) | **`Fraunces`** (600, 700) / **`Plus Jakarta Sans`** (700, 800) | — |
| **UI Body & Labels** | **`Noto Sans Bengali`** (400, 500, 600) | **`Plus Jakarta Sans`** (400, 500, 600) | — |
| **Numbers, Batch, Invoice #** | **`Noto Sans Bengali`** + `tabular-nums` | **`Plus Jakarta Sans`** + `tabular-nums` | **`JetBrains Mono`** (500) |

- **Why `Noto Sans Bengali`?** Crisp, neutral variable font with balanced proportions across Bangla text, native Bengali digits (`০-৯`), and complex conjuncts (`যুক্তাক্ষর`) — scales cleanly across marketing headlines, dense POS tables, mobile badges, and 58mm thermal receipts.
- **Line-height rule for Bangla:** Bangla matras/ascenders/descenders need slightly taller line heights than Latin! Always set **`line-height: 1.3–1.4`** for Bangla headings (never `1.05`!) and **`1.55–1.65`** for Bangla body text to prevent top/bottom glyph clipping.
- **Numeral Policy:**
  - Marketing site in `bn` mode: **Bangla digits (`০-৯`)** — feels warm & truly Bangladeshi (`৳৫৯৯`, `১৫ দিন ফ্রি`, `৳৬,০০০/বছর`).
  - Marketing site in `en` mode: **Western digits (`0-9`)** — `৳599`, `15 days free`, `৳6,000/yr`.
  - Inside Web POS & Android App: Default to **`০-৯` in `bn` mode**, with a 1-tap user setting **`সংখ্যা: ০১২ | 012`** (many BD cashiers type faster reading Western digits on fast-moving bills!). Both format via one helper in `packages/i18n/formatters.ts`.

### Type Scale (Desktop / Mobile)

| Token | Web Marketing | Web POS / Dashboard | Android App (`sp`) | Weight |
| :--- | :--- | :--- | :--- | :--- |
| `display` | `40–64px` (`bn`) / `44–72px` (`en`, `clamp`) | — | — | 800 (`bn`) / 600 (`en`) |
| `h1` | `34–52px` (`bn`) / `36–56px` (`en`, `clamp`) | `22–24px` | `22sp` | 800 / 700 |
| `h2` | `26–34px` | `18px` | `18sp` | 700 |
| `h3` | `20–25px` | `15–16px` | `16sp` | 600–700 |
| `body` | `16.5–19.5px` (lead) / `15.5–16px` | `14px` | `14–15sp` | 400–500 |
| `small / meta` | `13px` | `12px` | `12–13sp` | 500 |
| `micro` | `11–12px` | `11px` | `11sp` | 600 (badges only) |
| `kpi-total` | `36–42px` | `26–32px` | `28sp` | 700 (`tabular-nums`) |

---

## 4. Layout, Spacing, Radius & Iconography

- **Spacing Grid:** Strict `4px / 8px` rhythm (`4, 8, 12, 16, 20, 24, 32, 48, 64, 96`).
- **Max Container Widths:** Marketing site `1200px` centered (`px-5` mobile, `px-8` desktop); Web POS `100%` full-viewport locked split screen (`h-screen overflow-hidden` on desktop `>=1024px`).
- **Border Radius:**
  - Buttons / Pills / Inputs: `10–12px` (or `9999px` for status pills & language switcher)
  - Cards / Modals: `16px`
  - Hero device frames / Featured section shells: `20–24px`
  - Thermal receipt preview: `4px` with subtle dashed tear edge
- **Buttons (Unified, Breathable Padding for Bangla + Latin):**
  - Standard `.btn` (and floating chat pill): `padding: 13px 24px; min-height: 46px; font-size: 14.5px; line-height: 1.25;` (applies equally to primary, secondary, gold, and ghost — **no** shrinking `.btn-ghost` padding override!).
  - Compact `.btn-sm` (navbar, POS cards, cart header, modal chat): `padding: 10px 18px; min-height: 40px; font-size: 13.5px; line-height: 1.25;`.
  - Android `.btn-touch`: `padding: 13px 22px; min-height: 48px; font-size: 14px; line-height: 1.25;`.
- **Elevation:** Flat-first! Prefer crisp `1px solid var(--border-subtle)` borders + subtle soft shadow (`0 1px 2px rgba(15,23,43,0.04), 0 14px 36px -16px rgba(15,23,43,0.14)` on lifted mockups & modals only). Avoid heavy muddy drop shadows.
- **Icon Library:** **Lucide Icons** (`lucide-react` / `lucide-react-native`) or **Phosphor Icons**, consistent `1.75–2px` stroke width, sizes `16 / 20 / 24`. **No emojis as structural UI icons.**
- **Motion:** Subtle, calm, respectful of `prefers-reduced-motion`: fast press feedback (`100–140ms`), sync pulse only while actively syncing, smooth pill transitions (`200ms ease-out`). Never use scroll-reveal `opacity: 0` traps that keep sections invisible!

---

## 5. Signature Components & Interaction Patterns

### 5.1 Persistent Sync Status Pill (Mandatory in POS & Android!)
Always visible in the top bar (one glance gives the cashier peace of mind):
- **`● অনলাইন · সিঙ্কড`** (`#EBF7F2` / `#0F7A52`) — all local bills backed up
- **`◐ অফলাইন · ৪টি বিল বাকি`** (`#FEF7E6` / `#A16207`) — internet cut; clicking shows the Outbox queue drawer
- **`↻ সিঙ্ক হচ্ছে…`** (`#EFF6FF` / `#0369A1`, border `#BEDBFF`) — uploading queued bills sequentially
- **`⚠ ১টি সমন্বয় দরকার`** (`#FEF2F2` / `#B91C1C`) — e.g. negative stock conflict after two offline tills sold the last strip; tapping opens owner review

### 5.2 Language Switcher (`বাংলা | EN`)
- Lives directly inside the **main navbar** of **Marketing Website, Web POS topbar, Dashboard header, and Android header** (never hidden inside a separate preview/settings bar only!).
- Light-surface segmented control (`--sunken` track, `--border-hi` outline, active pill `--brand-grad` with white text) — stays synchronized across surfaces and persists in `localStorage` / `AsyncStorage` + user profile in DB.

### 5.3 Floating Chat Support Button
- User requested **no custom Enterprise sales gating, but chat open to talk**.
- Render **one** clean WhatsApp/Chat pill in the bottom-right (`bottom: 20px; right: 20px`) with safe bottom padding inside footers/mobile navs (`pb-24`) so it **NEVER overlaps cards, pricing CTAs, or tab bars** (unlike `MediPOS` and `PharmaHisab`).

### 5.4 Web ePOS Counter Screen (Keyboard × Touch Hybrid)
Desktop `>=1024px` split layout:
- **Top Bar (`56px`):** Brand/Branch switcher · **Search Bar (`F2`, primary workflow:** typo-tolerant `bn`/`en` brand + generic + exact-match USB/BT barcode scanner auto-add on `Enter`) · **Sync Status Pill** · `বাংলা | EN` · Cashier avatar
- **Left Pane (~62%):**
  - Fast category/OTC quick chips (`সব`, `দ্রুত বিক্রি`, `জ্বর/ব্যথা`, `গ্যাস্ট্রিক`, `অ্যালার্জি`, `ভিটামিন`)
  - Search results grid/list showing: **Brand Name**, **Generic (small)**, **Company**, **Stock in Box/Strip/Pc**, and **Earliest Batch Expiry Badge**.
  - **Dedicated Generic-Wise Alternative Brands Section BELOW search results:** Whenever a search query matches a medicine, display a separate clean section underneath showing all other brands sharing the **exact same generic + strength + dosage form** (sorted in-stock first), making substitution fast whether the primary brand is out of stock or the customer prefers another company.
  - Expired batches show **muted row + red `⊘ মেয়াদোত্তীর্ণ — বিক্রি বন্ধ`** badge and disabled add button.
- **Right Pane (~38%, sticky):**
  - Active Cart with **Hold Bill (`হোল্ড`)** tabs (`বিল #১`, `বিল #২`)
  - Each line: Brand + Batch pill + **Unit Toggle (`পিস | পাতা | বক্স`)** + `− / qty / +` + MRP line total
  - Customer selector defaults to **Walk-in (`সাধারণ কাস্টমার (ক্যাশ)` / `Walk-in Customer`)** on boot, per hold bill, and resets automatically after completing a sale (preventing accidental *baki* on the wrong account); searching/selecting a named customer surfaces live **`বাকি: ৳১,২৪০`**, and attempting partial payment (*baki*) on Walk-in is blocked until a named customer is picked.
  - **Dual-Mode Bill Discount (`% | ৳`, default `%`):** Inline `[ % | ৳ ]` toggle + numeric input (`placeholder="0"`), live equivalent readout (`-৳৬` or `-৫%`), 1-tap quick chips (**`৫%`**, **`৮%`**, **`১০%`**, and smart **`রাউন্ড`** to round loose Taka down to a clean cash note via exact fixed `৳`), plus an inline amber margin warning above `10%` (since BD retail pharma margins average `12–16%`, paired with Cashier role discount caps in Staff settings). Computed in integer paisa and printed cleanly on the 58mm receipt. + Net Payable (`tabular-nums`, huge bold)
  - Primary Button: **`বিল সম্পন্ন করুন · F9`** → opens **Split Payment Sheet** (`ক্যাশ` / `bKash` / `Nagad` / `কার্ড` / `বাকি` + optional TxnID + change calculator + **`প্রিন্ট ৫৮/৮০ মিমি`** or **`WhatsApp / QR রসিদ`**).
- **Keyboard Shortcuts:** `F2` Search · `F4` Cycle Unit · `F6` Hold Bill · `F8` Add *Baki* Customer · `F9` Checkout · `Esc` Close Modal.

### 5.5 Android App (`Expo`) — 4 Bottom Tabs
Respect safe-area insets; minimum `48dp × 48dp` touch targets everywhere; high-contrast readable under bright shop tube-lights:
1. **হোম (Home):** Today's sales, Cash/bKash/Nagad/Baki chips, near-expiry count, low-stock count, `+ নতুন বিক্রি` primary FAB
2. **বিক্রি (POS):** **Search-first** input with a **small optional camera scan icon** tucked inside the right edge (for sealed OTC, cosmetics, syrups & baby items — never blocks permissions!) + quick OTC tiles + compact cart bar pinned above tab nav (tapping opens full checkout sheet + Bluetooth ESC/POS thermal print)
3. **বাকি (Dues):** Phone-searchable *baki* ledger, overdue badges, 1-tap `বাকি আদায়` (collect partial/full cash/bKash/Nagad) & WhatsApp reminder text
4. **স্টক (Stock):** Batch & expiry list (`≤60d`, expired), quick stock-in/adjustment, substitute finder, and **`আরো`** drawer (Reports, Branches, Sync Queue, Printer Setup, Language).

### 5.6 Pricing Section (Zero Ambiguity, Zero Custom Gate)
- **Scroll-Fed 58mm Thermal Receipt Printer Memo (`#memo-printer`):** Instead of a static badge or floating card, a compact dark slate-navy `58MM · BT` Bluetooth thermal printer (amber blinking LED while printing → emerald green when settled, recessed paper slot with serrated tear bar) feeds out today's `৳০` trial cash memo in 26 discrete thermal line-steps scrubbed to scroll (`clip-path: inset(0 -60px -80px -60px)`). Once fully printed, the paper settles with a subtle pendulum swing and stamps the terracotta double-border rubber seal (**`প্রথম ১৫ দিন ফ্রি` / `First 15 days free`**) into a clean dedicated stamp zone below `আজকের প্রদেয় ৳০` (zero text overlap in `bn`, `en`, or mobile). Lists all zero-cost guarantees (`৩০,০০০+ ওষুধ ও আনলিমিটেড বিল ৳০`, `অফলাইন POS + অ্যান্ড্রয়েড অ্যাপ ৳০`, `সেটআপ ও ইনস্টলেশন ফি ৳০`, `ক্রেডিট কার্ড লাগবে না`).
- **3 Transparent Cards — Stacked Deck Split → Fast Spring Snap (NO "Custom" form!):**
  - On desktop (`>920px`, `prefers-reduced-motion: no-preference`), the two side cards (`Monthly` and `Enterprise`) begin stacked and gently tilted behind the centered featured dark slate-navy `Yearly` card (`±dx`, `±6.5°`, `scale(.91)`). Scrolling splits them smoothly ~42% open via scrubbed parallax; the moment the entire card row sits inside the viewport (`r.top <= openTop`), a spring transition (`0.56s cubic-bezier(.2, 1.22, .32, 1)`) snaps all three cards into their final 3-column grid positions noticeably faster than scroll (and cleanly re-closes if scrolled back up). On `≤920px` or reduced-motion, the grid renders directly with zero transforms.
  - Each card includes a localized daily/per-branch cost line (`দিনে প্রায় ৳২০`, `দিনে প্রায় ৳১৬`, `৩ শাখায় শাখাপ্রতি ৳৫০০/মাস`) and aligned bottom CTAs:
  1. **মাসিক (Monthly — Single Branch):** **`৳৫৯৯`** `/মাস` — Unlimited SKUs/invoices/customers, Web + Android, offline sync, 30k+ DB, thermal/QR receipt.
  2. **বার্ষিক (Yearly — Single Branch, ★ Featured Dark Slate-Navy Card `#0F172B` + Butter-Gold Top Accent):** **`৳৬,০০০`** `/বছর` *(crossed out `৳৭,১৮৮` · `৳৫০০/মাস সমতুল্য · ১,১৮৮ টাকা সাশ্রয়` · Butter-Gold kicker `সেরা ভ্যালু · প্রায় ২ মাস ফ্রি`)* — Everything in Monthly + priority WhatsApp onboarding + free Excel stock import help.
  3. **এন্টারপ্রাইজ (Multi-Branch, Single Account):** **`৳১,৪৯৯`** `/মাস` *(or `৳১৫,০০০/বছর` — `[Suggested default, editable in config]`)* — Up to 3 branches under **one owner login** (`+৳৪০০/অতিরিক্ত শাখা`), consolidated P&L, inter-branch stock transfer (batch preserved), central price catalog, offline branch monitor, role permissions & audit log.
- **Payment Trust Row & Shared Help Bar:** Two-column warm-paper container (`#FAF9F7`, hairline border, `18px` radius): copy + 3 quiet trust points (*তাৎক্ষণিক অ্যাক্টিভেশন · ডাউনলোডযোগ্য ইনভয়েস · SSL এনক্রিপ্টেড চেকআউট*) on the left, and a uniform **`3×2` white tile grid (`126×56px` desktop / `2×3` mobile)** displaying official vector SVGs from `docs/design-preview/assets/payments/` (`bKash`, `Nagad`, `Rocket`, `Visa`, `Mastercard`, `DBBL Nexus`), followed by a shared bottom help strip (**`প্রশ্ন আছে? সরাসরি চ্যাট করুন`**) serving all three plans equally.

### 5.7 Thermal Receipt Layout (58mm & 80mm)
- Crisp monospace-like alignment, black-only high contrast, pharmacy name + Drug License # + Branch address at top, Bangla OR English per user preference, Voucher/Invoice #, Date & Time, item rows (`Napa Extra · 2 পাতা · ৳50`), Payment split (`ক্যাশ ৳100`, `bKash ৳100`, `বাকি ৳89`), Customer *baki* remaining balance, tiny QR code linking to digital receipt, and gentle footer: *"`ওষুধখাতা` দিয়ে তৈরি"*.

### 5.8 Positioning Copy Rule — "Search-First, Barcode-Optional"
- **Do NOT** lead headlines with *"Barcode POS"* (inner Bangladeshi strips rarely have barcodes, so barcode-first feels imported rather than local).
- **Lead copy:**
  - Bangla: ***"বানান ভুল হলেও সেকেন্ডে খুঁজুন — আর প্যাকেটজাত পণ্যে ঐচ্ছিক বারকোড স্ক্যান ও স্টিকার প্রিন্ট করুন।"***
  - English: ***"Search in seconds even with typos — plus optional barcode scanning and sticker printing."***
- **Highlight both optional barcode capabilities cleanly** (in Feature Pillar #1, a compact marketing callout, Pricing cards, Android specs, and FAQ) so buyers who sell sealed OTC/cosmetics or want in-house stickers immediately see they're supported — without framing the app as barcode-only.
- **Phase 2 Custom Barcode Sticker Printing:** Optional settings screen (`লেবেল প্রিন্ট`) to auto-generate internal `200...` EAN-13 / Code-128 barcodes for items lacking manufacturer barcodes and print `38×25mm` / `50×25mm` thermal rolls or A4 sheets (Shop Name, Brand, Strength, MRP, Expiry).

### 5.9 Unified Add Product Form & Quick Stock Increment (Web POS & Android)
- **One Unified Catalog, Adaptive Form (NOT separate modules):** Use a single product catalog (`org_products`) with a top 3-option radio card switch: **`ওষুধ (Medicine)`** · **`কসমেটিক্স ও সাধারণ (Cosmetics & General)`** · **`সার্জিক্যাল ও ডিভাইস (Surgical & Devices)`**. Switching types hides irrelevant fields (`Generic`, `Rx`, `Strip/Pata` hidden for non-medicines; `Track Expiry` defaults OFF for durable devices like thermometers/BP monitors) while keeping **one** unified counter search, checkout cart, expiry engine, and P&L report.
- **Adaptive Packaging Tiers & Quick Presets:**
  - `Tablet` / `Capsule` (`three_tier`): **Box → Strip (পাতা) → Piece (পিস)** with 1-click BD pack presets (`10×10`, `12×11`, `10×5`, `6×2`), bi-directional integer-paisa MRP sync (`Strip ↔ Box ↔ Piece`), and an `Allow loose piece sale` toggle.
  - `Syrup` / `Cream` / `Injection` / `Inhaler` / `Drops` / `Sachet` & non-medicines (`single_tier`): hides Strip controls cleanly and adapts labels to the exact sellable unit (**`বোতল`**, **`টিউব`**, **`ভায়াল`**, **`ইনহেলার`**, **`স্যাশে`**, **`পিস`**, **`প্যাক`**, **`জার`**) + optional wholesale `per Box/Carton` count.
- **Live Duplicate Guard + 30k+ Master Auto-Fill + Quick Stock-In:** Typing a name or scanning a barcode runs a debounced (`120ms`) local check:
  - Matches in **shop catalog** show an inline banner with live human-readable stock (`৩ বক্স · ৪ পাতা`), hard-blocking exact `(Name + Strength + Form)` or barcode duplicates and offering 1-click **`+ স্টক বাড়ান (Quick Stock-In)`** (accepts Box/Strip/Base units + Batch + Expiry + `PURCHASE_IN`/`OPENING` ledger movement) or **`এডিট`**.
  - Un-added matches in the **30,000+ preloaded BD catalog** offer 1-click **`অটো-ফিল`** (fills Generic, Strength, Form, Pack Size, Company, MRP).
- **Optional Supplier & Decoupled Attachments:** Include an optional **`সাপ্লায়ার / ডিস্ট্রিবিউটর`** combobox (`default_supplier_id`, distinct from Manufacturer) that records the product's primary/regular supplier and pre-fills Quick Stock-In and Purchase GRN while still letting each delivery override the actual supplier per batch. Include an optional compact attachment dropzone (**`JPG / PNG / WebP / PDF`**, max 3 files, `<= 5 MB`, client-compressed images) for product pack photos, warranty cards, COAs, or supplier challans — syncing metadata immediately and uploading file blobs asynchronously to object storage (`R2/S3`) so offline billing is never blocked.
- **Bulk-Entry & Render Performance:** Include **`সংরক্ষণ ও আরেকটি যোগ (Save & Add Another)`**, collapsible optional Opening Stock, targeted DOM updates on keystroke, and virtualized/paginated catalog tables (`@tanstack/react-virtual` on Web, `FlashList` on Android) for 30,000+ SKUs.

---

## 6. Marketing Site Section Order (Bangla-First)

> **Public Demo vs Internal App Previews:** Marketing visitors only see the compact interactive demos inside [`./design-preview/index.html`](./design-preview/index.html) (Hero + Web POS demo, Dashboard demo with interactive SVG bar/trend & donut charts, Android preview). The full 11-view Web POS blueprint ([`./design-preview/pos-full-app.html`](./design-preview/pos-full-app.html)) and the 8-view central Account Owner Dashboard ([`./design-preview/owner-dashboard.html`](./design-preview/owner-dashboard.html)) are **internal-only** references and must **never** be linked from the public marketing site or navbar.

1. **Sticky Single-Row Navbar (`top: 0` in production):** Logo · `ফিচার` · `মূল্য` · `জিজ্ঞাসা` · **`বাংলা | EN`** · `লগইন` · **`১৫ দিন ফ্রি শুরু`** *(Keep `অফলাইন`, `অ্যান্ড্রয়েড`, and `মাল্টি-ব্রাঞ্চ` OUT of the navbar — place contextual demo CTA buttons inside those sections instead so the navbar stays focused on conversion.)*
2. **Hero:** Bangla-first headline + dual-device transaction-flow mockup (Thermal Receipt + Day Book + *Baki* + live Sync Badge) + primary **`১৫ দিন ফ্রি শুরু করুন`** + secondary **`লাইভ ডেমো দেখুন`** + Google Play badge + 4 micro-checks (`কার্ড লাগবে না · অফলাইনে চলে · ৳০ সেটআপ ফি · বিকাশ/নগদ/কার্ড`)
3. **Interactive Offline Simulator ("ইন্টারনেট চলে গেলেও থামবে না"):** Live toggle to cut internet → bill saves locally → reconnect → animates synced!
4. **Progressive-Disclosure Feature Pillars (5 Tabs — Square-inspired):** `দ্রুত বিলিং ও POS` · `ব্যাচ, FEFO ও মেয়াদ` · `বাকি খাতা ও সাপ্লায়ার` · `হিসাব ও ডে-বুক` · `স্টাফ ও রিপোর্ট` *(contextual link to interactive POS demo)*
5. **Android App Showcase:** Deep slate-navy (`#0F172B`) band + Bangla phone mockup (`শুভ সন্ধ্যা, রহিম ভাই`, fast search + optional camera scan, Bluetooth thermal print, owner alerts) + Play Store badge *(contextual CTA to Android preview demo)*
6. **Multi-Branch Enterprise — Rising Sheet + Stacked Screenshot Cards (reviewzone.media-inspired curtain):** The section is an opaque warm-mist sheet (`#F3F0EA`, `40px` top radius, soft upward shadow, small grab-handle hairline) with `margin-top: -100vh` that slides **over** the still-pinned last Android screen (Android pin extended to `530vh`). It enters tilted from the lower right (`rotate 9° → 0°`, `translateX 5% → 0`, `transform-origin: 0 0`) and straightens exactly as its top edge meets the navbar, while the Android stage recedes slightly (`scale .94`, `translateY -40px`, dark shade `→ .5`) — all scrubbed to scroll, no timed transitions. The navbar turns light the moment the sheet slides under it. Inside: a left headline + a right **live branch rail** (Mirpur · Dhanmondi · Uttara offline with 4 queued · one-owner total), then **five equal-size cards** (`সব শাখার ড্যাশবোর্ড` · `শাখা স্টক ট্রান্সফার` · `কেন্দ্রীয় মূল্য তালিকা` · `স্টাফ রোল ও অডিট লগ` · `শাখাভিত্তিক লাভ-ক্ষতি`), each = title strip + copy column (lead, 3 points, one big stat) + an app-window screenshot bleeding off the card's right/bottom edge. Cards are `position: sticky` with top offsets stepping by the title-strip height (`56px`, `46px` on ≤`820px`-tall screens) so **every earlier card's title stays visible** when the next one covers it; each card rises with a gentle tilt (`3.2° → 0`), covered cards scale back (`-3%` per layer, anchored at their top edge) and their bodies fade into the paper. Clicking any visible title strip scrolls to that card. Phones (`≤860px`) and very short screens (`≤680px` tall) fall back to a simple flowing list; `prefers-reduced-motion` removes the overlap and all tilts. Footer row: one-line Enterprise note + **`ড্যাশবোর্ড ডেমো দেখুন`** and **`লাইভ POS ডেমো দেখুন`**.
7. **Thermal Receipt Printer Trial Memo + Splitting-to-Snap Pricing Deck + bKash/Nagad/Card Badges + Shared Chat Help Bar** (58mm BT printer prints today's `৳০` memo line-by-line on scroll and stamps `প্রথম ১৫ দিন ফ্রি`; 3 package cards start stacked behind Yearly, fan out with scroll parallax, then spring-snap into their 3-column grid once fully in viewport)
8. **Concise FAQ Accordion (8 real questions)** — trial, offline, printers, 30k medicines, bKash/Nagad billing, multi-branch, data safety, after-trial read-only guarantee
9. **Clean Dark Footer:** Brand + 4 real legal policy links required by BD payment gateways (`শর্তাবলি`, `গোপনীয়তা নীতি`, `রিফান্ড নীতি`, `ডিজিটাল ডেলিভারি নীতি`) + phone/email/WhatsApp chat.

---

## 7. Pre-Launch QA Checklist

- [ ] Every visible string exists in both `bn` and `en` with zero missing keys or untranslated stubs
- [ ] All pricing & trial numbers (`১৫ দিন`, `৳৫৯৯`, `৳৬,০০০`, `৳১,৪৯৯`) match identically across Hero, Pricing, FAQ, Checkout, and Dashboard
- [ ] Parallax & scroll reveals feel calm and automatically respect `prefers-reduced-motion: reduce`
- [ ] Horizontal tab bars show zero vertical scrollbars on Windows (`overflow-y: hidden`, `.tab-ink` flush at `bottom: 0`)
- [ ] Chart legends use matched color swatches (e.g., `#29ABE2` sales vs `#D7D1C6` purchases) and buttons use unified padding tokens
- [ ] Zero contrast failures (`>= 4.5:1` on text, `>= 3:1` on icons/borders); nested white cards inside dark sections stay crisp
- [ ] Bangla ascenders/descenders/conjuncts never clip inside buttons, chips, inputs, or table cells
- [ ] Verified at `360px` (budget Android phone), `768px` (tablet), and `1280px–1440px` (desktop counter)
- [ ] Floating chat widget never overlaps CTAs, pricing text, or bottom tab bar
- [ ] All 4 legal policy pages live (non-`#`) for SSLCommerz / aamarPay / bKash merchant approval
