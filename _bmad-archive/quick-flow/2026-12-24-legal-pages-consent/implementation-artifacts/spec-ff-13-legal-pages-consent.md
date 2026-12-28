---
title: 'FF-13: Privacy Notice, Terms, age confirmation and Account menu'
type: 'feature'
created: '2026-12-24'
status: 'done'
baseline_revision: 'bd3a58ad96d2159a582f1f033860fc5f1bc219c0'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
warnings: ['oversized']
deferred:
  - summary: >-
      The draft Privacy Notice lacks items a legal review is likely to ask for (session and link tokens, saved emails, controller entity, recipients, restriction and portability).
    evidence: |-
      apps/game/src/pages/legal.ts; legal review is due before the Public Release (OQ-15b).
    severity: low
  - summary: >-
      The API request log records client IP addresses, which the notice ties to rate limits only.
    evidence: |-
      apps/api/src/server.ts runs Fastify with logger true. Settle with FF-16 (rate limits).
    severity: low
  - summary: >-
      A new LEGAL_VERSION does not ask existing Accounts to accept again, and a tab left open records the newer version.
    evidence: |-
      The server writes its own LEGAL_VERSION; no login check reads acceptances.
    severity: low
---

<intent-contract>

## Intent

**Problem:** Accounts can be created with no age confirmation and no Terms or Privacy acceptance, there are no legal pages, and Mode Select has only a bare Log out button. Separately, `npm test` once failed 1 of 237 tests after FF-12.

**Approach:** Add public draft Privacy Notice and Terms of Use pages, two required confirmations on registration with a stored acceptance record, and an Account menu on Mode Select. Find the cause of the unstable test and fix it.

## Boundaries & Constraints

**Always:** Release 1 is local only; legal texts are drafts and say all Release 1 data is deleted when the MVP ends. The acceptance record (version, time) is written in the same transaction as the Account; the version comes from the server. Legal pages need no session, work with one, and open in a new tab from the Login page, Registration form and Account menu, so the form keeps its input. The Privacy Notice lists: email, Display Name, Google account identifier, password hash, age and Terms acceptance records, Checkpoints, scores, Run records, rejected-submission logs, moderation flags, Admin audit entries naming the Player, IP addresses used for rate limits, first-party usage events; why; how long (Run records and rejected-submission logs 90 days; rate-limit IPs at most 24 hours; acceptance records and moderation flags as long as the Account; Admin audit entries 24 months, pseudonymised after deletion; Account data until deletion or 24 months of inactivity; everything deleted when the MVP ends); the legal basis; the Admin contact. The Admin contact is a placeholder constant (`privacy-admin@example.com`). User-facing copy is externalized. Only the session cookie; no third-party requests, analytics or cookie banner.

**Never:** No Delete account (FF-17), no Onboarding step or Google (FF-14), no rate limits or profanity filter (FF-16), no idle logout (FF-15), no UI component library, no edits to design files, no automatic deletion of existing accounts or of anyone's `data/` folder, nothing under `D:/Projects/nextGenAutomation-e2e`, no push.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Register with both confirmations | valid fields, both true | 201; one acceptance row with version and time | none |
| A confirmation missing | false or absent, either or both | 400; no Account, session, acceptance row or email | field errors `age_required` / `terms_required`, fields marked, focus to first invalid |
| Not a boolean true | "true", 1 | 400 as above | same |
| Email or name already taken | both true | 409; no extra acceptance row | existing errors |
| Legal page | `/privacy` or `/terms`, with or without session | page shown, no redirect | shown also when the API is unreachable |
| Account menu | Enter/Space on "Account"; Esc | opens; Esc closes and focuses "Account" | failed Log out shows retry notice inside the menu |

</intent-contract>

## Code Map

All paths under `sources/forge-first-project`.

- `packages/shared/src/index.ts` -- `errorCodes`, `registerRequestSchema`, `fieldErrorsSchema`
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/` -- tables; migrations via `npm run db:generate -w @holiday-invaders/api`
- `apps/api/src/auth/routes.ts` -- `/api/auth/register`
- `apps/api/src/auth/*.test.ts` -- register bodies (`DANA`) need the two flags; `password-reset.test.ts` uses `vi.waitFor` with its 1 s default
- `apps/game/src/App.tsx`, `router.ts` -- routing and public paths
- `apps/game/src/pages/{RegisterPage,LoginPage,ModeSelectPage,parts}.tsx`, `strings.ts`, `theme.css`
- `apps/game/src/test/fakeApi.ts`, `apps/game/src/**/*.test.tsx` -- tests that register or press Log out
- `e2e/*.spec.ts`, `playwright.config.ts`, `vitest.config.ts`, `README.md`

## Tasks & Acceptance

**Execution:**
- `packages/shared/src/index.ts` -- add `confirmAge` and `acceptTerms` (literal true, errors `age_required`, `terms_required`) to the register schema and field errors; export `LEGAL_VERSION`, `MINIMUM_AGE`, `ADMIN_CONTACT`
- `apps/api/src/db/schema.ts` + new migration -- `acceptances` table (account id with cascade delete, version, accepted at)
- `apps/api/src/auth/routes.ts` -- insert Account and acceptance in one transaction
- `apps/game/src/pages/RegisterPage.tsx`, `parts.tsx` -- checkboxes `K1.1`, `K1.2`, legal links `K1.3`, field errors `K2.1`
- `apps/game/src/pages/parts.tsx`, `LoginPage.tsx` -- shared new-tab legal links `K3.1`
- `apps/game/src/pages/AccountMenu.tsx`, `ModeSelectPage.tsx` -- button `K4.1`; menu `K5.1` with name `K5.2`, contact `K5.3`, links `K5.4`, Log out `K5.5`, failure notice `K6.1`
- `apps/game/src/pages/LegalPage.tsx`, `legal.ts`, `App.tsx`, `router.ts` -- `/privacy` and `/terms`: screen `K7.1`, heading `K7.2`, draft note `K7.3`, sections `K7.4`
- `apps/game/src/theme.css` -- `TK1` `--spacing-legal-width: 720px` and the styles of the new parts
- `apps/game/src/**/*.test.tsx`, `apps/api/src/auth/*.test.ts` -- update existing tests; cover every matrix row
- `e2e/` -- update existing specs; add a spec for consent, legal links in a new tab keeping input, Account menu by keyboard, only the session cookie
- `vitest.config.ts` or the unstable test -- fix the cause of the timing failure
- `README.md` -- acceptance records, legal pages, how to reset the database to remove older test accounts, placeholder contact

**Acceptance Criteria:**
- Given the registration form without both confirmations, when it is submitted, then no Account is created and the missing fields are marked.
- Given a new Account, when its records are checked, then the accepted version and timestamp are stored.
- Given a visitor without a session with a partly filled form, when a legal link is opened, then the page shows in a new tab and the form keeps its input.
- Given Mode Select, when the Account menu is used with the keyboard only, then every item is reachable and Esc closes it.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T4 |
| `K1.2` | T4 |
| `K1.3` | T4 |
| `K2.1` | T4 |
| `K3.1` | T5 |
| `K4.1` | T6 |
| `K5.1` | T6 |
| `K5.2` | T6 |
| `K5.3` | T6 |
| `K5.4` | T6 |
| `K5.5` | T6 |
| `K6.1` | T6 |
| `K7.1` | T7 |
| `K7.2` | T7 |
| `K7.3` | T7 |
| `K7.4` | T7 |
| `TK1` | T8 |

## Spec Change Log

- 2026-12-24 (archive drift check, code wins; ticket not written): accounts from before this story are not removed by code, the README describes the database reset; the age confirmation has no field of its own, the acceptance row (version, time) implies it; the Admin contact is a placeholder; the menu also moves with arrow keys.

## Review Triage Log

### 2026-12-24 — Review pass
- verdicts: 24 findings — high 0, medium 1, low 17, false 6, maybe-false 0
- findings:
  - `[low]` `[patch]` (blind) notice describes features not built yet — added a sentence saying so
  - `[low]` `[defer]` (blind) IP addresses in the request log — see deferred
  - `[low]` `[defer]` (blind) notice omits session and token data — see deferred
  - `[low]` `[defer]` (blind) notice lacks standard legal content — see deferred
  - `[low]` `[defer]` (blind) no re-acceptance and stale-tab version — see deferred
  - `[false]` `[reject]` (blind) age confirmation not recorded — an acceptance row exists only when `confirmAge` was literal true; the intent asks for version and time
  - `[low]` `[reject]` (blind) legal pages have no links onward — they open in their own tab by design
  - `[low]` `[patch]` (blind) no document title on legal pages — title set per page
  - `[false]` `[reject]` (blind) device gate on legal pages — the minimum viewport applies to every page of this desktop game
  - `[low]` `[patch]` (blind) "asks the API for nothing" comment wrong — comment corrected
  - `[low]` `[patch]` (blind) arrow keys dead after opening the menu — handled on the Account button
  - `[low]` `[reject]` (blind) no close on outside click — the design asks for Esc; fix adds listeners
  - `[low]` `[reject]` (blind) retry drops focus — same as the shared retry notice before this change
  - `[false]` `[reject]` (blind) checkboxes lack required — matches the text fields; errors are linked and announced
  - `[medium]` `[patch]` (blind) clicked checkbox leaves focus in the password field — click now focuses the box
  - `[low]` `[patch]` (blind) README ignores MAIL_DIR — wording fixed
  - `[low]` `[patch]` (blind) `document` shadows the global — renamed
  - `[low]` `[patch]` (edge) arrow keys on the Account button — same fix as above
  - `[low]` `[reject]` (edge) trailing slash on legal paths — other routes behave the same
  - `[low]` `[defer]` (edge) stale tab records a newer version — see deferred
  - `[low]` `[patch]` (verification gap) boxes locked while sending was untested — test added
  - `[false]` `[reject]` (intent) older test accounts not removed by code — the intent says by resetting the database, documented in README
  - `[false]` `[reject]` (intent) contrast not measured — measured in this run, 5.1:1 or higher on the panel
  - `[false]` `[reject]` (design) Delete account missing — belongs to FF-17; recorded as a deviation

## Implementation Notes

- Open design deviation: `Account menu — Delete account` — built by FF-17, not in this story.
- Design Auditor checked: K1, K2, K3, K4, K5, K6, K7, TK1 — forge-first-project/README.md@727c47efd81ac178ee00fdec15004ef955ea23a6, forge-first-project/apps/api/drizzle/0004_graceful_the_twelve.sql@0de0e6bc9a90f68ac39521648e559baee35c0824, forge-first-project/apps/api/drizzle/meta/0004_snapshot.json@b0b5725c990da428f1413ee202be5079edb22d1c, forge-first-project/apps/api/drizzle/meta/_journal.json@eb5223495ea095bd8a167f1462b73af5d53b1dfc, forge-first-project/apps/api/src/auth/auth.test.ts@558f7bcf2d949fde6d69de2850688a155726f067, forge-first-project/apps/api/src/auth/password-reset.test.ts@4643f92de3fed60577b714d4024acbbf37100730, forge-first-project/apps/api/src/auth/routes.ts@b6d16736c88ac07024dc1e8c556bd00c9f46db25, forge-first-project/apps/api/src/auth/verification.test.ts@2480a05dd021c02ffbecbd8c19a67c9cd4e67c02, forge-first-project/apps/api/src/db/schema.ts@287b1381651e33e64e4cb898ccffe33fff9a0c9b, forge-first-project/apps/api/src/server.test.ts@3a621ccd8e316f2878d48c0e7a3f0fc32c71ae8f, forge-first-project/apps/game/src/App.test.tsx@e3928cd33823f6c5cb60bb8adb2d6825a835838c, forge-first-project/apps/game/src/App.tsx@ecbb09699a426dfd066ac9c09f4f70ff4dad3548, forge-first-project/apps/game/src/pages/AccountMenu.tsx@d1a30233633550026d64bffd540cc697352411c5, forge-first-project/apps/game/src/pages/LegalPage.tsx@a14f9f24dbe9944d9639c5cdb1f531d1ab7d9980, forge-first-project/apps/game/src/pages/LoginPage.tsx@c570cd0763c0e8f6ef6317d444667c5d86200806, forge-first-project/apps/game/src/pages/ModeSelectPage.tsx@2bf46f1cb0966a395a13b51ecdf70edb395e2ece, forge-first-project/apps/game/src/pages/RegisterPage.tsx@d9157fef4a681a7300c8c6a56aea72b56bd3ce38, forge-first-project/apps/game/src/pages/legal.ts@9660e7700c2f6169e2c11b37c99d50f21417b278, forge-first-project/apps/game/src/pages/pages.test.tsx@6ab89d505920c9e9d9bfb2f3763474a98e898da1, forge-first-project/apps/game/src/pages/parts.tsx@991e5450b9a91931291cb136aa0aa37b7136f05a, forge-first-project/apps/game/src/pages/password-reset.test.tsx@d62b84f3dfb305cd2718078fd9d952a0bef55199, forge-first-project/apps/game/src/pages/verification.test.tsx@5b5d4da1e2fa28ef695240cd440a115e40b47bd4, forge-first-project/apps/game/src/router.ts@3f564ff4a67b0e65adcb797347e121be94da259a, forge-first-project/apps/game/src/strings.ts@5d6e40f8e53511bd710a85f5a1e3f862519ba99c, forge-first-project/apps/game/src/theme.css@78bfb94ea054d842536789f9db96b3ba6395df58, forge-first-project/e2e/consent-and-account.spec.ts@b23c9e41fe5964a9b9f2537103b7ec71a423f8fa, forge-first-project/e2e/email-verification.spec.ts@5fad12145289fbd2bd04a88fe7700f718a71a724, forge-first-project/e2e/password-reset.spec.ts@a8fb46d78949749e575bfc56b934d315b121b747, forge-first-project/packages/shared/src/index.ts@fa76d20c44022f112f738be5ae0976afecf56636, forge-first-project/scripts/setup.test.ts@00542adde9620dced0f201ca5cb6f9e914be1491, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@bad56528612e02976028d9fcc9fe786dca98f3b2 (bmad-build-auto, run 2026-12-24T18:00)

## Verification

Run in `sources/forge-first-project`.

**Commands:**
- `npm test` -- expected: all pass, repeatedly
- `npm run build` -- expected: success
- `npm run test:e2e` -- expected: all pass

## Auto Run Result

Status: done

**Summary:** draft Privacy Notice and Terms pages, two required confirmations with a stored acceptance record, Account menu on Mode Select, and fixes for unstable tests. Implemented by one subagent; review patches applied directly.

**Files (in `sources/forge-first-project`):** `packages/shared` (flags, version, contact); `apps/api` (`acceptances` table, migration `0004`, register transaction); `apps/game` (registration checkboxes, legal links, `AccountMenu.tsx`, `LegalPage.tsx`, `legal.ts`); tests, `e2e/consent-and-account.spec.ts`, README.

**Unstable tests:** reproduced on the untouched baseline under load: `server.test.ts` "starts and answers the health check" (6 of 6 paired runs) and `password-reset.test.tsx` "opens from Login and confirms the request" (1 of 6). Fixed both causes and hardened short mail waits and the resend-cooldown window. Which one was the single failure seen after FF-12 is unknown.

**Review:** patched 1 medium and the low findings marked above; follow-up review recommended: false. Deferred: see frontmatter.

**Design deviations:**
- Open design deviation: `Account menu — Delete account` — built by FF-17.

**Verification:** `npm test` 274/274; `npm run build` passes; `npm run test:e2e` 3/3; real run against a temporary server: refusals create no mail, acceptance row stored, legal tab keeps form input, menu by keyboard, only the `session` cookie, no other host.

**Residual risks:** legal texts are unreviewed drafts; the Admin contact is a placeholder; accounts created earlier stay until the database is reset.
