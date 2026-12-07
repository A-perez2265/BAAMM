# Testing

## Commands

```sh
npm ci
npm run lint
npm test
npm run test:database
npm run test:e2e:install  # One-time Chromium installation
npm run test:e2e
npm run build
npm audit --audit-level=high
```

`npm test` runs all five service/utility modules. Database tests run repository SQL in disposable PostgreSQL without remote credentials or Docker. Browser regression starts an isolated local server and simulates backend responses. See [Browser testing](browser-testing.md) for configuration and live-test prerequisites.

## Current local results

Executed December 7, 2026, based on `1e91ec7006e9199884cbc791da9552fea453e7c1` with an uncommitted `package-lock.json` update. `npm audit fix` updated compatible resolved dependencies; `package.json`, application source, and database SQL were unchanged by that update. The [verification record](verification/local-regression-2026-12-07.json) identifies the tested lockfile by SHA-256 and records the generated database/browser case outcomes. Environment: Node 24.3.0 and npm 11.4.2.

| Check | Actual result | Status | Scope |
| --- | --- | --- | --- |
| Dependency audit after updates | Zero vulnerabilities reported after `npm audit fix`; registry audit reconfirmed zero findings | PASS | Known dependency advisories at execution time; not a complete application security assessment |
| `npm run lint` | Completed without errors | PASS | Static analysis |
| `npm test` | All five service/utility modules passed | PASS | Simulated Supabase responses; includes ten supplemental profile/skill cases |
| `npm run test:database` | 16/16 cases passed; all 11 SQL files applied | PASS | Single-connection PGlite with fixture Auth/Storage schemas; no independent concurrent sessions |
| `npm run test:e2e` | 25/25 Chromium checks passed | PASS | Real UI with synthetic sessions and simulated Supabase responses |
| `npm run build` | Production bundle generated; main JavaScript chunk 579.77 kB, 163.76 kB gzip | PASS with warning | Existing default 500 kB chunk warning remains |
| Real local Supabase verification | 15/15 profile/skill cases, 7/7 workflow API cases, 6/6 archiving API cases, and 1/1 two-user browser scenario passed | PASS | Docker-backed localhost only; [December 7 verification](verification/local-supabase-2026-12-07.json) |
| Hosted Supabase configuration inspection | Recovered to Healthy; 29/29 read-only security and archiving assertions passed after an initial PostgreSQL 28P01 connection failure | PASS, configuration only | [December 7 hosted preflight](verification/hosted-preflight-2026-12-07.json); no shared data changes |
| Hosted browser workflow | 12/12 manual checkpoints passed with two ordinary accounts, exact one-credit settlement, archiving, and signed-out route protection | PASS | Real hosted Supabase with local Vite frontend; [December 7 workflow record](verification/hosted-workflow-2026-12-07.json) |
| GitHub Actions for the dependency update | Not executed for these local changes | NOT RUN | No push performed |

### Dependency versions

| Package | Previous locked version | Updated locked version |
| --- | --- | --- |
| `react-router` | 7.18.4 | 7.18.7 |
| `react-router-dom` | 7.18.4 | 7.18.7 |
| `eslint` | 10.14.0 | 10.16.0 |
| `@eslint/config-array` | 0.23.5 | 0.23.7 |
| `cross-spawn` | 7.0.6 | 7.1.2 |
| `minimatch` | 10.2.6 | 11.0.10 |
| `brace-expansion` | 5.0.12 | 5.1.4 |
| `set-cookie-parser` | 2.7.2 | 2.7.3 |

The pre-update audit reported six affected dependency entries: one critical, two high, and three moderate. The updated dependency graph also adds `@isaacs/nonrecursive-glob-match` 1.1.0 and adjusts optional peer-dependency metadata. Zero reported vulnerabilities applies to the recorded dependency graph and advisory snapshot; future advisories require a new audit.

## Real local Supabase follow-up

On December 7, the existing Docker-backed stack at `http://127.0.0.1:54321` was started without resetting its volumes. Schema inspection found the required hardening objects but no `skills.archived_at` column or `remove_skill` function. A public-schema snapshot was saved to ignored local storage, and only `skill_archiving.sql` was applied to that local database. Hosted Supabase was not changed.

The real profile/skill suite passed 15 cases and verified cleanup of its three generated accounts. The API workflow passed seven cases covering authentication, safe profiles, exact one-credit settlement, replay, independent concurrent confirmations, competing last-credit requests, transactional dispute closure, a confirmation/dispute race, and private Storage HTTP access. The two-user browser workflow passed with persisted teacher/learner balances and dashboard ledger changes. Six additional API cases verified archiving ownership, protected columns, retained history, active-query exclusion, new-request rejection, continued settlement of an existing exchange, and deletion of an unused listing.

The [sanitized local verification record](verification/local-supabase-2026-12-07.json) contains timestamps, SQL and lockfile hashes, case outcomes, fixture policy, and browser balance changes. Dedicated workflow accounts and their exchange/dispute/Storage history remain in the local environment; credentials and raw browser artifacts remain ignored. Local email confirmation is disabled, so these results do not establish public email delivery or password recovery. The archived-listing checks do not test concurrent removal/request races.

## Current hosted availability

The initial December 7 inspection reached the shared project configured by the application but reported **Unhealthy**. A read-only SQL attempt failed with PostgreSQL error `28P01`, `password authentication failed for user "postgres"`. A subsequent inspection reported **Healthy**, and the same query returned 29/29 passing security and skill-archiving configuration assertions. No restart, credential reset, or schema change was performed by this testing session; the underlying cause was not established. This preflight phase changed no shared records or credentials. The later authorized runtime workflow is recorded separately below.

Additional read-only endpoint diagnostics returned HTTP 526 from the Auth health endpoint and HTTP 401 with `Secret API key required` from REST root metadata. These responses do not establish the cause of the SQL authentication failure or predict the later authenticated application workflow. The [hosted preflight record](verification/hosted-preflight-2026-12-07.json) preserves both the initial failure and the successful configuration follow-up.

## Current hosted workflow

On December 7, two dedicated ordinary accounts completed a manual browser exchange against shared Supabase using the local frontend at port 5174. All 12 recorded checkpoints passed: authenticated sessions, ordinary-user administrator denial, listing creation and reload, exact-listing discovery, request submission, persisted teacher acceptance, teacher completion, learner confirmation, refreshed dashboards, SQL integrity checks, history-preserving archiving, and signed-out route protection.

Teacher credits changed **3 → 4** and learner credits **3 → 2**. Their earned/spent ledger totals increased by one in the corresponding roles. SQL returned exactly one matching completed exchange, with total credits unchanged at 31 and the non-test profile balance digest unchanged. The teacher then removed the used test listing: it disappeared from My Skills, exact-title discovery and the public portfolio, while SQL retained its archived skill row and completed exchange without further balance changes.

The two accounts, archived listing, completed exchange and one-credit transfer remain in the shared project. Both application sessions were signed out. No hosted schema migration, administrator promotion, password reset, balance reset, or unrelated-record mutation was performed. The [workflow verification record](verification/hosted-workflow-2026-12-07.json) contains the expected/actual checkpoint results, tested lockfile hash and numerical before/after evidence without credentials. Account creation preceded the recorded workflow; public email confirmation and recovery delivery were not verified. The local frontend origin does not establish an externally deployed frontend.

## Outstanding verification

- Verify public signup and confirmation email delivery, recovery redirects, private Storage delivery, concurrent sessions, and administrator dispute writes in the intended hosted acceptance environment before claiming those outcomes there.
- Verify backup restoration and independently reproduce installation in an appropriate environment.
- Record accessibility and performance acceptance separately. Existing mobile/browser assertions and a successful build do not establish full accessibility compliance or load capacity.

## Historical results November 3 2026

The table below records the initial implementation verification. Later Docker, CI and shared-database results are recorded in the sections that follow and in [Shared Supabase acceptance](hosted-acceptance.md). Historical NOT RUN entries do not override those later results.

The source baseline is `8084334` with uncommitted implementation changes. Machine-readable verification records include the tested input hashes; the baseline commit alone does not identify those changes.

| Check | Expected result | Actual result | Status | Evidence |
| --- | --- | --- | --- | --- |
| Static analysis | No ESLint errors | Completed without errors | PASS | `npm run lint` |
| Service/utility regression | All five modules pass | Profiles/skills, recovery, discovery/exchanges, filters and suggestions passed | PASS | [Executable assertions](../tests/discovery-and-exchanges.mjs) and other `npm test` modules |
| Browser regression | Existing UI checks and account/discovery integration pass | 24/24 checks passed with simulated backend | PASS | [Browser verification record](verification/browser-2026-11-03.json) |
| SQL setup, authorization and integrity | Documented SQL order and role/state rules succeed | 15/15 cases passed in disposable PostgreSQL | PASS | [Database verification record](verification/database-2026-11-03.json) |
| Production compilation | Application bundle generated | Build succeeded; bundle exceeds the default size-warning threshold | PASS with warning | `npm run build` |
| Dependency audit | No high/critical findings at CI threshold | Compatible updates removed three high findings; six moderate lint-toolchain findings remain | REVIEW | Registry-backed audit recorded November 3 |
| Workflow configuration | Valid YAML and build dependencies | Parsed locally; references valid lint/test/browser/database jobs | PASS, static only | [CI configuration](../.github/workflows/ci.yml) |
| Hosted end-to-end workflow | Real signup through confirmation and persisted dashboard updates | Not executed in this verification cycle | NOT RUN | [Deployment acceptance](database-deployment.md#post-deployment-verification) |
| Concurrent transactions | Correct simultaneous confirmation/dispute/last-credit outcomes | Separate-session races not executed | NOT RUN | [Database test scope](../tests/database-security.mjs) |
| Hosted email and Storage HTTP | Correct recovery redirects and private object delivery | Not executed in this verification cycle | NOT RUN | [Deployment acceptance](database-deployment.md#post-deployment-verification) |
| GitHub Actions execution for these changes | Required jobs pass on the reviewed PR | Changes have not been pushed; no hosted run is claimed | NOT RUN | [CI configuration](../.github/workflows/ci.yml) |

## Historical Docker-backed Supabase verification

After synchronization to merged `main` at `7e994b9`, the local Supabase upgrade and integration checks passed with the recorded Storage compatibility fix:

| Check | Actual result | Evidence |
| --- | --- | --- |
| Real Auth/Data API profiles and skills | 15/15 passed; generated account cleanup verified | [Local verification record](verification/local-supabase-2026-11-03.json) |
| Exchange/dispute/concurrency/Storage APIs | 7/7 passed, including independent concurrent requests and private HTTP downloads | [Local verification record](verification/local-supabase-2026-11-03.json) |
| Real two-user browser workflow | Listing → discovery → request → acceptance → completion → confirmation → refreshed balances/ledger passed | [Local verification record](verification/local-supabase-2026-11-03.json) |

See [Local Supabase testing](local-supabase-testing.md) for reproducible commands, fixture retention and verification limits. These local results do not change the NOT RUN status of hosted acceptance above.

## Historical shared Supabase deployment verification

PR #34 merged after six automated CI checks passed; its optional manual live job was skipped. The shared migration completed on November 3, 2026, and all 23 read-only configuration checks passed. Aggregate record counts and the digest of every profile's credit balance matched the pre-upgrade snapshot. The video bucket is private.

The manual two-session shared-backend browser walkthrough also passed all eleven recorded checkpoints. An administrator acted as teacher and a dedicated ordinary learner was denied administrator access. Listing creation, discovery, request, acceptance, simulated completion, learner confirmation, dashboard reloads and sign-out protection succeeded. SQL confirmed one completed exchange, exact one-credit settlement and unchanged balances for other existing profiles.

See [Shared Supabase acceptance](hosted-acceptance.md) for procedures, the expected/actual result matrix and remaining acceptance cases. [Machine-readable evidence](verification/hosted-supabase-2026-11-03.json) records the migration hash and before/after values. Public signup/email, hosted private-video HTTP, hosted concurrency, administrator dispute writes and externally deployed frontend behavior remain outside this run.

## Historical browser navigation evidence follow-up

During PR #35, one offline browser case failed while capturing an element screenshot after profile navigation. The test could match the skill card on the old page before navigation completed. The corrected checks wait for the profile URL and profile-only Manage skills control before inspecting the portfolio. Six repeated desktop/mobile executions and ESLint passed locally; [the dated record](verification/browser-navigation-2026-11-03.json) identifies the source hash, original CI log and scope. Existing behavior assertions and the no-retry policy remain in place. The completed shared exchange and its balances were not modified by this simulated-backend test correction.

## Evidence boundaries

Browser checks run real React components with synthetic sessions and intercepted requests. They establish UI behavior and simulated reload persistence, not real login, RLS, database persistence, credit settlement or production accessibility compliance.

The database suite executes PostgreSQL statements, grants, RLS, triggers and functions. Fixture Auth/Storage schemas and injected claims isolate the test from hosted infrastructure. Failure-injection cases verify rollback of dispute creation and administrator resolution. The runtime uses one connection; it does not establish concurrent-session behavior or real JWT issuance.

Machine records contain scenario expectations, actual assertion outcomes, execution timestamps and input hashes. Raw screenshots, traces, console output and authentication state remain ignored local artifacts. Reports must be inspected and sanitized before publication.

Historical [test-matrix entries](TEST_MATRIX.md) and October reports retain their original execution scope. Code-inspection or inferred rows must not be represented as fresh hosted tests.

## Continuous integration

The workflow in [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs `lint`, `test` (all five service modules), `security-scan` (`npm audit --audit-level=high` + `service_role` leak grep), `browser` (offline Playwright regression), `database` (PGlite SQL regression), `local-supabase-security`, and `build` on every push and pull request targeting `main`. Browser and database jobs upload execution evidence.

The `local-supabase-security` job provisions an ephemeral Docker-backed local Supabase instance via the Supabase CLI, applies all 11 repository SQL files in documented order via `psql`, and executes `tests/test-security-suite.js` and `tests/test-auth.js` strictly against `127.0.0.1` using only the local `API_URL` and `ANON_KEY` (with service-role environment variables unset). The old manual `live-security` job and hosted `TEST_SUPABASE_*` inputs were removed from the workflow. Security/auth and local API runners reject hosted targets. The separate browser live runner defaults to localhost, but explicitly authorized non-local acceptance can use `E2E_ALLOW_HOSTED=1` with dedicated credentials and write opt-in; see [Browser testing](browser-testing.md#live-workflow).
