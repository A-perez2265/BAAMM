# SkillSwap project documentation

Updated December 7, 2026.

SkillSwap supports skill sharing through platform credits. Members receive three starting credits, earn one credit for a confirmed lesson taught, and spend one credit for a confirmed lesson received. Lessons take place outside the application. The implemented workflow covers account access, profiles, listings, teacher discovery, exchange requests, lesson confirmation, dashboard summaries, and dispute closure without payment.

## Setup and operation

| Document | Contents |
| --- | --- |
| [Installation and setup](../README.md#2-installation--setup-guide) | Prerequisites, environment configuration, ordered database setup, and local commands |
| [User guide](../README.md#3-user-guide) | Account access, profiles, skills, discovery, exchanges, and administrator dispute handling |
| [Database deployment](database-deployment.md) | Fresh setup, incremental upgrades, environment checks, and recovery considerations |
| [Skill archiving](skill-archiving.md) | Listing removal that preserves existing exchanges and credit history |
| [Password recovery](password-recovery.md) | Recovery flow, redirect configuration, and verification boundaries |

## Scope and technical design

| Document | Contents |
| --- | --- |
| [MVP specification](MVP_SCOPE.md) | Functional requirements, business rules, exchange states, acceptance criteria, and scope decisions |
| [Technical report](../README.md#4-technical-report) | Application layers, database objects, transactional functions, and CI configuration |
| [Architecture and security](architecture-and-security.md) | Data boundaries, authorization, credit integrity, risks, and operational limitations |
| [Profile and skill security](profile-skill-security.md) | Ownership rules, safe public fields, protected writes, and listing history |
| [Public text privacy](public-text-privacy.md) | Contact-detail validation and its limitations |

Video verification, public video playback, chat, scheduling, monetary payments, variable lesson pricing, and expanded dispute outcomes are outside the selected MVP. Retained legacy videos remain subject to private Storage access controls.

## Verification and limitations

The December 7 dependency update resolved the six findings observed before remediation. The updated dependency audit reports zero vulnerabilities. Lint, all five service modules, 16 database cases, 25 simulated browser checks, and the production build passed. The build retains a JavaScript bundle-size warning. Subsequent Docker-backed local verification passed 15 profile/skill cases, seven workflow API cases, six archiving API cases, and one two-user browser exchange. A subsequent shared-backend browser run passed 12 manual checkpoints with two ordinary accounts, including one-credit settlement, dashboard persistence, history-preserving archiving, and signed-out route protection.

| Document | Contents |
| --- | --- |
| [Testing and current results](testing.md) | December 7 results, dependency versions, dated historical results, and outstanding checks |
| [Local regression record](verification/local-regression-2026-12-07.json) | Dependency-update regression snapshot, lockfile hash, and audit summary |
| [Real local Supabase record](verification/local-supabase-2026-12-07.json) | Auth/API/Storage/concurrency, skill archiving, and two-user browser outcomes |
| [Browser testing](browser-testing.md) | Simulated UI regression and separately configured live workflow |
| [Local Supabase testing](local-supabase-testing.md) | Real local Auth, API, concurrency, Storage, and browser procedures |
| [Shared Supabase acceptance](hosted-acceptance.md) | December 7 ordinary-user workflow and historical November 3 deployment evidence |
| [Hosted workflow record](verification/hosted-workflow-2026-12-07.json) | Twelve manual checkpoints, exact credit transfer, archived history, and unchanged non-test balances |
| [Historical test matrix](TEST_MATRIX.md) | Earlier scenario identifiers and evidence, including explicitly labeled inspection-based results |

Simulated UI results do not establish real authentication or backend persistence. The PGlite database suite runs through one connection and does not establish concurrent-session behavior. Hosted email delivery and recovery redirects, Storage HTTP access, concurrent requests, administrator dispute writes, backup restoration, and full accessibility compliance require their own acceptance evidence. See [outstanding verification](testing.md#outstanding-verification).

## Team and project records

Project tracking: [BAAMM Jira board](https://baamm-tamusa.atlassian.net/jira/software/projects/SCRUM/boards/1). Source repository: [BAAMM on GitHub](https://github.com/A-perez2265/BAAMM).

The following contribution areas are supported by repository history. Examples identify implemented work and documentation without assigning exclusive ownership of shared features.

| Team member | Contribution areas | Repository examples |
| --- | --- | --- |
| Amber | Authentication and administrator security, automated CI, test documentation, and installation/user/technical guides | [Administrator authorization](https://github.com/A-perez2265/BAAMM/commit/35e9a8e), [local Supabase CI](https://github.com/A-perez2265/BAAMM/commit/7f45ba6), [project guides](https://github.com/A-perez2265/BAAMM/commit/45bf770) |
| Augustine Perez | Exchange requests, incoming responses, completion and confirmation, dispute integration, and dashboard integration | [Incoming requests](https://github.com/A-perez2265/BAAMM/commit/78cc111), [completion and confirmation](https://github.com/A-perez2265/BAAMM/commit/0f1d777), [dashboard integration](https://github.com/A-perez2265/BAAMM/commit/80ceee9) |
| Ben | Teacher discovery, search filters, tag suggestions, keyboard interaction, and search interface refinements | [Search filters and tests](https://github.com/A-perez2265/BAAMM/commit/4503ca3), [stored tag suggestions](https://github.com/A-perez2265/BAAMM/commit/977d535), [keyboard navigation](https://github.com/A-perez2265/BAAMM/commit/9f6a623) |
| Mallory Sorola | Profiles and skill management, avatars and recovery interface, backend hardening, regression evidence, and history-preserving listing removal | [Profiles and skills](https://github.com/A-perez2265/BAAMM/commit/c0e6c43), [authorization and transactions](https://github.com/A-perez2265/BAAMM/commit/7a8da2f), [skill archiving](https://github.com/A-perez2265/BAAMM/commit/92a13fa) |
| Mario Rodriguez | Dashboard metrics, credit summaries, transaction-history presentation, and activity-feed behavior | [Contribution summary](../MARIO_CONTRIBUTIONS.md), [authored ownership record](https://github.com/A-perez2265/BAAMM/commit/55977c0), [dashboard integration](https://github.com/A-perez2265/BAAMM/commit/80ceee9) |

### Implementation history

| Record | Scope |
| --- | --- |
| [Milestone implementation overview](milestone-3-overview.md) | November 3 integration, security changes, and environment-specific results |
| [Change inventory](milestone-3-change-inventory.md) | File-level explanation for the recorded implementation baseline |
| [Milestone readiness record](milestone-3-readiness.md) | Historical feature coverage and coordination status |
| [Retrospective draft](milestone-3-retrospective.md) | November 3 engineering observations and proposed actions; team discussion and approval remain unrecorded |

Historical records describe their dated baselines. Current dependency and regression results are maintained in [Testing](testing.md).
