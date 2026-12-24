---
title: 'FF-10: Register with email, log in, log out, protected pages'
type: 'feature'
created: '2026-12-24'
status: 'done'
review_loop_iteration: 0
followup_review_recommended: true
context:
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-10-email-signup-and-login.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/index.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
warnings: ['oversized']
deferred:
  - summary: >-
      Design stage update needed: failed-request and Retry notice (Login, Registration, Mode Select, session check) and the session-check failure screen.
    evidence: |-
      bmad-ux of FF-10; parts of DESIGN.md `## Components`.
    severity: low
  - summary: >-
      Design stage update needed: Login field errors, busy states of Login, Registration and Log out, and the Mode Select browser banner need their own headings or bullets.
    evidence: |-
      bmad-ux of FF-10; DESIGN.md K1–K6.
    severity: low
  - summary: >-
      Design stage update needed: request-failure and Retry states and their copy are missing from the behaviour layer.
    evidence: |-
      bmad-ux of FF-1; _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md, State Patterns.
    severity: low
  - summary: >-
      Sessions have no server-side expiry or cleanup of abandoned rows.
    evidence: |-
      FF-15 adds the 10-minute idle limit; a copied token works until logout or the next login on that browser.
    severity: medium
  - summary: >-
      No test shows that login verifies a dummy hash for an unknown email.
    evidence: |-
      A timing test would be brittle; registration already reveals existing emails.
    severity: low
baseline_revision: 'd2ed866dcbebb6911d5599b2f89102c0f5aec7b2'
---

<intent-contract>

## Intent

**Problem:** The game has no Accounts: nobody can register, log in or log out, and no page or API route is protected.

**Approach:** Add an own auth module (Accounts and server-side sessions in PGlite, Argon2id), shared request/response schemas, and the Login page, Registration form and placeholder Mode Select in the game web app. Release 1 is local only: no mail server, no Docker.

## Boundaries & Constraints

**Always:**
- Account: email, optional password hash, Verified flag (false), Display Name (nullable for later onboarding); open to later additions.
- Sessions live in the database; the cookie is HttpOnly, SameSite=Lax, path `/`, no Expires/Max-Age, `Secure` when the request is HTTPS. Only a hash of the token is stored.
- Passwords are stored only as Argon2id hashes, 8–128 characters, rejected when on a common-password list (case-insensitive).
- Email is trimmed and lower-cased, unique. Display Name is trimmed, 3–20 characters, unique ignoring case, no control or invisible characters.
- Every `/api` route requires a session unless it is declared public; public: health, register, login, Display Name availability.
- An `/api` request with an `Origin` header of another origin is rejected (403).
- Request and response schemas live in `packages/shared` and are used by both sides.
- Other modules get the current Player only from the auth module.
- All user-facing text is in `apps/game/src/strings.ts`; the API returns error codes, not sentences.
- No API response holds another Player's email or password hash.
- Forms work by keyboard alone; WCAG 2.1 AA contrast.

**Never:** email sending or verification, password reset, Google sign-in, age/terms acceptance, idle logout, rate limits, profanity filter, Account deletion, gameplay, UI component library, authentication framework, Docker, mail server.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Register | valid data | Account and session created, Mode Select with Display Name | N/A |
| Duplicate email | existing email, any letter case | "An account with this email already exists — log in or reset your password." | no Account |
| Name taken | existing name, other case | "That name is taken." (also on field blur) | no Account |
| Name length | 2 or 21 characters | "Use 3–20 characters." | no Account |
| Weak password | under 8, over 128, or common | field error | no Account |
| Concurrent register | same email or name twice at once | one succeeds, the other gets the field error | no 500 |
| Login | correct email and password | session, requested page opens | N/A |
| Bad login | unknown email or wrong password | "Email or password is incorrect." | same status and body for both |
| Protected page | no session, any non-public path | Login page; after login that path opens | unsafe `next` values go to `/` |
| Protected API | no, unknown or logged-out cookie | 401 | N/A |
| Logout | logged in | session row deleted, cookie cleared, Login page; Back shows Login | N/A |
| Cross-origin | foreign `Origin` | 403, nothing changes | N/A |
| Server unreachable | fetch fails | message with a retry, form input kept | no crash |

</intent-contract>

## Code Map

Paths are under `sources/forge-first-project/` (branch `userstory/ff-10-email-signup-login`).

- `apps/api/src/app.ts` -- `buildApp({database, staticDir, logger})`; health route; SPA not-found handler (keep)
- `apps/api/src/db/{client,schema}.ts`, `apps/api/drizzle/` -- `openDatabase()` in memory for tests, `migrateDatabase`; `schema.ts` holds only `appMeta`; create the migration with `npm run db:generate -w @holiday-invaders/api`
- `apps/api/src/app.test.ts` -- patterns: `app.inject`, in-memory database
- `apps/game/src/App.tsx` -- `DeviceGate` wraps the shell; banner to move; `browser/BrowserBanner.tsx` reuse unchanged
- `apps/game/src/{strings.ts,theme.css}` -- copy and tokens
- `apps/game/src/App.test.tsx` -- expects the title heading and banner on the shell; adapt (needs a mocked `fetch`)
- `apps/game/vite.config.ts` -- proxy is the string shorthand, which in Vite rewrites `Host`; set `changeOrigin: false` or the Origin check rejects dev requests
- `packages/shared/src/index.ts` -- only `HealthResponse`
- `tsconfig.base.json` -- `erasableSyntaxOnly`, `.ts` import extensions; the API runs TypeScript directly on Node 24.19.0

## Tasks & Acceptance

**Execution:**
- `packages/shared/{package.json,src/index.ts}` -- zod schemas and types for register, login, availability, current Player, error codes; shared field rules -- one contract
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/` -- `accounts` (unique email, unique `lower(display_name)`) and `sessions` (token hash, account, cascade) plus generated migration -- data model
- `apps/api/src/auth/*` -- Argon2id (`@node-rs/argon2`), common-password list (`@zxcvbn-ts/language-common`), sessions with `@fastify/cookie`, routes, `currentPlayer(request)`, default-protect and Origin hooks, dummy verify for unknown emails, login/register replace the previous session of the cookie, `Cache-Control: no-store` -- auth module
- `apps/api/src/app.ts` -- register the auth module before other routes, mark health public -- protection by default
- `apps/game/src/theme.css` -- tokens `TK1` `TK2` `TK3` `TK4` `TK5` and the styles for panel, fields, buttons, links, errors and 2px accent focus ring -- design
- `apps/game/src/pages/LoginPage.tsx` -- screen `K1.1`, title `K1.2`, panel `K1.3`, labelled fields `K1.4`, Log in with busy state `K1.5`, Register link `K1.6`, generic form error `K2.1`, the existing banner `K3.1` -- Login
- `apps/game/src/pages/RegisterPage.tsx` -- screen, title, panel `K4.1`, fields `K4.2`, Show/Hide `K4.3`, hint `K4.4`, Register with busy state `K4.5`, Log in link `K4.6`, field errors linked to fields with focus on the first invalid one `K5.1`, name availability on blur -- registration
- `apps/game/src/pages/ModeSelectPage.tsx` -- screen and panel `K6.1`, Display Name heading `K6.2`, Log out `K6.3`, banner -- placeholder home
- `apps/game/src/{App.tsx,api.ts,router.ts,strings.ts}` -- history-based routes `/login`, `/register`, everything else protected with `?next=`; session check on load, on navigation and on page restore; logged-in visitors of `/login` and `/register` go on -- protected pages
- `apps/game/vite.config.ts`, `README.md` -- keep the browser `Host` in the dev proxy; describe accounts -- dev mode works
- `apps/api/src/**/*.test.ts`, `apps/game/src/**/*.test.tsx` -- cover every matrix row -- tests

**Acceptance Criteria:**
- Given valid data, when a visitor registers, then they are logged in and see Mode Select with their Display Name and Log out.
- Given no session, when a protected page is opened, then the Login page is shown, and after login the requested page opens.
- Given a logged-in Player, when they log out, then protected pages show the Login page again.
- Given a new `/api` route with no public mark, when it is called without a session, then it answers 401.
- Given the production build, when the Login page loads, then it needs well under the 7.5 MB that 20 Mbps delivers in 3 seconds.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T6 |
| `K1.2` | T6 |
| `K1.3` | T6 |
| `K1.4` | T6 |
| `K1.5` | T6 |
| `K1.6` | T6 |
| `K2.1` | T6 |
| `K3.1` | T6 |
| `K4.1` | T7 |
| `K4.2` | T7 |
| `K4.3` | T7 |
| `K4.4` | T7 |
| `K4.5` | T7 |
| `K4.6` | T7 |
| `K5.1` | T7 |
| `K6.1` | T8 |
| `K6.2` | T8 |
| `K6.3` | T8 |
| `TK1` | T5 |
| `TK2` | T5 |
| `TK3` | T5 |
| `TK4` | T5 |
| `TK5` | T5 |

## Spec Change Log

- 2026-12-24, archive drift check (code wins): DESIGN.md gained `K2.2`, `K7.1`, `K7.2` and the disabled state of `K6.3`. Beyond the ticket's rules the code also normalises password and Display Name to NFC, collapses repeated spaces in a Display Name, requires a visible letter, number, symbol or punctuation mark in it, caps login input (email 254, password 1024 characters) and fails a request after 15 seconds. The ticket FF-10 was not updated (accepted risk).

## Review Triage Log

### 2026-12-24 — Review pass
- verdicts: 53 findings — high 0, medium 11, low 36, false 6, maybe-false 0
- findings:
  - `[medium]` `[patch]` Blind: safeNext throws on "//" and similar — new URL wrapped in try/catch; test values added.
  - `[medium]` `[patch]` Blind: paths starting with "//" read as a host — address appended to the origin; test added.
  - `[medium]` `[patch]` Blind: page restore unmounts Login/Registration and drops input — only Mode Select is hidden now; test added.
  - `[low]` `[patch]` Blind: requests have no timeout — AbortSignal.timeout(15 s).
  - `[low]` `[reject]` Blind: emoji with U+FE0F or U+200D refused in names — the spec forbids invisible characters; allowing emoji sequences adds rules.
  - `[low]` `[patch]` Blind: combining-mark-only and repeated-space names pass — spaces collapsed, a visible character required. Fullwidth look-alikes left as is (rare).
  - `[medium]` `[patch]` Blind: passwords not Unicode-normalised — NFC in the shared schemas and common-list check; test added.
  - `[low]` `[patch]` Blind: login accepts any length — caps on email (254) and password (1024).
  - `[medium]` `[defer]` Blind: sessions have no server-side end — FF-15.
  - `[low]` `[reject]` Blind: HTTPS behind a proxy needs trustProxy — Release 1 is local, no proxy.
  - `[low]` `[reject]` Blind: error handler flattens 4xx to invalid_input — the web app never sends oversized or wrong-type bodies.
  - `[low]` `[patch]` Blind: API 404 shape depends on a game build — handler registered always.
  - `[false]` `[reject]` Blind: duplicate-email text points to missing reset — the ticket requires this exact sentence; reset is FF-12.
  - `[false]` `[reject]` Blind: nameless Player gets an empty heading — no path creates such an Account yet.
  - `[low]` `[reject]` Blind: other tabs keep showing a logged-out Player — the next navigation or request corrects it.
  - `[low]` `[reject]` Blind: Show/Hide button and busy state are terse for screen readers — label text comes from DESIGN.md; aria-controls is set.
  - `[low]` `[patch]` Blind: dummy hash made lazily — made at module load.
  - `[medium]` `[patch]` Edge: safeNext throws — as above.
  - `[medium]` `[patch]` Edge: "//" address crashes — as above.
  - `[low]` `[patch]` Edge: NUL in login email gives 500 — refused with 400; test added.
  - `[low]` `[patch]` Edge: request never answered — timeout, as above.
  - `[medium]` `[patch]` Edge: restored form loses input — as above.
  - `[low]` `[reject]` Edge: /register/ and /Login are treated as protected — typed by hand only; fix adds path rules.
  - `[medium]` `[patch]` Edge: NFC/NFD password mismatch — as above.
  - `[low]` `[patch]` Edge: first unknown-email login slower — as above.
  - `[low]` `[patch]` Edge: Alt+click taken over by in-app navigation — altKey ignored.
  - `[medium]` `[patch]` Gap: dev proxy Host untested — apps/game/vite.config.test.ts added.
  - `[low]` `[defer]` Gap: dummy verify for unknown emails untested — a timing test would be brittle.
  - `[low]` `[patch]` Gap: late session-check answer untested — test added.
  - `[low]` `[patch]` Gap: re-check failure keeps Mode Select untested — test added.
  - `[low]` `[patch]` Gap: late name-availability answer untested — test added.
  - `[low]` `[patch]` Gap: Display Name Unicode rules and email length untested — test added.
  - `[low]` `[patch]` Gap: 500 answers a code only untested — test added.
  - `[low]` `[patch]` Gap: banner on Mode Select untested — test added.
  - `[low]` `[patch]` Gap: focus on Login and Mode Select and on mouse down untested — test added.
  - `[low]` `[patch]` Gap: next on the Log in link and modified clicks untested — test added.
  - `[medium]` `[patch]` Gap (other): safeNext throws — as above.
  - `[low]` `[reject]` Intent: web tests use a fake API, none joins web and real API — covered by the manual run in the built-in browser; Playwright is not part of this story (epic architecture, first slice).
  - `[low]` `[reject]` Intent: 3 s load and contrast have no automated check — bundle is 96 KB gzipped; contrast of the colour pairs was checked at design time.
  - `[false]` `[reject]` Intent: every protected path shows Mode Select — it is the only protected page in this story.
  - `[low]` `[defer]` Design: failed-request notice has no DESIGN.md part — Design stage update.
  - `[low]` `[defer]` Design: session-check failure screen has no DESIGN.md state — Design stage update.
  - `[low]` `[defer]` Design: Log out disabled state not in K6.3 — Design stage update.
  - `[low]` `[defer]` Design: Login field errors have no DESIGN.md state — Design stage update.
  - `[low]` `[defer]` Design: Login busy state has no heading — Design stage update.
  - `[low]` `[defer]` Design: Registration busy state has no heading — Design stage update.
  - `[low]` `[defer]` Design: Mode Select banner has no heading — Design stage update.
  - `[low]` `[patch]` Design: Login does not validate on blur — email checked on blur and submit; test added.
  - `[low]` `[reject]` Design: empty Registration field not reported on blur — reported on submit; an error on an untouched field is noise.
  - `[low]` `[defer]` Design: failed-request states are not in EXPERIENCE.md — Design stage update.
  - `[false]` `[reject]` Design: Login omits Google, Forgot password and legal links (FF-14, FF-12, FF-13) — outside this story by the ticket; recorded as open deviations.
  - `[false]` `[reject]` Design: Registration omits age/terms acceptance and rate-limit message (FF-13, FF-16) — outside this story by the ticket; recorded as open deviations.
  - `[false]` `[reject]` Design: Mode Select is a placeholder (FF-15 and later Epics) — outside this story by the ticket; recorded as open deviations.

## Design Notes

Server sessions have no expiry yet: the cookie ends with the browser, and FF-15 adds the 10-minute idle limit. Age and terms acceptance from EXPERIENCE.md's Registration form belong to FF-13; Google and "Forgot password?" to FF-14 and FF-12.

New copy (EXPERIENCE.md has none): "Enter a valid email address.", "Enter your email.", "Enter your password.", "Use at least 8 characters.", "Use at most 128 characters.", "That password is too common.", "Something went wrong. Try again.", "Retry". A name with invisible characters shows "Please choose a different name.".

## Implementation Notes

- Implements epic-ADR1 (Fastify, Drizzle), epic-ADR2 (own auth, Argon2id), epic-ADR3 (Account model), epic-ADR6 (shared contract, default-protected routes).
- Open design deviation: `Login page — Google, "Forgot password?", legal links, throttle and Google messages` — later stories FF-14, FF-12, FF-13, FF-16.
- Open design deviation: `Registration form — 16+ and Terms acceptance, rate-limit message` — FF-13 and FF-16.
- Open design deviation: `Mode Select — header standing, tiles, loading and error states, verify banner; idle logout` — placeholder only; FF-11, FF-15 and later Epics.
- Design Auditor checked: TK1, TK2, TK3, TK4, TK5 — forge-first-project/README.md@55f4c4da8bca230c150d5be593fbec094fa2c244, forge-first-project/apps/api/drizzle/meta/_journal.json@da040380900796f1e186973dc8ad87bde6943ec3, forge-first-project/apps/api/package.json@8fc7065ee7f5f216f36c81fa6efbf93b3c7126f3, forge-first-project/apps/api/src/app.ts@557c0a00a8c2cd23959ffdbbb8eac4e83bdb6688, forge-first-project/apps/api/src/db/schema.ts@1fac7fb9151faaa40090c62482ad750564080a2e, forge-first-project/apps/game/package.json@24173726f3409eec0a039243e6ecad5cf826668c, forge-first-project/apps/game/src/App.test.tsx@a435fc2f998718cac222e88aaa4b5c5123183764, forge-first-project/apps/game/src/App.tsx@54adab268ec8d4b72efb039d1c1bce36e5f1b7f4, forge-first-project/apps/game/src/strings.ts@62925c5bb91166a3ec9ceb88b75176dd6d837a83, forge-first-project/apps/game/src/theme.css@0ab8c133fa05b31549583512fb49f16e7fcdf618, forge-first-project/apps/game/vite.config.ts@69f5436ee67c8534bbfcf095e6c06c833b06caf1, forge-first-project/package-lock.json@8bb97538eccc864a2f701aa83f05e89493e8385a, forge-first-project/packages/shared/package.json@ad5ba28f62b9cb8891ead959b01d8d3cb9d936fc, forge-first-project/packages/shared/src/index.ts@b561e5dcbe541e07e9e2edd027dd2bf3a3cf6a63, forge-first-project/apps/api/drizzle/0001_accounts.sql@110f1022fe65b82ce2efc71f84f9c033065857d4, forge-first-project/apps/api/drizzle/meta/0001_snapshot.json@3806b1b10251d9bbb7eee069974fbddc88f75e60, forge-first-project/apps/api/src/auth/auth.test.ts@8c44d118f5f70040298edd8c8e91e59f1c3f61ae, forge-first-project/apps/api/src/auth/current-player.ts@5dd36ae00a8f4594de0ef329bc7e16cc0b014174, forge-first-project/apps/api/src/auth/index.ts@77c88b6156e33b118cbe90bd4e70c997ef985457, forge-first-project/apps/api/src/auth/password.ts@edea1b4d87ad8b65da561063b3a12e803aa9f279, forge-first-project/apps/api/src/auth/routes.ts@73af44c12a5b5f0eeede5db8acf08cb738a3231f, forge-first-project/apps/api/src/auth/sessions.ts@ff2c455f15e5a43abb524a7cd5a6f5aafeaff9e7, forge-first-project/apps/game/src/api.ts@041dbcb393c1f66ca07355c6407929976b863dc5, forge-first-project/apps/game/src/pages/LoginPage.tsx@773a34a089f05f58ea5aa22fcb0ce8fe2c52c589, forge-first-project/apps/game/src/pages/ModeSelectPage.tsx@1d0323c228a5c6ccb45c97a6d77d97d763fabff2, forge-first-project/apps/game/src/pages/RegisterPage.tsx@bb72c41971c05c96f563562812f4dc59754f8588, forge-first-project/apps/game/src/pages/pages.test.tsx@254a7035df5459e8287dff280222a604f14fed27, forge-first-project/apps/game/src/pages/parts.tsx@5abaae3989d373c33250f8362a6103d411ec90a3, forge-first-project/apps/game/src/pages/useFocusField.ts@2ea34c942f023656c98a4417098ea0a0a6014f84, forge-first-project/apps/game/src/router.ts@743810b77f1e38b999395cb549964e455ec6ee61, forge-first-project/apps/game/src/session.ts@81bd6a4043e829e241f18a2e4255a86fb3a7a48a, forge-first-project/apps/game/src/test/fakeApi.ts@cffe37402fb9464fce779bfba68a8b92da26d2f1, forge-first-project/apps/game/vite.config.test.ts@7c7e2c002ec6efb945b617a72fe86d767e45179a, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@9fae5526d75a097fde6eefe3cfdeb9b8930834ef (bmad-build-auto, run 2026-12-24T15:00)

## Verification

**Commands (in `sources/forge-first-project`):**
- `npm test` -- expected: all pass
- `npm run build` -- expected: no type errors, game builds
- Start the API with a temporary `DATABASE_DIR` and drive register, me, logout, login, 401 and 403 over HTTP and in a browser -- expected: as the matrix says

## Auto Run Result

Status: done

**Summary.** Email registration, login, logout, protected pages and API routes, placeholder Mode Select, unsupported-browser banner moved to Login and Mode Select.

**Files (sources/forge-first-project).** `packages/shared` (schemas, error codes); `apps/api` (`src/auth/`, schema, migration `0001_accounts`, app wiring); `apps/game` (pages, router, session, API client, strings, styles, dev proxy, tests); `README.md`, lockfile.

**Review.** 53 findings; rows, patches, rejections and reasons are in the Review Triage Log. Patched: 0 high, several medium (crash on "//" addresses, lost form input on page restore, password normalisation, untested dev proxy) and low items. Deferred: see `deferred`.

**Follow-up review recommended: true** — the patches to session re-check, address parsing and the password and Display Name schemas were not reviewed independently.

Design stage update deferrals: failed-request states, missing DESIGN.md headings, EXPERIENCE.md request-failure states.

Open design deviations (also in Implementation Notes):
- Open design deviation: `Login page — Google, "Forgot password?", legal links, throttle and Google messages` — later stories FF-14, FF-12, FF-13, FF-16.
- Open design deviation: `Registration form — 16+ and Terms acceptance, rate-limit message` — FF-13 and FF-16.
- Open design deviation: `Mode Select — header standing, tiles, loading and error states, verify banner; idle logout` — placeholder only; FF-11, FF-15 and later Epics.

**Verification.** `npm test`: 146 passed, 8 files. `npm run build`: typecheck and build pass (JS 96 KB gzipped). Real server on a temporary database over HTTP: register, me, duplicate 409, foreign origin 403, logout, old cookie 401, wrong password 401, login, unknown API 404. Built-in browser: protected path to Login, register, back to that path, logout, protected page shows Login, `?next=//` login lands on `/`.

**Residual risks.** Not checked in real Chrome, Edge, Firefox or Safari, with a screen reader, or over real HTTPS.
