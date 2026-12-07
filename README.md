<!-- 1. Animated Header -->
<p align="center">
  <img src="docs/readme/header.svg" alt="Nuqta (نُقطة): The offline ledger & router manager for MikroTik hotspot networks" width="100%" />
</p>

<!-- Minimalistic Shields.io Badges -->
<p align="center">
  <a href="https://github.com/mahmoudteirdev/nuqta/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/mahmoudteirdev/nuqta/ci.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=CI" alt="CI Status" /></a>
  <img src="https://img.shields.io/badge/version-0.1.0-13201D?style=flat-square" alt="Version 0.1.0" />
  <img src="https://img.shields.io/badge/tests-334%20passing%20(27%20suites)-0A5C56?style=flat-square&logo=vitest&logoColor=white" alt="334 tests passing across 27 suites" />
  <img src="https://img.shields.io/badge/Electron-45%20%7C%20React%2019%20%7C%20TS-13201D?style=flat-square&logo=electron&logoColor=white" alt="Electron 45, React 19, TypeScript" />
  <img src="https://img.shields.io/badge/works-offline--first-0A5C56?style=flat-square" alt="Offline-First" />
  <img src="https://img.shields.io/badge/UI-Arabic%20RTL%20%2F%20English%20LTR-F26B21?style=flat-square" alt="Bilingual Arabic RTL and English LTR" />
  <img src="https://img.shields.io/badge/Windows-NSIS%20Installer-0078D4?style=flat-square" alt="Windows Desktop NSIS Installer" />
  <img src="https://img.shields.io/badge/license-Proprietary-55625D?style=flat-square" alt="Proprietary License" />
</p>

Hotspot network owners sell internet vouchers through local shops and kiosks, often tracking who holds how many cards and who owes what on paper. **Nuqta** (نُقطة) unifies voucher generation, MikroTik RouterOS synchronization, physical printing, IP pool & active session management, and an immutable distributor accounting ledger inside a single offline-first Windows desktop application.

<!-- Table of Contents -->
<p align="center">
  <a href="#visual-preview">Visual Preview</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#about-the-project">About</a> •
  <a href="#tech-stack-and-features">Tech Stack & Matrix</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#security-testing-and-docs">Security & Docs</a> •
  <a href="#project-history-and-license">History & License</a>
</p>

<p align="center">
  <img src="docs/readme/flow.svg" alt="Card lifecycle in Nuqta: generate, send, confirm, print, deliver, first use, settle" width="100%" />
</p>

---

<a id="visual-preview"></a>
## Visual Preview 📸

Nuqta ships with full **Arabic (RTL)** and **English (LTR)** interfaces synced automatically with the Windows installer language choice and switchable at runtime on the Login, Setup, and main Status Bar screens.

<p align="center">
  <img src="docs/screenshots/home.png" alt="Dashboard (Today's Work): amounts owed by distributors, today usage, and priority action queue" width="88%" />
</p>

| Distributor Account & Ledger | Card Check & Diagnostics |
| :---: | :---: |
| <img src="docs/screenshots/account.png" alt="Distributor account: held cards, used value, collections, and append-only statement" width="100%" /> | <img src="docs/screenshots/card.png" alt="Card check: live router status, diagnostics, remaining uptime, and card history" width="100%" /> |

| Network & Live Sessions | Financial & Commission Reports |
| :---: | :---: |
| <img src="docs/screenshots/network.png" alt="Network screen: router connection status, outbox queue, and active hotspot sessions" width="100%" /> | <img src="docs/screenshots/reports.png" alt="Reports: collected vs used totals, commissions, and stale card breakdown" width="100%" /> |

> Responsive desktop layout: centered content container up to `1200px`, switches the sidebar to a top horizontal bar below `800px` (`3x2` grid below `600px`), with a `360px` minimum window width.

---

<a id="system-architecture"></a>
## System Architecture 🗺️

The Electron renderer operates strictly in a context-isolated sandbox with zero direct OS or filesystem privileges. Every operation crosses a typed IPC boundary (`ipcMain.handle('api')`) where the main process enforces RBAC permissions, validates inputs, manages RouterOS sockets, and writes integer-only SQLite transactions.

```mermaid
flowchart LR
  UI["Sandboxed Renderer UI (React 19, TS, RTL/LTR)"] -->|"Typed IPC Bridge (contextIsolation + RBAC)"| Main["Electron Main Process (Backend Actions & Auth)"]
  Main -->|"Integer Agorot (STRICT Tables + Triggers)"| DB[("SQLite DB (node:sqlite)")]
  Main -->|"DPAPI Secret Storage (safeStorage)"| WinSec["Windows Credential Protection"]
  Main -->|"api-ssl 8729 / api 8728 + Cert Pinning"| Router["MikroTik RouterOS (Users, Profiles, IP Pools)"]
  Main -->|"Hidden Print Window (A4 / Thermal 80mm / PDF)"| Print["Print & Export Engine (Vouchers, Statements, CSV/PDF)"]
  Main -->|"Ed25519 Signature Verification"| Crypto["Offline Licensing & Signed Auto-Updater"]
```

<details>
<summary><b>Critical Flow & Database Schema Diagrams (Sequence + ER Diagrams)</b></summary>

### Batch Generation, Router Confirmation & Ledger Sequence

```mermaid
sequenceDiagram
  autonumber
  actor Owner as Owner / Technician
  participant UI as Renderer UI
  participant IPC as Main Process (RBAC)
  participant Router as MikroTik RouterOS
  participant DB as SQLite Ledger & Outbox

  Owner->>UI: Create batch (router, category, count, server)
  UI->>IPC: api.createBatch(form, opKey)
  IPC->>IPC: Validate role & credit limit policy
  IPC->>DB: INSERT batch (status='form') + generated card codes
  IPC->>Router: /ip/hotspot/user/add (up to 16 in-flight + optional server)
  IPC->>Router: /ip/hotspot/user/print (verify confirmed codes)
  IPC->>DB: Update confirmed cards + leave unconfirmed as 'pending'
  Note over UI,DB: Printing is blocked at UI + DB trigger until status >= 'confirmed'
  IPC-->>UI: Return confirmed/pending counts
  Owner->>UI: Deliver batch & later sync usage
  IPC->>Router: Poll uptime > 0 & /ip/hotspot/active/print
  IPC->>DB: INSERT INTO ledger (usage, integer agorot, idempotent op_key)
```

### Core SQLite Entity Relationships (`v1`–`v7` Migrations)

```mermaid
erDiagram
  ROUTERS ||--o{ BATCHES : serves
  CATEGORIES ||--o{ BATCHES : prices
  DISTRIBUTORS ||--o{ BATCHES : receives
  DISTRIBUTORS ||--o{ LEDGER : owns
  BATCHES ||--o{ CARDS : contains
  BATCHES ||--o{ PRINT_LOG : logs
  BATCHES ||--o{ LEDGER : references
  LEDGER ||--o| LEDGER : reverses_via_correction
  LEDGER ||--o{ CARDS : settles_usage

  ROUTERS {
    int id PK
    text name
    text host
    int port
    text secret_ref
    text last_seen_at
  }
  CATEGORIES {
    int id PK
    text name
    text router_profile
    text limit_uptime
    int whole_ag
    int sale_ag
    text hotspot_server
    text archived_at
  }
  DISTRIBUTORS {
    int id PK
    text name
    text area
    int credit_limit_ag
    text debt_policy
    text opened_at
  }
  BATCHES {
    int id PK
    int no UK
    int category_id FK
    int router_id FK
    int distributor_id FK
    int count
    int whole_ag
    int sale_ag
    text hotspot_server
    text status
    text op_key UK
  }
  CARDS {
    text code PK
    int batch_id FK
    text status
    int printed_times
    text first_used_at
    int usage_ledger_id FK
    text first_mac
  }
  LEDGER {
    int id PK
    int distributor_id FK
    text type
    int cards_delta
    int charge_ag
    int paid_ag
    int ref_ledger_id FK
    int batch_id FK
    text op_key UK
    text created_by
  }
```

</details>

---

<a id="about-the-project"></a>
## About The Project 👨‍💻

```yaml
project:
  name: Nuqta (نُقطة)
  version: 0.1.0
  author: Mahmoud Teir
  github: https://github.com/mahmoudteirdev/nuqta
  purpose: >
    Offline desktop accounting ledger and voucher lifecycle manager for MikroTik
    hotspot operators who generate, print, and sell internet cards via local
    distributors.

architecture:
  framework: Electron 45 + React 19 + Vite 8 + TypeScript 7 (strict)
  database: SQLite via Node.js built-in node:sqlite (STRICT tables, append-only triggers)
  router_api: Custom RouterOS binary protocol client (api-ssl 8729 / api 8728 fallback, pre-6.43 challenge-response, legacy TLS support)
  auth_and_security: scrypt salted PINs, persistent brute-force lockout, Electron safeStorage (DPAPI), Ed25519 licensing & update verification

key_capabilities:
  - Generate batches with customizable code styles (8-char alphanumeric or numeric/alpha presets) without confusing characters (0, O, 1, I, L)
  - Confirm batch delivery directly against RouterOS before enabling voucher printing
  - Enforce an append-only distributor financial ledger stored exclusively in integer agorot (zero floating-point math)
  - Multi-server hotspot routing (Wi-Fi / LAN server targeting) and full IP Address Pool management (Table & Cards views, natural sort, live consumption, user filtering)
  - Live session monitor with remaining uptime, inline +time extensions (extendCard), and remote disconnect
  - A4 (12-card / 24-card) and 80mm thermal voucher printing with optional custom card background images, plus A4 statements
  - Dual-language interface (Arabic RTL & English LTR) synced with NSIS installer language selection and instant in-app switching
  - Automated pre-update/scheduled backups, CSV card importer, Ed25519 offline licensing, and signed auto-updates
```

---

<a id="tech-stack-and-features"></a>
## Tech Stack & Feature Matrix 🧰

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/electron/electron-original.svg" alt="Electron" width="48" height="48" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" width="48" height="48" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" alt="TypeScript" width="48" height="48" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" alt="Vite" width="48" height="48" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" alt="SQLite" width="48" height="48" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" width="48" height="48" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/windows8/windows8-original.svg" alt="Windows" width="48" height="48" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MikroTik-RouterOS%20API%20(api--ssl)-0A5C56?style=flat-square" alt="MikroTik RouterOS API" />
  <img src="https://img.shields.io/badge/Vitest-4.1%20Test%20Suite-13201D?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/NSIS-Local%20Authenticode%20Signed-F26B21?style=flat-square" alt="NSIS Self-Signed Authenticode" />
  <img src="https://img.shields.io/badge/Cryptography-Ed25519%20%2B%20scrypt%20%2B%20DPAPI-0A5C56?style=flat-square" alt="Ed25519, scrypt, DPAPI" />
  <img src="https://img.shields.io/badge/Fonts-IBM%20Plex%20Sans%20Arabic%20%26%20Mono-13201D?style=flat-square" alt="Local IBM Plex Fonts" />
</p>

### Screens, Routes & Permissions Matrix

Permissions are strictly enforced in the Electron main process ([permissions.ts](app/src/shared/permissions.ts)), while the renderer hides unauthorized navigation items:

| Screen / Module | Purpose | Access Level |
|---|---|---|
| `Login` (`Login.tsx`) | Initial owner PIN creation, user PIN sign-in, 3-day Ed25519 PIN recovery, instant language toggle | `Public` |
| `Setup` (`Setup.tsx`) | 4-step onboarding: Router connect (`api-ssl`/`api`), hotspot category/price import, distributors, test card | `Setup` / `Owner` |
| `Home` (`Home.tsx`) | Priority queue (router status, pending batches, collections, low stock, open disputes) & today's usage | `Authenticated` (`Owner` sees totals; `Technician` sees operational tasks only) |
| `Batch` (`Batch.tsx` + `cards/*`) | Batch generator, router send/resend, confirmation-gated print, batch log/reprint, categories/prices, templates | `Authenticated` (Categories/prices/templates edits require `Owner`) |
| `Card` (`Card.tsx`) | Instant lookup from status bar; live diagnosis, uptime remaining, card lifecycle timeline, extend/kick | `Authenticated` |
| `Network` (`Network.tsx`) | Router status, outbox queue, IP Address Pools (`Table` & `Cards` views, add/edit/delete), live sessions, `+time`/`kick` | `Authenticated` (Pool modifications & router setup require `Owner`) |
| `Account` (`Account.tsx`) | Distributor balances, credit limits, settlements, single-use reverse corrections, returns, disputes, A4 statement print | `Owner Only` (`RBAC`) |
| `Reports` (`Reports.tsx`) | Collected vs. Used, Per-Batch Commission, Stale Cards; Excel-ready CSV (`UTF-8 BOM`) & PDF export | `Owner Only` (`RBAC`) |
| `Settings` (`Settings.tsx` + `shell/*`) | Network/language config, Users & idle lock, business rules, backups/restore, CSV import, Ed25519 license & updates | `Owner Only` (`Backups/Restore` also available in `Recovery` if DB fails) |
| `Print Window` (`print.html`) | Hidden Electron print target for A4 (`12`/`24` up), 80mm thermal vouchers, A4 statements, PDF reports | `Public` (Local IPC print job ID only) |
| `Vendor License Tool` (`scripts/`) | Standalone local admin web UI (`npm run license:admin`) & CLI (`license.mjs`) for issuing serials & PIN resets | `Vendor Offline` (Excluded from packaged app) |

---

<a id="getting-started"></a>
## Getting Started & Environment Variables 🚀

### 1. Prerequisites

- **Node.js `22+`** (required for built-in `node:sqlite`; CI runs Node 22 on `windows-latest`)
- **npm** (ships with Node.js)
- **Windows** (required for NSIS installer packaging & Windows DPAPI `safeStorage` testing)

### 2. Clone & Install

```bash
git clone https://github.com/mahmoudteirdev/nuqta.git
cd nuqta/app
npm ci
```

### 3. Environment Variables (Development Only)

Packaged builds (`app.isPackaged === true`) lock and ignore **all** environment variables via [dev-env.ts](app/src/main/dev-env.ts). During local development (`npm run dev`), the following optional variables are supported:

| Variable | Purpose | Default / Example |
|---|---|---|
| `NUQTA_DB` | Override the SQLite database file path | App `userData` (`nuqta-dev.db`) |
| `NUQTA_MOCK` | Force the in-memory `MockRouter` even when real router settings exist | `1` (automatic in dev without saved router) |
| `NUQTA_NO_SEED` | Launch without demo seed data to inspect the 4-step Setup wizard | `1` |
| `NUQTA_PRINT_PDF_DIR` | Redirect all voucher, statement, and report printouts to PDF files in this directory | e.g. `./tmp-pdfs` |
| `NUQTA_BACKUP_DIR` | Override the local backup directory | App `userData/backups-dev` |
| `NUQTA_IMPORT_FILE` | Provide a CSV file path to the importer without opening the native file picker | e.g. `./cards.csv` |
| `NUQTA_MACHINE_ID` | Simulate a deterministic hardware ID for testing licensing & device codes | e.g. `test-machine-01` |
| `NUQTA_INSTALLED_AT` | Simulate an ISO install timestamp for testing the 14-day trial period | e.g. `2026-10-01T00:00:00Z` |
| `ELECTRON_RENDERER_URL` | Vite dev server URL injected automatically by `electron-vite dev` | Managed by `electron-vite` |

> [!NOTE]
> In development mode with seeded demo data, two accounts are created automatically: **Owner** (PIN: `1234`) and **Sami / Technician** (PIN: `5678`). Packaged installs require the owner to create a PIN during first-run setup.

### 4. Database Setup & Migrations

SQLite schemas and incremental migrations (`v1`–`v7` in [schema.ts](app/src/main/db/schema.ts)) execute automatically on app startup using `PRAGMA user_version`. Before running schema upgrades, Nuqta automatically writes a `before-update` backup and seamlessly migrates existing databases from legacy `نقطة` app data paths on Windows.

### 5. Run & Verify Commands

```bash
cd app

npm run dev        # Start Electron + Vite dev mode with demo seed data & MockRouter
npm run typecheck  # Strict TypeScript check across main, preload, shared, and renderer
npm test           # Run all Vitest test suites (use `--pool=forks --maxWorkers=2` if CPU-constrained on Windows)
npm run build      # Compile main, preload, and renderer bundles to app/out/
npm run dist       # Build and Authenticode-sign the Windows NSIS installer in app/dist/
```

---

<a id="security-testing-and-docs"></a>
## Security, Testing & Documentation Links 🛡️📄

### Security Architecture

- **Process Isolation & Binary Hardening:** Renderer runs with `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict Content-Security-Policy blocking remote origins, and Chromium fuses enabled (`runAsNode: false`, `onlyLoadAppFromAsar: true`, `enableEmbeddedAsarIntegrityValidation: true`). Debug CLI switches (`--remote-debugging-port`, `--inspect`, etc.) force an immediate exit in packaged builds.
- **Role-Based Access Control:** Every backend action is registered in a static TypeScript `Record<keyof Backend, Permission>` table ([permissions.ts](app/src/shared/permissions.ts)) checked inside the main IPC handler (`trustedSender` + role check) — never trusted solely to UI hiding.
- **Credential & Router Protection:** User PINs use salted `crypto.scryptSync` hashes with constant-time comparison (`timingSafeEqual`) and persistent SQLite lockout backoff after 5 failed attempts (`pin_fails`, `pin_rounds`, `pin_locked_until`). Router passwords are encrypted using Windows DPAPI (`safeStorage`), and `api-ssl` connections pin the router's TLS certificate fingerprint to block MITM changes.
- **Financial & Data Integrity:** Database triggers (`ledger_no_update`, `ledger_no_delete`, `batch_price_frozen`, `card_print_after_confirm`, `card_code_fixed`, `card_status_flow`, `batch_status_flow`) enforce ledger immutability and prevent printing unconfirmed vouchers. Requests use unique `op_key` constraints for idempotency.
- **Offline Cryptography & Code Signing:** Software activation uses **Ed25519** device-bound Base32 serial keys; automatic updates verify an Ed25519 signature over `NQU1|<version>|<sha512>` before allowing installation; and the Windows installer is locally Authenticode-signed (`app/build/nuqta-codesign.pfx`; update signatures use vendor private keys outside the repo).

> [!WARNING]
> User PINs protect screen access, not the local SQLite file at rest: the database and its automatic backups on the machine are unencrypted. Keep external copies of backups (Settings → Backups → Save Copy) in a secure location.

### Testing & Acceptance Verification

All **27 Vitest test suites (334 tests)** pass, including fuzzing against the prototype (`20,000` random inputs each for `num()` and `normCode()`) and a `1,000`-operation ledger simulation validating zero float drift.

| # | Acceptance Criterion ([HANDOFF.md](HANDOFF.md) §12 / [app/ACCEPTANCE.md](app/ACCEPTANCE.md)) | Status |
|---|---|---|
| 1 | `1,000` random ledger & router operations: amount owed equals SQL ledger sum, integer-only | ✅ Verified (`acceptance.test.ts`, `ledger.test.ts`) |
| 2 | Updating a category's price leaves all historical batches, commissions & debts untouched | ✅ Verified |
| 3 | Ledger `UPDATE` / `DELETE` blocked by SQLite triggers; corrections append linked reverse entries | ✅ Verified |
| 4 | Mid-batch router disconnect: unconfirmed cards stay `pending`, never print, resend safely | ✅ Verified |
| 5 | Full day offline router outage followed by repeated syncs records usage once per card | ✅ Verified for router (cloud sync deferred) |
| 6 | Rapid double-clicks on settlement (`op_key` idempotency) record a single ledger entry | ✅ Verified |
| 7 | `num()` and `normCode()` match reference prototype across 20,000+ randomized cases | ✅ Verified (`input.test.ts`) |
| 8 | Arabic voucher printing on A4 (`12`/`24`-up) & 80mm thermal PDF renders | 🟡 PDFs verified; physical printer hardware pending |
| 9 | Accessibility audit across 17 views (focus trap, ARIA tables/tabs, `200%` zoom, high contrast) | 🟡 Automated audit clean; human NVDA & touch pending |
| 10 | Live MikroTik hardware & user timing goals (1st batch <= 15m, settlements <= 2m) | ⬜ Requires live operator sessions |

<details>
<summary><b>Offline Licensing & Forgotten Owner PIN Tooling</b></summary>

The vendor-only issuing utilities live in [app/scripts/](app/scripts) and never ship inside end-user installers:

```bash
cd app
npm run license:admin   # Launches the local customer/license/PIN-recovery web tool
```

Or via CLI:

```bash
cd app
node scripts/license.mjs issue --key ~/.nuqta-vendor/license-private.pem --device NQ-XXXX-XXXX --until 2027-12-31
```

If an owner forgets their PIN, selecting **Forgot PIN?** on the sign-in screen displays a `Device Code` + `Request Code`. Generating a recovery key under *"Customer forgot the owner PIN"* produces a single-use, device-bound recovery token valid for **3 days**.

> [!IMPORTANT]
> Signing keys (`*.pem`) are excluded via `.gitignore` and stored in `~/.nuqta-vendor`. Back up that directory offline — without the private key, serials and update signatures for existing builds cannot be issued.

</details>

### Documentation & Design Links

- [Product & Architecture Handoff (Arabic)](HANDOFF.md) — Behavior source of truth, financial rules, RouterOS commands, edge cases & a11y specs
- [Acceptance Test Evidence (Arabic)](app/ACCEPTANCE.md) — Detailed test methodology & accessibility verification matrix
- [Design Tokens (CSS)](tokens/tokens.css) · [Design Tokens (JSON)](tokens/tokens.json) — Color, typography, spacing, and motion tokens
- [Interactive HTML Prototype](reference/Final-Prototype.dc.html) — Self-contained interactive prototype reference
- [Animated Header Configuration](header.config.json) · [Custom SVG Art Generator](docs/readme/make-art.mjs)
- [CI Workflow](.github/workflows/ci.yml) · [Release Workflow](.github/workflows/release.yml)

---

<a id="project-history-and-license"></a>
## Project History, License & Author 📈

<p align="center">
  <img src="https://img.shields.io/github/last-commit/mahmoudteirdev/nuqta?style=for-the-badge&color=0A5C56" alt="Last commit" />
  <img src="https://img.shields.io/github/commit-activity/t/mahmoudteirdev/nuqta?style=for-the-badge&color=13201D" alt="Total commits" />
  <img src="https://img.shields.io/github/languages/top/mahmoudteirdev/nuqta?style=for-the-badge&color=3178C6" alt="Top language" />
  <img src="https://img.shields.io/github/repo-size/mahmoudteirdev/nuqta?style=for-the-badge&color=F26B21" alt="Repository size" />
</p>

<p align="center">
  <a href="https://github.com/mahmoudteirdev">
    <img src="https://streak-stats.demolab.com?user=mahmoudteirdev&theme=transparent&ring=0A5C56&fire=F26B21&currStreakLabel=0A5C56&sideLabels=55625D&dates=55625D&border=D9DDD5&currStreakNum=0A5C56&sideNums=0A5C56" alt="Mahmoud Teir's GitHub Streak & Contributions" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/mahmoudteirdev">
    <img src="https://ghchart.rshah.org/0A5C56/mahmoudteirdev" alt="Mahmoud Teir's GitHub Contribution Chart" width="95%" />
  </a>
</p>

- **Author:** **Mahmoud Teir** — [@mahmoudteirdev](https://github.com/mahmoudteirdev)
- **License:** Proprietary (`"private": true` in [app/package.json](app/package.json)) — Copyright © 2026 `mahmoudteirdev`. All rights reserved.
