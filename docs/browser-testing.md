# Browser testing

## Offline regression

```sh
npm run test:e2e:install  # One-time Chromium installation
npm run test:e2e         # Five smoke checks and twenty regression checks
npm run test:e2e:profiles # Regression project
npm run test:e2e:report  # Local HTML report
```

The runner starts an isolated application server at `http://127.0.0.1:4178` and refuses to reuse another server. Offline configuration uses placeholder credentials, synthetic sessions and intercepted backend requests. External requests are blocked. These tests do not create real accounts or modify hosted Supabase.

Smoke checks cover signed-out redirects, labelled login controls, HTML email validation and mobile overflow. Regression checks cover profile/skill forms, simulated persistence after reload/navigation, error recovery, duplicate submission controls, public-text validation, UI ownership, registration messaging, administrator denial and search behavior.

Simulated persistence does not establish real login, database persistence, RLS or credit integrity. [Database tests](testing.md) exercise SQL separately.

Sources: [profile/skill scenarios](../tests/e2e/profile-skills.spec.js), [account/discovery scenarios](../tests/e2e/account-and-discovery.spec.js), [network fixture](../tests/e2e/fixtures/mock-supabase.js).

## Generated reports

Each run generates ignored local artifacts:

- `playwright-report/`: HTML report, screenshots and failure traces.
- `test-results/browser-run/`: raw runner output.
- `test-results/browser-matrix.md` and `.json`: actual results, expectations, timestamps and base commit.
- `test-results/browser-evidence/`: synthetic request summaries and checkpoint screenshots.

The base commit alone does not identify uncommitted source. Recorded project results include source hashes where available. Traces can contain credentials or authentication state; inspect reports before sharing. Raw reports and screenshots are not repository source files.

## Live workflow

By default, `tests/e2e/exchange.live.spec.js` enforces a localhost-only `E2E_SUPABASE_URL` guard targeting a local Docker-backed Supabase instance (`npx supabase start` at `http://127.0.0.1:54321`) with two confirmed ordinary accounts. The learner requires at least one credit. Install the full 11-file schema (see [README](../README.md#step-3--configure-the-database)) or [hardening migration](database-deployment.md) first. Do not use service-role keys, administrator credentials or shared team accounts for browser tests. Setting `E2E_ALLOW_HOSTED=1` is required if explicitly authorized for non-local acceptance.

```sh
cp .env.e2e.example .env.e2e.local
# Configure dedicated test-project URL/public key and ordinary accounts.
# Enable E2E_CONFIRM_DATA_WRITES=yes only for an authorized test workflow.
npm run test:e2e:live
```

Live execution requires explicit dedicated credentials and data-write opt-in. Missing configuration fails before the server starts; a skipped live test is not a pass. Normal application environment files are not used for live-test configuration.

The test creates a Teacher listing, discovers it as the learner, sends a request, accepts and marks completion as the teacher, confirms as the learner and checks persisted dashboard balance/ledger changes. It starts with existing accounts and does not verify signup, email delivery, real instruction, disputes or simultaneous requests.

Runs use one worker and no automatic retry because confirmation spends a credit. Listings, exchanges and credit changes remain as test-environment audit history. Removing a listing referenced by an exchange archives it while preserving the exchange and its skill details; it does not delete the history. Authorize fixture retention and any environment reset before execution.

The automated live runner has been executed against Docker-backed Supabase. A separate manual two-session browser exchange walkthrough passed against shared Supabase on November 3, 2026, using an administrator acting as teacher and a dedicated ordinary learner. See [Shared Supabase acceptance](hosted-acceptance.md) for its procedure, actual results and scope limits. This manual result does not represent a hosted execution of the automated runner.

## Recorded local integration

The exchange workflow passed against Docker-backed Supabase on November 3, 2026. It used real local Auth and API calls, transferred one credit and verified persisted dashboard/ledger changes in independent browser sessions. See [the local verification record](verification/local-supabase-2026-11-03.json). The subsequent shared-backend manual walkthrough is recorded separately above.

## Current hosted manual acceptance

On December 7, 2026, two ordinary dedicated accounts passed 12 manual checkpoints through the local Vite frontend connected to shared Supabase. The workflow covered exact-listing discovery, request, acceptance, teacher completion, learner confirmation, persisted dashboards, administrator denial, referenced-listing archiving, and signed-out protected routes. Teacher credits changed 3 to 4 and learner credits 3 to 2; read-only SQL confirmed one completed exchange and unchanged non-test balances. The listing was archived through the UI with the exchange preserved. See [the dated hosted record](verification/hosted-workflow-2026-12-07.json).

This is a manual hosted run, not a hosted execution of the automated Playwright suite. Email delivery, direct hostile API calls, concurrency, administrator dispute writes and external frontend hosting remain separate checks. The dedicated accounts and completed test history remain in hosted Supabase.
