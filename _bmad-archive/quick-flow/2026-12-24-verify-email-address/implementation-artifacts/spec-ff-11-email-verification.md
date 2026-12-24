---
title: 'FF-11: Verify the email address'
type: 'feature'
created: '2026-12-24'
status: 'done'
baseline_revision: '860b74e213168bb003f403f7aae6f9cda5ebb73f'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/index.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/index.md'
warnings: ['oversized']
deferred:
  - summary: >-
      Design stage update needed: EXPERIENCE.md lists "Email sent." as a toast; DESIGN.md K2.1 and the code keep it in the banner.
    evidence: |-
      Initiative EXPERIENCE.md, Component Patterns, Toast; Design stage update (bmad-ux) of FF-1.
    severity: low
  - summary: >-
      Design stage update needed: EXPERIENCE.md asks for a brief spinner on the verification landing; DESIGN.md K4.2 and the code show a text line.
    evidence: |-
      Initiative EXPERIENCE.md, State Patterns, Email verification landing; Design stage update (bmad-ux) of FF-1.
    severity: low
  - summary: >-
      Design stage update needed: the resend failure state is not described in EXPERIENCE.md.
    evidence: |-
      Initiative EXPERIENCE.md, State Patterns, Mode Select; DESIGN.md K3.1; Design stage update (bmad-ux) of FF-1.
    severity: low
  - summary: >-
      Design stage update needed: the failed-request state of the verification landing is not described in EXPERIENCE.md.
    evidence: |-
      Initiative EXPERIENCE.md, State Patterns, Email verification landing; DESIGN.md K7.1; Design stage update (bmad-ux) of FF-1.
    severity: low
---

<intent-contract>

## Intent

**Problem:** A new Account can never become Verified: no verification email is sent and there is no page to open its link on.

**Approach:** On registration save a verification email to a local mail folder and print its link; add a verification landing page, a Link expired page and a resend banner on Mode Select.

## Boundaries & Constraints

**Always:** Link is single-use, valid 24 h; only a SHA-256 hash of the token is stored (epic ADR2). Mail folder and delivery method come from configuration, with defaults so an existing `.env` keeps working. Link base address comes from configuration, never from request headers. API routes need a session unless declared public (epic ADR6). Copy exactly as in EXPERIENCE.md. Registration succeeds even if the email cannot be written.

**Never:** Mail server, SMTP, Docker. Rate limits (FF-16), password reset (FF-12), Leaderboard or score logic. Verifying by GET request. UI component library. Editing design files.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Register | valid data | Account unverified; one mail file; link printed; Mode Select shows banner and "Email sent to the test inbox on this computer." | mail write fails: still 201, no note |
| Open link | fresh token | Account Verified; "Email verified — play a mode to join the Leaderboard."; Continue (session) or Log in | request fails: Retry |
| Bad link | used, expired, unknown or missing token | Link expired page; "Log in to resend" or Continue + resend hint | No error expected |
| Resend | unverified, no resend in last 60 s | new mail; "Email sent."; "You can resend in Ns." | mail write fails: error shown, cooldown released |
| Resend again | within 60 s | 429 with seconds left; no mail | banner counts down |
| Resend when verified | verified | no mail; banner goes away | No error expected |

</intent-contract>

## Code Map

All paths are in the code repository `sources/forge-first-project`.

- `apps/api/src/config.ts` -- `loadConfig`, `required()`; add mail settings and `appUrl`
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/` -- tables; migrations via `npm run db:generate`
- `apps/api/src/auth/sessions.ts` -- `hashToken` pattern, `findSessionPlayer` selects the Player
- `apps/api/src/auth/routes.ts`, `index.ts` -- routes, `PUBLIC`, `registerAuth`
- `apps/api/src/app.ts`, `server.ts` -- `buildApp` options and wiring
- `packages/shared/src/index.ts` -- error codes, `playerSchema`, request schemas
- `apps/game/src/App.tsx`, `router.ts`, `session.ts`, `api.ts`, `strings.ts`, `theme.css` -- routing (logged-in Players are redirected off public pages), client
- `apps/game/src/pages/` -- `ModeSelectPage.tsx`, `RegisterPage.tsx`, `parts.tsx` (`FormScreen`, `AppLink`, `RetryNotice`)
- `apps/game/src/test/fakeApi.ts`, `apps/api/src/auth/auth.test.ts`, `scripts/dev.mjs`, `.env.example`, `README.md`

## Tasks & Acceptance

**Execution:**
- `apps/api/src/config.ts`, `.env.example`, `scripts/dev.mjs` -- optional `MAIL_DELIVERY` (`folder` only), `MAIL_DIR` (`data/mail`), `APP_URL` (`http://HOST:PORT`; dev uses DEV_PORT)
- `apps/api/src/mail/` -- `createMailer(config)` writing one `.eml` per message and printing the link
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/` -- `email_tokens` (hash, account, purpose, expiry), `accounts.verification_resent_at`
- `apps/api/src/auth/` -- issue token and send on register; public `POST /api/auth/verify-email`; `POST /api/auth/resend-verification`; `verified` in the Player
- `apps/api/src/app.ts`, `server.ts` -- pass mailer and `appUrl`
- `packages/shared/src/index.ts` -- `verified`, `verificationEmailSent`, `retryAfterSeconds`, codes `link_invalid`, `resend_cooldown`, verify request schema
- `apps/game/src/pages/ModeSelectPage.tsx` with banner -- rows `K1.1` `K1.2` `K1.3` `K2.1` `K2.2` `K3.1`
- `apps/game/src/pages/VerifyEmailPage.tsx` -- rows `K4.1` `K4.2` `K5.1` `K5.2` `K7.1`; sends the token once (StrictMode)
- `apps/game/src/pages/LinkExpiredPage.tsx` -- rows `K6.1` `K6.2` `K6.3`
- `apps/game/src/App.tsx`, `router.ts`, `session.ts`, `api.ts`, `strings.ts`, `theme.css`, `RegisterPage.tsx` -- routes `/verify-email` and `/link-expired` open with or without a session
- `apps/api/src/**/*.test.ts`, `apps/game/src/pages/*.test.tsx`, `test/fakeApi.ts` -- cover the matrix
- `e2e/`, `playwright.config.ts`, `package.json` -- `npm run test:e2e` reading the mail folder, installed Chrome, temporary folders
- `README.md` -- mail folder and settings

**Acceptance Criteria:**
- Given a new registration, when the Player opens the link from the mail folder, then the Account is Verified and Mode Select has no banner.
- Given a used link or one older than 24 hours, when it is opened, then the Link expired page is shown.
- Given a resend just made, when the Player looks at the banner, then resending is blocked for 60 seconds.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T7 |
| `K1.2` | T7 |
| `K1.3` | T7 |
| `K2.1` | T7 |
| `K2.2` | T7 |
| `K3.1` | T7 |
| `K4.1` | T8 |
| `K4.2` | T8 |
| `K5.1` | T8 |
| `K5.2` | T8 |
| `K6.1` | T9 |
| `K6.2` | T9 |
| `K6.3` | T9 |
| `K7.1` | T8 |

## Spec Change Log

- 2026-12-24 (archive drift check, code wins): the cooldown applies to resends only; several links can be live and using one voids the others; the resend hint on Link expired shows to an unverified Player only; after a reload the countdown appears on the next press of Resend.

## Review Triage Log

### 2026-12-24 — Review pass
- verdicts: 48 findings — high 0, medium 0, low 44, false 4, maybe-false 0
- findings:
  - `[low]` `[patch]` blind: verified Player on Link expired is told to resend from a banner that is gone — hint now shown only to an unverified Player
  - `[low]` `[reject]` blind: unreachable session check counts as logged out on link pages — only with the server failing between two requests; needs extra branching
  - `[low]` `[patch]` blind: IPv6 or wildcard HOST breaks the default APP_URL — localAddress() maps wildcards to localhost and brackets IPv6
  - `[low]` `[patch]` blind: busy DEV_PORT makes links name the wrong port — vite strictPort: true
  - `[low]` `[reject]` blind: a failed registration email is silent — the design shows the note only on success; Resend is on screen
  - `[low]` `[reject]` blind: email_tokens rows are never cleaned up — negligible at local scale; cleanup adds code
  - `[low]` `[reject]` blind: cooldown after a 429 is not announced — K2.2 asks for no announcement per tick; fix adds live-region logic
  - `[low]` `[reject]` blind: focus is lost when Resend becomes disabled — button stays keyboard-operable; same pattern as existing buttons
  - `[false]` `[reject]` blind: banner stays after verification in another tab — EXPERIENCE says it is removed on the next load
  - `[low]` `[reject]` blind: retry after a lost response shows Link expired — needs a lost response; fix keeps used tokens
  - `[low]` `[reject]` blind: success page does not name the verified Account — needs two Players and one link; new copy
  - `[low]` `[reject]` blind: mailer has no own tests and can leave a .tmp file — mailer is covered through the API tests; .tmp is ignored by readers
  - `[low]` `[reject]` blind: raw token appears in the request log — the ticket prints the link to the same console; revisit before real delivery
  - `[low]` `[patch]` edge: IPv6 HOST stops startup — as the IPv6 row above
  - `[low]` `[patch]` edge: wildcard HOST in links — as the IPv6 row above
  - `[low]` `[patch]` edge: Vite moves to another port — vite strictPort: true
  - `[low]` `[reject]` edge: retry after lost response — as the blind row
  - `[low]` `[patch]` edge: resend hint for verified Player — as the first row
  - `[low]` `[reject]` edge: unreachable session on link pages — as the blind row
  - `[low]` `[patch]` edge: late resend answer after logout restores the Player on screen — onVerified now re-reads the session
  - `[low]` `[reject]` edge: concurrent failed send makes the loser count down — needs a write failure and two simultaneous requests
  - `[low]` `[reject]` edge: expired or unsent token rows accumulate — as the cleanup row
  - `[low]` `[reject]` edge: cooldown not shown after reload — server still refuses and the click starts the countdown; fix adds public surface
  - `[low]` `[patch]` gap: session refresh after verification untested — test holds an unverified /me and expects a second check
  - `[low]` `[patch]` gap: dev link address untested — devAppUrl() extracted and tested
  - `[low]` `[patch]` gap: 401 on resend untested — test added
  - `[low]` `[patch]` gap: safeNext for link pages untested — two cases added
  - `[low]` `[patch]` gap: note across logout untested — test added
  - `[low]` `[patch]` gap: late verify answer untested — test added
  - `[low]` `[patch]` gap: clock-based countdown untested — test added
  - `[low]` `[patch]` gap: IPv6 HOST — tests added for the default APP_URL
  - `[low]` `[patch]` gap: wildcard HOST — tests added for the default APP_URL
  - `[low]` `[reject]` intent: countdown is component state only — as the reload row
  - `[low]` `[reject]` intent: cooldown is not in a rate-limit table (ADR7) — rate-limit counters are FF-16
  - `[low]` `[reject]` intent: some criteria are proven below the browser layer — each criterion has a passing test
  - `[low]` `[patch]` intent: default and dev link addresses untested — covered by the new config tests
  - `[low]` `[patch]` intent: verified Player gets the resend hint — as the first row
  - `[low]` `[reject]` intent: appearance is not tested — no visual tests in the project
  - `[false]` `[reject]` intent: nothing committed yet — the commit is the last step of the run
  - `[low]` `[defer]` design: "Email sent." is a banner line, EXPERIENCE says toast — Design stage update (bmad-ux) of FF-1 or FF-11
  - `[low]` `[defer]` design: checking state is a text line, EXPERIENCE says brief spinner — Design stage update (bmad-ux)
  - `[low]` `[reject]` design: running cooldown not shown after remount — as the reload row
  - `[low]` `[reject]` design: no "Too many requests" state — rate limits are FF-16
  - `[low]` `[reject]` design: DESIGN.md has no rate-limited state — rate limits are FF-16
  - `[false]` `[reject]` design: no reset-link variant of Link expired — reset links arrive with FF-12
  - `[false]` `[reject]` design: two success messages never show — the ticket says they are selected once scores and moderation supply data
  - `[low]` `[defer]` design: resend failure state missing in EXPERIENCE — Design stage update (bmad-ux)
  - `[low]` `[defer]` design: landing request-failed state missing in EXPERIENCE — Design stage update (bmad-ux)

## Design Notes

Several live links per Account are allowed; using one deletes all of that Account's verify tokens. The cooldown applies to resends, not to the registration email. The score and hidden variants of the verified message exist as strings and a selector called with "no score, not hidden".

## Implementation Notes

- Open design deviation: `K6.3` — the resend hint shows only to an unverified Player; a verified one has no banner to resend from.
- Open design deviation: `Component Patterns / Toast (Mode Select)` — "Email sent." stays in the banner, as `K2.1` has it.
- Open design deviation: `State Patterns / Email verification landing / Loading` — a text line instead of a spinner, as `K4.2` has it.
- Design Auditor checked: K1, K5, K6 — forge-first-project/.env.example@19aeeb9e53322583103dc720ebf1e94a3717c72a, forge-first-project/README.md@253e8315bffa00771419c9cf4d348672c1960be0, forge-first-project/apps/api/drizzle/0002_medical_vector.sql@13ad33d7e9f47f9d4894945a13d6aa6e43fb72d5, forge-first-project/apps/api/drizzle/meta/0002_snapshot.json@20d184ecfc52e50c21a06f32b4f7551f01679b3a, forge-first-project/apps/api/drizzle/meta/_journal.json@3b55542a61ce78055ac7b310e19cc443f1c44891, forge-first-project/apps/api/src/app.test.ts@a4285b6e8221e63a11f6fc28fb2f6762390e0c67, forge-first-project/apps/api/src/app.ts@8a35de52ff62300a191177cb99bf0269fcc5ddb8, forge-first-project/apps/api/src/auth/auth.test.ts@9bd676f6fab95b9e9627728da7b5f66c863cd01a, forge-first-project/apps/api/src/auth/index.ts@3ed16161283d95b3f331f070984908cab191aaf4, forge-first-project/apps/api/src/auth/routes.ts@4cd674d269f0ca103be158a0287045bd7301486a, forge-first-project/apps/api/src/auth/sessions.ts@041049722235d112738453102095410653c57586, forge-first-project/apps/api/src/auth/verification.test.ts@d2b7aa5209a82e45bfaa0a342e3189501ec88454, forge-first-project/apps/api/src/auth/verification.ts@1f0e1963151d7d252ec05e0cc104c74d473b7f11, forge-first-project/apps/api/src/config.ts@0adc92a3e138ee725c3633d983f3e5027c5deeac, forge-first-project/apps/api/src/db/schema.ts@57bf05ed9ff928ca677167cbc035dcab020fd163, forge-first-project/apps/api/src/mail/index.ts@820efed32bb9272444280a372f6557cc569c0a39, forge-first-project/apps/api/src/server.test.ts@cd937bf92e8562b9fd8dbbd197ddbad272c63436, forge-first-project/apps/api/src/server.ts@fbd49d1c7a21c5a044d635102d1a309577e1d76a, forge-first-project/apps/game/src/App.tsx@6d69b90e3c5c45bd10c33cae4ba046e61f8e7338, forge-first-project/apps/game/src/api.ts@63d77247be1720ee844cfe879d603221e404576b, forge-first-project/apps/game/src/pages/LinkExpiredPage.tsx@2f76b7a4353d60683a888a18b4faf1cab9688cb0, forge-first-project/apps/game/src/pages/ModeSelectPage.tsx@aa7ed5e4926b6aa99311b6a06c8dc8a403f441e9, forge-first-project/apps/game/src/pages/RegisterPage.tsx@9d1b79111e869ae001135f8a0ea659e639869494, forge-first-project/apps/game/src/pages/VerifyEmailBanner.tsx@4765edc593446371f4c3e960638d8ce6b344ffbe, forge-first-project/apps/game/src/pages/VerifyEmailPage.tsx@f54c33e1990f11302e26bf4957d4c74023980458, forge-first-project/apps/game/src/pages/pages.test.tsx@52b4d605b6c177192a91c5553e33ff31b651157d, forge-first-project/apps/game/src/pages/parts.tsx@adc26d2214f5b023b3045b1d45f13b93c3da8897, forge-first-project/apps/game/src/pages/verification.test.tsx@ece59131bea19f39f4c4d4e75ddcf128acef9217, forge-first-project/apps/game/src/router.ts@78a580a8e8e971361d92f41d26b3c7c638694fad, forge-first-project/apps/game/src/session.ts@57368cd80ca087c77b5dc731babcd9d55850969e, forge-first-project/apps/game/src/strings.ts@262227d7de4a19c55d8e7cfce1b8c105a82174d7, forge-first-project/apps/game/src/test/fakeApi.ts@4f8ec1b49d8cb931f009e3c334db01a70794ea79, forge-first-project/apps/game/src/theme.css@b97a526319f28907a46f4799974ba3a3a77f0120, forge-first-project/apps/game/vite.config.ts@d99dd7c67c4f505658cd79918c13be1ed2b2a1fb, forge-first-project/e2e/email-verification.spec.ts@ef39b277f048bf87c0827a51e35b6187e89b4962, forge-first-project/package-lock.json@0ed7ca7bbb30d6a888e36b522b9627b355e75f4d, forge-first-project/package.json@a02ca26eb914993787a23b1dd08bf7af1bb17ec3, forge-first-project/packages/shared/src/index.ts@c3572e65e6d0c4a16f57a4aac9c32c0cdc197ed7, forge-first-project/playwright.config.ts@2c62bf7a4ab2aab928a26fbcea2cc6994a6cd5fa, forge-first-project/scripts/dev.mjs@61bcb7d11ec5efa528e5c8254ada073ab951bcbb, forge-first-project/tsconfig.json@63b9118493d7ee55075b920fcea3fa004a823461, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@6e7e299fb9263e4b06a1ccfabd944325cdc5dae1 (bmad-build-auto, run 2026-12-24T16:00)

## Verification

**Commands:**
- `npm test` -- all pass
- `npm run build` -- type check and build succeed
- `npm run test:e2e` -- verification flow passes against a temporary server

## Auto Run Result

Status: done

**Summary:** registration saves a verification email to the mail folder and prints its link; a landing page verifies the Account; a Link expired page and a resend banner with a 60 s cooldown were added.

**Files (code repository):**
- `apps/api/src/mail/index.ts` — writes `.eml` files
- `apps/api/src/auth/verification.ts`, `routes.ts` — tokens, verify, resend
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/0002_medical_vector.sql` — `email_tokens`, resend time
- `apps/api/src/config.ts`, `.env.example`, `scripts/dev.mjs`, `apps/game/vite.config.ts` — mail settings and link address
- `apps/game/src/pages/VerifyEmailPage.tsx`, `LinkExpiredPage.tsx`, `VerifyEmailBanner.tsx`, `App.tsx` — screens and routes
- `e2e/`, `playwright.config.ts`, `package.json` — `npm run test:e2e` (adds `@playwright/test`)

**Review:** 48 findings; every row and its reason is in the triage log. All patched rows are low; 4 design-file items deferred. Follow-up review recommended: false.

**Design deviations:**
- Open design deviation: `K6.3` — the resend hint shows only to an unverified Player; a verified one has no banner to resend from.
- Open design deviation: `Component Patterns / Toast (Mode Select)` — "Email sent." stays in the banner, as `K2.1` has it.
- Open design deviation: `State Patterns / Email verification landing / Loading` — a text line instead of a spinner, as `K4.2` has it.

**Design-file deferrals:** toast wording, landing spinner, resend failure state, landing failure state.

**Verification:** `npm test` 194 passed; `npm run build` succeeded; `npm run test:e2e` 1 passed; a scripted run against a temporary server showed register, mail file, console link, resend, 429, verify, reuse refused.

**Residual risks:** after a reload the Resend button looks enabled during a cooldown (the server still refuses); the link token appears in the request log; expired tokens are not cleaned up.
