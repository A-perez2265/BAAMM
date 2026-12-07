# SkillSwap — Team BAAMM

A social skill-sharing web application where members earn platform credits by teaching skills and spend credits to learn from other members. Each new account receives **3 starting credits**, and each normally completed lesson transfers **1 credit** from learner to teacher regardless of session duration.

**Team:** BAAMM &nbsp;|&nbsp; **Institution:** Texas A&M University–San Antonio &nbsp;|&nbsp; **Project Management:** [Jira](https://baamm-tamusa.atlassian.net/jira/software/projects/SCRUM/boards/1)

[Project documentation index](docs/FINAL_SUBMISSION.md) — setup, user guide, technical design, verification, and team contribution records.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Installation & Setup Guide](#2-installation--setup-guide)
3. [User Guide](#3-user-guide)
4. [Technical Report](#4-technical-report)
5. [Security Considerations & Risk Mitigation](#5-security-considerations--risk-mitigation)
6. [Contributing](#6-contributing)

---

## 1. Project Overview

SkillSwap replaces direct one-to-one skill bartering and monetary payments with an internal credit economy. Any authenticated user can publish `Teacher` or `Learner` listings, discover teachers across categories and formats, request lessons, confirm completed sessions, and report disputes when an accepted lesson fails to occur. All authorization, credit settlement, and audit logging are enforced on the PostgreSQL backend rather than trusting browser state.

### Technology Stack

| Layer | Technology | Role in Project |
|---|---|---|
| Frontend UI & Routing | React 19, React Router v7 | Component-based SPA with nine page modules |
| Build & Dev Server | Vite 8 | Fast local HMR development server and production bundling |
| Backend & Auth | Supabase (PostgreSQL, Auth, Storage) | Authentication, row-level authorization, stored procedures, private media storage |
| Database Security | PostgreSQL RLS, Column Grants, Triggers, `SECURITY DEFINER` RPCs | Multi-tenant isolation, state-machine enforcement, atomic credit settlement |
| Offline & DB Testing | Node.js ESM assertions, Vite SSR, PGlite (`@electric-sql/pglite`) | Simulated service tests and disposable PostgreSQL schema/RLS verification |
| Browser E2E Testing | Playwright (Chromium) | Offline UI smoke/regression suite and opt-in local live exchange workflow |
| Linting & CI/CD | ESLint 10, GitHub Actions, Supabase CLI | Automated lint, unit/integration, browser, database, and ephemeral local Supabase security checks |

### Reference Documentation

| Document | Focus |
|---|---|
| [Project Documentation Index](docs/FINAL_SUBMISSION.md) | Consolidated setup, design, verification, and contribution references |
| [MVP Specification](docs/MVP_SCOPE.md) | Functional requirements, business rules, state transitions, and acceptance criteria |
| [Architecture & Security](docs/architecture-and-security.md) | System layers, security controls, residual risks, and operational limits |
| [Database Deployment](docs/database-deployment.md) | Fresh setup vs. existing-database upgrade, preflight checks, and recovery |
| [Skill Archiving Migration](docs/skill-archiving.md) | Safe listing removal (`remove_skill` RPC) preserving exchange history |
| [Testing & Recorded Results](docs/testing.md) | Verification commands, dated evidence, and scope boundaries |
| [Test Matrix](docs/TEST_MATRIX.md) | Traceability matrix mapping `SEC-*` and `INT-*` test IDs |
| [Browser Testing](docs/browser-testing.md) | Offline Playwright regression and local live exchange workflow |
| [Local Supabase Testing](docs/local-supabase-testing.md) | Docker-backed local Supabase API, concurrency, and Storage checks |
| [Profile & Skill Security](docs/profile-skill-security.md) | Ownership, privacy, and metadata authorization evidence |
| [Public Text Privacy](docs/public-text-privacy.md) | Client and database filtering of contact details in public fields |
| [Password Recovery](docs/password-recovery.md) | Reset-link flow and redirect URL requirements |
| [Admin Auth Security Fix](docs/admin-auth-security-fix.md) | Migration from editable `user_metadata` to trusted `app_metadata.is_admin` |
| [Hosted Acceptance](docs/hosted-acceptance.md) | Shared Supabase deployment checks and manual walkthrough record |
| [Milestone 3 Overview](docs/milestone-3-overview.md) | Release summary, change inventory, and presentation notes |

---

## 2. Installation & Setup Guide

### Prerequisites

| Requirement | Version / Notes | Verification |
|---|---|---|
| **Node.js** | 22 LTS (`22.12+` recommended) | `node --version` |
| **npm** | 9.x or higher | `npm --version` |
| **Git** | Any recent version | `git --version` |
| **Supabase Project** | Free tier hosted project (for live app usage) | [supabase.com](https://supabase.com) |
| **Docker & Supabase CLI** | Required only for running local Supabase security/auth/integration suites | `docker --version` / `npx supabase --version` |

### Step 1 — Clone & Install Dependencies

```bash
git clone https://github.com/A-perez2265/BAAMM.git BAAMM
cd BAAMM
npm ci
```

### Step 2 — Configure Environment Variables

Copy the example template into `.env.local` (git-ignored):

```bash
cp .env.example .env.local
```

Populate `.env.local` with your project URL and **public anon/publishable** key (`src/utils/supabaseClient.js` accepts either `VITE_SUPABASE_ANON_KEY` or `VITE_SUPABASE_PUBLISHABLE_KEY`):

```dotenv
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-or-publishable-key
```

> **Security rule:** Never place a `service_role` or secret key in `.env.local` or any `VITE_` variable, as Vite exposes `VITE_*` values to the browser bundle.

### Step 3 — Configure the Database

For a **fresh Supabase project** or **ephemeral local Supabase instance**, apply all **11 SQL files** in `supabase/` in the exact order below (via the Supabase SQL Editor or `psql`):

1. `supabase/base_schema.sql` — Core tables (`profiles`, `skills`, `exchanges`, `notifications`, `reviews`) and baseline RLS/grants
2. `supabase/exchanges.sql` — Exchange indexes, status constraints, and `message` column
3. `supabase/profile_avatars.sql` — Preset `avatar_id` column and allowed-values check constraint
4. `supabase/disputes_and_verification.sql` — `disputes` table, `verification-videos` bucket, `handle_new_user()`, `is_admin()`, initial `complete_exchange()`
5. `supabase/dispute_actions.sql` — `dispute_actions` audit table and RLS policies
6. `supabase/confirm_skill_exchange.sql` — `confirm_skill_exchange(uuid)` settlement RPC
7. `supabase/profile_credit_transfers.sql` — `protect_profile_sensitive_columns()` trigger and guarded `complete_exchange(uuid, integer)`
8. `supabase/public_text_privacy.sql` — `reject_public_contact_details()` triggers on `profiles` and `skills`
9. `supabase/admin_grant_credits.sql` — Admin-gated `admin_grant_credits(uuid, integer)` RPC
10. `supabase/mvp_security_hardening.sql` — Trusted `app_metadata.is_admin`, `public_profiles` view, strict column/table grants, `guard_exchange_write()`, `submit_skill_dispute()`, `review_skill_dispute()`, private storage policies
11. `supabase/skill_archiving.sql` — `skills.archived_at`, `remove_skill(uuid)` RPC, and `require_active_exchange_skill()` trigger

If using `psql` against a fresh local Supabase database:

```bash
DB_URL=$(npx supabase status -o env | grep '^DB_URL=' | cut -d= -f2- | tr -d '"')
for file in \
  supabase/base_schema.sql \
  supabase/exchanges.sql \
  supabase/profile_avatars.sql \
  supabase/disputes_and_verification.sql \
  supabase/dispute_actions.sql \
  supabase/confirm_skill_exchange.sql \
  supabase/profile_credit_transfers.sql \
  supabase/public_text_privacy.sql \
  supabase/admin_grant_credits.sql \
  supabase/mvp_security_hardening.sql \
  supabase/skill_archiving.sql
do
  psql "$DB_URL" -v ON_ERROR_STOP=1 -f "$file"
done
```

> **Existing hosted project:** Do **not** replay `base_schema.sql`. Follow [Database Deployment](docs/database-deployment.md) and [Skill Archiving](docs/skill-archiving.md) for incremental upgrades. Also configure **Auth → URL Configuration** in Supabase with your application origin and `/reset-password` redirect URL.

### Step 4 — Running & Testing Commands

#### Application, Lint & Build

```bash
npm run dev       # Start Vite dev server (http://localhost:5173)
npm run build     # Build production bundle into dist/
npm run preview   # Preview production build locally
npm run lint      # Run ESLint across the repository
```

#### Offline Integration, Database & Browser Tests (No Docker or Remote DB Required)

```bash
npm test                  # Runs all 5 simulated-backend service/utility modules:
                          #   tests/profile-and-skills.mjs
                          #   tests/password-recovery.mjs
                          #   tests/discovery-and-exchanges.mjs
                          #   tests/discovery-filters.mjs
                          #   tests/discovery-suggestions.mjs
npm run test:database     # Executes all 11 SQL files + 16 security checks in PGlite
npm run test:e2e:install  # One-time Chromium download for Playwright
npm run test:e2e          # Runs offline Playwright smoke + regression suites
npm run test:e2e:profiles # Runs only the profile/account/discovery regression project
npm run test:e2e:report   # Opens the local Playwright HTML report
```

#### Ephemeral Local Supabase Security & Live Integration Tests

Security/auth and API workflow scripts reject hosted targets. The browser live workflow also defaults to localhost; a non-local target requires the explicit `E2E_ALLOW_HOSTED=1` override and dedicated test configuration. See [Browser testing](docs/browser-testing.md#live-workflow). Routine regression uses simulated responses and makes no hosted writes.

```bash
# 1. Start a disposable local Supabase stack (requires Docker)
npx supabase init --force   # If supabase/config.toml does not exist
npx supabase start

# 2. Apply the 11 SQL files above to local DB_URL, then export local URL/anon key:
STATUS_ENV=$(npx supabase status -o env)
API_URL=$(echo "$STATUS_ENV" | grep '^API_URL=' | cut -d= -f2- | tr -d '"')
ANON_KEY=$(echo "$STATUS_ENV" | grep '^ANON_KEY=' | cut -d= -f2- | tr -d '"')

# 3. Run security & auth suites (ensure no SERVICE_ROLE_KEY is set in env)
VITE_SUPABASE_URL="$API_URL" VITE_SUPABASE_ANON_KEY="$ANON_KEY" node tests/test-security-suite.js
VITE_SUPABASE_URL="$API_URL" VITE_SUPABASE_ANON_KEY="$ANON_KEY" node tests/test-auth.js

# Optional: isolated local stack workflow & live E2E checks (see docs/local-supabase-testing.md)
node tests/profile-and-skills.live.mjs
node tests/local-supabase-workflow.mjs
npm run test:e2e:live

# 4. Shut down and wipe the ephemeral local Docker stack when finished
npx supabase stop --no-backup
```

---

## 3. User Guide

### Account Registration, Sign-In & Password Recovery

- **Register (`Register.jsx` via `Auth.jsx`):** Create an account with email, password, username, display name, and optional broad location. No verification video is required. On signup, the `on_auth_user_created` database trigger automatically creates your `profiles` row with **3 starting credits** and `is_admin = false`.
- **Sign In / Sign Out (`Auth.jsx`):** Unauthenticated visitors are gated at the login view before accessing protected routes. Signing out clears the local session and redirects back to the login screen.
- **Password Recovery (`/forgot-password`, `/reset-password` — `PasswordRecoveryPage.jsx`):** Enter your account email on `/forgot-password` to receive a recovery link redirecting to `/reset-password`, where you can set a new password (minimum 8 characters, matching confirmation).

### Dashboard (`/`)

The Dashboard (`DashboardPage.jsx`) summarizes your current **Available Balance**, **Credit Ledger** (total credits earned teaching and spent learning derived from completed exchanges), incoming pending requests, accepted/active exchanges, your teacher listings, and an exchange-driven **Activity Feed** (`ActivityFeed.jsx`) with direct links to `/incoming`, `/confirm`, and `/request`.

### Profile Management (`/profile`, `/profile/:profileId`)

- **Your Profile (`/profile` — `ProfilePage.jsx`):** View your identity card, bio, broad location, preset avatar, and skill portfolio. Click **Edit profile** to update your display name, username, bio, broad location (city/region), and preset avatar (`AvatarPicker.jsx` / `ProfileAvatar.jsx`).
- **Privacy Validation:** Public profile fields automatically reject recognizable email addresses, phone numbers, and street addresses or P.O. boxes on both the client and database.
- **Viewing Other Members (`/profile/:profileId`):** Displays only safe public fields from `public_profiles` (`display_name`, `username`, `bio`, `location`, `avatar_id`) plus that member's active skill listings—never their credit balance, email, or admin status.

### Skill Management (`/skills`)

- Navigate to **My skills** (`SkillManagementPage.jsx`) to create, edit, filter (`All`, `Teacher`, `Learner` via `SkillFilters.jsx`), or remove listings (`SkillForm.jsx`, `SkillCard.jsx`).
- **Fields:** Listing type (`Teacher` or `Learner`), title, description, category, tags, experience level (`Beginner`, `Intermediate`, `Advanced`, `Expert`), delivery format (`Online`, `In Person`, `Hybrid`), language, and optional broad location.
- **Safe Removal / Archiving:** Clicking **Remove** invokes `remove_skill`: listings with no exchange references are permanently deleted, while listings referenced by past or active exchanges are **archived** (`archived_at` set) so they disappear from discovery and portfolios while preserving historical exchange records.

### Discovery & Search (`/search`)

- Browse active `Teacher` listings from other users (`SearchPage.jsx` excludes your own listings and archived skills).
- **Search & Autocomplete (`SearchBar.jsx`):** Matches across title, description, tags, location, language, and category, with prefix-matched tag suggestions once 3+ characters are typed.
- **Combined Filters (`SearchFilters.jsx`):** Narrow results using AND-combined filters for **Category**, **Format**, **Experience Level**, and **Language**.
- Click a teacher's name to view their public profile (`/profile/:id`), or click **Request Exchange** to open `/request?skill=<skill_id>`.

### Skill Exchange Lifecycle

1. **Send Request (`/request` — `RequestExchangePage.jsx`):** As a learner with **at least 1 credit**, submit an exchange request with a non-blank message for a teacher's active `Teacher` listing. Initial status is `pending` (no credits are deducted yet).
2. **Respond & Mark Complete (`/incoming` — `IncomingRequestsPage.jsx`):** The designated teacher reviews pending requests and chooses **Accept** (`accepted`) or **Decline** (`declined`). After the off-platform lesson takes place, the teacher clicks **Mark as Complete** (`session_completed`).
3. **Confirm & Settle Credit (`/confirm` — `ConfirmExchangesPage.jsx`):** Once marked complete by the teacher, the designated learner clicks **Confirm**. This invokes `confirm_skill_exchange`, which atomically deducts **1 credit** from the learner, adds **1 credit** to the teacher, and sets status to `completed`.

### Filing a Dispute & Admin Mediation

- **Reporting an Issue (`DisputeModal.jsx`):** On either `/incoming` (teacher) or `/confirm` (learner), either participant in an `accepted` or `session_completed` exchange can report an issue with a reason and detailed explanation (15–2000 characters). Submitting calls `submit_skill_dispute`, which creates an `open` dispute and moves the exchange to `issue_reported`, blocking credit settlement.
- **Admin Dispute Mediation Center (`/admin` — `AdminDashboard.jsx`):** Accessible only to users whose server-side `is_admin()` RPC returns `true` (via `AdminRoute` in `src/App.jsx`). Administrators can filter disputes by status (`all`, `open`, `under_review`, `resolved`), search by ticket ID/username/reason, view the audit trail (`dispute_actions`), and record a required 15–2000 character explanation via `review_skill_dispute` to mark a case **Under Review** (`under_review`) or **Close without payment** (`resolved`, leaving balances unchanged and preventing reopening).
- *Note:* `admin_grant_credits` exists as a backend administrator-only PostgreSQL RPC (`supabase/admin_grant_credits.sql`) and is intentionally outside the MVP UI.

---

## 4. Technical Report

### 4.1 System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        Browser (React 19 + Vite)                        │
│                                                                         │
│  src/pages/            ──► src/components/ ──► src/services/            │
│  (Dashboard, Search,       (Auth, Register,    (discovery, exchange,    │
│   Profile, Skills,          DisputeModal,       profile, skill,         │
│   Request, Incoming,        SkillCard/Form,     passwordRecovery)       │
│   Confirm, Admin)           SearchBar/Filters)        │                 │
│                                                       ▼                 │
│  src/utils/ (supabaseClient.js, publicTextPrivacy.js, profile/skill)    │
└───────────────────────────────────────────────────────┼─────────────────┘
                                                        │ HTTPS (Anon Key)
┌───────────────────────────────────────────────────────▼─────────────────┐
│                     Supabase Backend (PostgreSQL)                       │
│                                                                         │
│  • Supabase Auth (auth.users + JWT app_metadata.is_admin)               │
│  • PostgreSQL Tables + RLS Policies + Column Grants + Privacy Triggers  │
│  • SECURITY DEFINER RPCs (confirm_skill_exchange, submit_skill_dispute, │
│    review_skill_dispute, remove_skill, admin_grant_credits, is_admin)   │
│  • Supabase Storage (private verification-videos bucket)                │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Pages (`src/pages/`):** `DashboardPage.jsx`, `SearchPage.jsx`, `ProfilePage.jsx`, `SkillManagementPage.jsx`, `RequestExchangePage.jsx`, `IncomingRequestsPage.jsx`, `ConfirmExchangesPage.jsx`, `AdminDashboard.jsx`, `PasswordRecoveryPage.jsx`.
- **Services (`src/services/`):** `discoveryService.js`, `exchangeService.js`, `profileService.js`, `skillService.js`, `passwordRecoveryService.js` encapsulate all Supabase queries and RPC invocations.
- **Utilities & Constants (`src/utils/`, `src/constants/`):** `supabaseClient.js`, `publicTextPrivacy.js`, `profileUtils.js`, `skillUtils.js`, `useListingRefresh.js`, `avatarOptions.js`, `exchangeStatus.js`, `skillIcons.js`, `skillOptions.js`.

### 4.2 Database Schema & Core Logic

| Object | Type | Purpose & Access Control |
|---|---|---|
| `public.profiles` | Table | Owner-only `SELECT`; `UPDATE` restricted by column grants to `display_name`, `username`, `bio`, `location`, `avatar_id` |
| `public.public_profiles` | View (`security_barrier`) | Authenticated-only safe projection (`id`, `display_name`, `username`, `bio`, `location`, `avatar_id`); hides `credits_balance`, `is_admin`, `verification_video_link` |
| `public.skills` | Table | Authenticated `SELECT`; owner-only `INSERT`/`UPDATE`/`DELETE` via `user_id = auth.uid()`; `archived_at` mutated only by `remove_skill()` |
| `public.exchanges` | Table | Participant-only `SELECT`/`UPDATE`; learner-only `INSERT` validated by `guard_exchange_write` trigger; `skill_id` protected by `ON DELETE RESTRICT` |
| `public.notifications` | Table | Retained schema; client writes revoked (`SELECT` owner-only) |
| `public.reviews` | Table | Retained schema; client writes revoked (`SELECT` authenticated) |
| `public.disputes` | Table | Admin or exchange-participant `SELECT`; writes routed exclusively through `submit_skill_dispute()` and `review_skill_dispute()` |
| `public.dispute_actions` | Table | Admin-only `SELECT`; audit entries inserted atomically by `review_skill_dispute()` |

#### Exchange & Dispute State Machines

- **Normal flow:** `(none)` → `pending` (learner insert with non-blank message & ≥ 1 credit) → `accepted` (teacher) → `session_completed` (teacher) → `completed` (learner calls `confirm_skill_exchange`, transferring 1 credit). Pending requests can also transition to `declined` (teacher).
- **Dispute flow:** From `accepted` or `session_completed` (or legacy `awaiting_confirmation`), either participant calls `submit_skill_dispute`, which atomically inserts one active dispute (`open`) and updates the exchange to `issue_reported`. An admin calls `review_skill_dispute` to move the dispute to `under_review` and/or `resolved` with an audited explanation in `dispute_actions` and **0 credits transferred**.

#### Key `SECURITY DEFINER` RPCs

- `confirm_skill_exchange(p_exchange_id)` (and legacy wrappers `complete_exchange(p_exchange_id)` / `complete_exchange(p_exchange_id, p_credit_amount)`): Locks the exchange row `FOR UPDATE`, verifies caller is `learner_id`, requires `session_completed` (or legacy `awaiting_confirmation`), verifies no active dispute exists, locks both `profiles` rows in deterministic `ORDER BY id` order, checks `credits_balance >= 1`, transfers 1 credit, and marks the exchange `completed`.
- `submit_skill_dispute(p_exchange_id, p_reason, p_details)`: Verifies participant identity and unsettled exchange status, inserts into `disputes`, and sets exchange status to `issue_reported` atomically.
- `review_skill_dispute(p_dispute_id, p_status, p_explanation)`: Verifies `public.is_admin()`, validates explanation length (15–2000 chars) and non-terminal state, updates `disputes`, and appends an audit row to `dispute_actions`.
- `remove_skill(p_skill_id)`: Verifies skill ownership; permanently deletes if unreferenced by `exchanges`, or sets `archived_at` if referenced.
- `admin_grant_credits(p_user_id, p_amount)`: Admin-only RPC gated by `public.is_admin()`.

### 4.3 Testing & CI/CD Pipeline

Every push and pull request to `main` triggers **7 automated jobs** in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) on `ubuntu-latest` (Node 22 LTS):

| CI Job | What It Runs | Environment / Isolation |
|---|---|---|
| `lint` | `npm run lint` | ESLint 10 static analysis |
| `test` | All 5 `tests/*.mjs` integration modules | Isolated Vite SSR with mocked Supabase client |
| `security-scan` | `npm audit --audit-level=high` + `src/` grep for `service_role` JWT patterns | Dependency CVE check & secret-leak guard |
| `browser` | `npm run test:e2e` (Chromium Playwright) | Isolated dev server (`http://127.0.0.1:4178`) with intercepted/mocked backend; uploads evidence artifacts |
| `database` | `npm run test:database` (`tests/database-security.mjs`) | Disposable PGlite running all 11 SQL files and 16 setup/authorization/state/rollback cases through one connection; no concurrent-session verification |
| `local-supabase-security` | `supabase init --force`, `supabase start`, `psql` migration of all 11 SQL files, `tests/test-security-suite.js`, `tests/test-auth.js` | Ephemeral Docker-backed local Supabase CLI stack; uses only local `API_URL` and `ANON_KEY` with service-role env vars unset |
| `build` | `npm run build` (depends on `lint`, `test`, `browser`, `database`) | Compiles production bundle into `dist/` using non-secret stub env vars |

#### Production Database Protection (Localhost-Only Isolation)

The checked-in GitHub Actions workflow provisions local Supabase and passes its local URL/public key to the security/auth suites. The previous hosted-secret inputs and manual `live-security` job were removed from the workflow. Test target restrictions are:
- `tests/test-security-suite.js` and `tests/test-auth.js` reject any `VITE_SUPABASE_URL` that does not match `/^https?:\/\/(127\.0\.0\.1|localhost)(:\d+)?(\/|$)/`.
- `tests/profile-and-skills.live.mjs` and `tests/local-supabase-workflow.mjs` read `.local-supabase/runtime.json` and assert `API_URL === 'http://127.0.0.1:54321'` and `DB_URL` hostname `127.0.0.1`.
- `tests/e2e/exchange.live.spec.js` skips unless `E2E_LIVE=1` and rejects non-local `E2E_SUPABASE_URL` values unless `E2E_ALLOW_HOSTED=1` is explicitly provided.

---

## 5. Security Considerations & Risk Mitigation

| Risk Area | Threat / Failure Mode | Implemented Mitigation |
|---|---|---|
| **Privilege Escalation & Admin Auth** | User edits `user_metadata` or `profiles.is_admin` / `credits_balance` to gain admin rights or free credits | `public.is_admin()` reads exclusively from server-controlled `auth.jwt()->'app_metadata'->>'is_admin'`; `handle_new_user()` hardcodes `is_admin = false` and `credits_balance = 3`; column grants omit `is_admin` and `credits_balance`; `protect_profile_sensitive_columns` trigger blocks non-admin/non-`postgres` changes |
| **Multi-Tenancy & Data Isolation** | Authenticated users read private balances or mutate another member's profile, skills, exchanges, notifications, or disputes | Strict RLS policies on `profiles`, `skills`, `exchanges`, `notifications`, `reviews`, `disputes`, and `dispute_actions` keyed to `auth.uid()` and participant IDs; `public_profiles` security-barrier view exposes only non-sensitive display fields |
| **Credit Double-Spend & Race Conditions** | Simultaneous confirmation clicks, replayed RPC calls, or teacher/learner role spoofing drain or inflate credits | `confirm_skill_exchange` locks the exchange row `FOR UPDATE` and participant `profiles` rows in deterministic `ORDER BY id` order; enforces learner identity, `session_completed` state, active-dispute check, and `credits_balance >= 1`; `guard_exchange_write` restricts direct table state transitions; `remove_skill` uses `FOR UPDATE` + `FOR SHARE` locking with `protect_exchange_skill_history` |
| **PII / Contact-Info Leakage** | Users embed email addresses, phone numbers, or street addresses in public profile bios or skill listings | Dual enforcement via `src/utils/publicTextPrivacy.js` (`assertPublicFields`) on the frontend and `supabase/public_text_privacy.sql` triggers (`profiles_public_text_privacy`, `skills_public_text_privacy`) using NFKC normalization and regex checks (including `[at]`/`(at)`/`[dot]`/`(dot)` obfuscation) |
| **Storage Isolation & Anonymous Access** | Unauthenticated callers or other users upload/download verification videos or invoke protected RPCs/tables | `verification-videos` bucket is private (`public = false`) with legacy public/upload policies dropped and reads restricted to `${auth.uid()}/*` or `is_admin()`; `anon` is revoked from all protected tables and RPCs (`SEC-07`, `SEC-08`, `SEC-10`) |
| **Secret Management & Supply Chain** | Accidental exposure of `service_role` keys in client bundles, vulnerable dependencies, or destructive tests hitting production | Frontend uses only public anon/publishable keys; CI runs `npm audit --audit-level=high` and greps `src/` for `service_role` JWTs; `SEC-09` verifies no `SERVICE_ROLE_KEY` exists in runtime `process.env` and confirms JWT `role === 'anon'`; security/auth and local API runners reject hosted targets; browser live acceptance requires an explicit override for non-local targets |

### Current Local Verification

On December 7, 2026, compatible dependency updates resolved the six reported audit findings; the updated dependency audit reported **0 vulnerabilities**. Lint, all five service modules, **16/16** PGlite database cases, **25/25** simulated browser checks, and the production build passed. The build retains a bundle-size warning. The [dated results](docs/testing.md#current-local-results) identify the lockfile and execution scope. Subsequent real local Supabase checks passed: 15 profile/skill cases, seven workflow API cases, six archiving API cases, and one two-user browser exchange. See [local Supabase verification](docs/verification/local-supabase-2026-12-07.json).

PGlite models Auth/Storage schemas and executes through one connection. Simulated browser tests exercise UI behavior with intercepted responses. Neither establishes real email delivery, Storage HTTP authorization, backend persistence through the live API, or independent concurrent-session behavior. Real local and shared-backend results remain separately dated in [Testing](docs/testing.md).

The December 7 hosted browser workflow passed **12/12** manual checkpoints with two ordinary test accounts. Teacher credits changed **3 → 4** and learner credits **3 → 2**; the corresponding ledgers persisted after reload. The used test listing was archived while its completed exchange remained intact. SQL confirmed unchanged total credits and unchanged balances for other members. The [hosted verification record](docs/verification/hosted-workflow-2026-12-07.json) identifies the retained test history and verification limits. This run used a local frontend connected to hosted Supabase.

### Residual Risks & Operational Boundaries

- **Deferred features:** Video verification and public playback, chat, scheduling, payments, variable pricing, and expanded dispute outcomes are outside the selected MVP. The private legacy-video bucket does not imply a current upload workflow.
- **Release acceptance:** Environment-specific hosted email/Storage/concurrency/admin-write acceptance, local concurrent archive/request behavior, backup restoration, and full accessibility verification remain separate checks. See [outstanding verification](docs/testing.md#outstanding-verification).
- **Off-platform lesson delivery:** Skill sessions take place outside the application, so settlement relies on honest teacher completion, learner confirmation, and administrator no-payment dispute mediation (`Close without payment`).
- **Server-side admin provisioning:** Administrator privileges (`app_metadata.is_admin`) must be granted server-side via the Supabase Dashboard, service-role Admin API, or SQL Editor; existing sessions must sign out and sign back in (or refresh) for updated JWT claims to take effect.
- **Hosted Auth email rate limits & allowlists:** Password recovery and confirmation emails depend on Supabase Auth URL allowlist configuration (`/reset-password`) and hosted Auth email rate limits (custom SMTP is recommended for production volume).

---

## 6. Contributing

1. Create a feature branch from `main` and submit changes via pull request.
2. Run `npm run lint`, `npm test`, `npm run test:database`, `npm run test:e2e`, and `npm run build` before requesting review.
3. Never commit `.env*` credentials (other than `.env.example` and `.env.e2e.example`), `.local-supabase/` state, `.local-deliverables/`, or raw Playwright traces/screenshots.
4. Any schema changes must preserve the ordered SQL deployment model and be documented in [Database Deployment](docs/database-deployment.md).
