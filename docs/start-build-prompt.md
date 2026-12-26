# Reusable Start-Build Prompt (Copy & Paste As-Is)

Open the **`pharma-epos` folder** in your AI IDE (Antigravity, Cursor, VS Code + Copilot / Claude Code, Windsurf, etc.), start a **fresh agent chat**, and paste everything inside the code block below verbatim — **no editing required**:

> **How it knows what to do next:** Most IDEs auto-load `AGENTS.md`, and pasting this prompt forces it to read all 5 docs, inspect which `apps/` or `packages/` already exist, and execute the next incomplete phase from `docs/technical-plan.md` (starting at Phase 0 if the repo only has docs right now). You can reuse the exact same prompt whenever you start a fresh session for Phase 1, Phase 2, etc.

```text
You are building our offline-first SaaS ePOS platform for Bangladeshi small-to-medium pharmacies in this workspace.

First, read every project guide in order before writing any code:
1. AGENTS.md
2. docs/PROJECT_MEMORY.md
3. docs/inspiration.md
4. docs/design-guide.md
5. docs/technical-plan.md
6. docs/design-preview/index.html

Inspect the current workspace directory and git status (if initialized) to detect which phase is already complete and what needs to be built next. Follow AGENTS.md strictly:
- Keep the working codename (OshudKhata / ওষুধখাতা) centralized in packages/config and packages/i18n so renaming later takes one edit.
- Bangla (bn) is the PRIMARY/DEFAULT language across the website, Web POS, Expo Android app, and receipts, with 100% English (en) parity via packages/i18n.
- Keep pricing & trial rules centralized in packages/config/plans.ts: 15-day instant card-free trial, ৳0 setup fee, ৳599/month single branch, ৳6,000/year single branch, and published Enterprise multi-branch pricing (no "Custom / Talk to sales" gating; keep live chat/WhatsApp support open).
- Use the approved stack in one pnpm + Turborepo TypeScript monorepo: Next.js (apps/web-marketing), React + Vite PWA with Dexie/IndexedDB (apps/web-pos), Expo React Native with expo-sqlite (apps/mobile-android), and Node.js + Fastify + Prisma + PostgreSQL (apps/api), plus shared packages (config, shared-types, business-logic, i18n, ui-tokens).
- Enforce all core invariants: multi-tenant org_id/branch_id on every business table, money stored in BIGINT paisa (never floats), stock stored in atomic base units via append-only stock_movements, local-first outbox sync with client_tx_id idempotency, FEFO batch selection with hard expired-batch blocking, and server-side verified payment webhooks.
- **Do not add Phase 2 backlog features** (custom barcode sticker printing, auto-generated barcode label sheets, GS1 2D DataMatrix batch parsing, AI invoice scan, SMS campaigns, QR storefront) unless I explicitly ask.
- **Follow the Search-First, Barcode-Optional counter UX:** fast typo-tolerant `bn`/`en` brand + generic search with inline generic-based alternate brands while searching is the #1 workflow; keep nullable `barcode`/`barcode_source` columns and exact-match USB/BT scanner auto-add on `Enter` in MVP, and keep Expo camera scan strictly optional (never blocking permissions) in Phase 4.

Start by giving me a brief status summary of the repo (5 lines max), then execute the next incomplete phase from docs/technical-plan.md cleanly. Begin from Phase 0 (Foundation: monorepo scaffold, shared packages, business-logic unit tests, Prisma PostgreSQL schema & migrations, and a sample medicine catalog seed script) if no apps/ or packages/ exist yet. Verify with typecheck, lint, and tests before reporting back, update docs/PROJECT_MEMORY.md (Current State, completed phase, and any new decisions/gotchas), and stop at a clean working checkpoint after completing the phase so I can review before moving to the next phase.
```
