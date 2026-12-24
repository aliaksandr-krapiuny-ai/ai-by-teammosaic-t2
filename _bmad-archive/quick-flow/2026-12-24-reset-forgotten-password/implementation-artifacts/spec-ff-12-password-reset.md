---
title: 'FF-12: Reset a forgotten password'
type: 'feature'
created: '2026-12-24'
status: 'done'
baseline_revision: 'a579a76da808e85b617136622629d6dd58212b14'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-12-password-reset.md'
warnings: ['oversized']
deferred:
  - summary: >-
      Forgot password has no rate limit.
    evidence: |-
      FR-26 reset rate limits belong to FF-16.
    severity: low
  - summary: >-
      Design stage update needed: no busy state heading for Forgot password.
    evidence: |-
      bmad-ux update of FF-12, _bmad-output/userstory/planning-artifacts/design/DESIGN.md, Forgot password.
    severity: low
  - summary: >-
      Design stage update needed: no busy state heading for Set new password.
    evidence: |-
      bmad-ux update of FF-12, _bmad-output/userstory/planning-artifacts/design/DESIGN.md, Set new password.
    severity: low
  - summary: >-
      Design stage update needed: the failed-request state of Forgot password is not described.
    evidence: |-
      bmad-ux update of FF-1, _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md, State Patterns, Forgot password.
    severity: low
  - summary: >-
      Design stage update needed: the failed-request states of Set new password are not described.
    evidence: |-
      bmad-ux update of FF-1, _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md, State Patterns, Set new password.
    severity: low
---

<intent-contract>

## Intent

**Problem:** A Player who forgot the password cannot get back in, and an Account without a password cannot get one.

**Approach:** Add a "Forgot password?" page that emails a single-use 60-minute link into the local mail folder, a Set new password page that opens from it and logs the Player in, and a Link expired state that leads back to a prefilled request.

## Boundaries & Constraints

**Always:**
- The request answer (status, body, screen copy) is the same whether or not the Account exists, also when the email cannot be written; the response does not wait for the token or mail work.
- Confirmation copy exactly: "If an account exists for this email, we've sent a reset link." and "Email sent to the test inbox on this computer.".
- Link single-use, valid 60 minutes; only a SHA-256 hash of the token is stored.
- Reset tokens are never logged: not in the request log and not on the console. The link carries the token in the URL fragment (`/reset-password#token=…`), API calls carry it in a POST body, and the console line for a reset email names the file without the link.
- Password rules identical to registration (8–128 characters, not common, NFC).
- A successful reset, in one transaction: sets the password hash, marks the Account Verified, ends every session of the Account and voids its other reset links and its verify links; then starts a new session and shows Mode Select. Works when the Account had no password.
- New API routes are listed as public explicitly; the Origin check stays. Link base address comes from configuration.
- Both reset pages open with or without a session.

**Never:** Mail server, SMTP, Docker. Rate limits (FF-16), Google sign-in (FF-14), bot check. The email address or token in a query string. Changing the database on GET. UI component library. Editing design files.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Request, Account | registered email, any case | confirmation; one mail file with the link; no link on console | mail write fails: same confirmation, error logged without token |
| Request, no Account | unknown email | same confirmation; no mail, no token row | No error expected |
| Request, bad input | empty or malformed email | field error, no request effect | inline message |
| Open fresh link | valid token | Set new password form; link not used up by opening | request fails: Retry |
| Save | valid password | logged in on Mode Select; Verified; old password fails; other sessions get 401 | request fails: Retry, input kept |
| Weak password | short or common | field error; link stays usable | inline message |
| Bad link | used, older than 60 min, unknown, missing, or a verify token | Link expired: "This link has expired or was already used." + "Send a new link"; for a known reset token the email is filled in on Forgot password | No error expected |
| Race | two saves with one token | one succeeds, the other gets Link expired | No error expected |

</intent-contract>

## Code Map

Paths in this section and below are in the code repository `sources/forge-first-project`.

- `apps/api/src/auth/verification.ts` -- token pattern (issue, delete-is-the-check, `PURPOSE` filter), `MailSettings`
- `apps/api/src/auth/routes.ts` -- routes, `PUBLIC`, `invalid()`, the `isCommonPassword` check in register
- `apps/api/src/auth/sessions.ts` -- `hashToken`, `startSession` (replaces the browser's session)
- `apps/api/src/mail/index.ts` -- `createMailer`; its console line prints `link`
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/` -- `emailTokens` (hash, account, purpose, expiry); `npm run db:generate`
- `apps/api/src/app.ts` -- `buildApp`, Fastify logger (logs request URLs)
- `packages/shared/src/index.ts` -- `emailSchema`, `newPasswordSchema`, request/response schemas, `errorCodes`
- `apps/game/src/App.tsx`, `router.ts` (`isLinkPath`, `isPublicPath`, `safeNext`, `navigate`), `session.ts`, `api.ts`, `strings.ts`, `theme.css`
- `apps/game/src/pages/` -- `parts.tsx` (`FormScreen`, `Field`, `SubmitButton`, `AppLink`, `ResultMessage`, `RetryNotice`), `LoginPage.tsx`, `RegisterPage.tsx` (show/hide, blur checks), `VerifyEmailPage.tsx` (StrictMode send-once), `LinkExpiredPage.tsx`
- `apps/api/src/auth/verification.test.ts`, `apps/game/src/pages/verification.test.tsx`, `apps/game/src/test/fakeApi.ts`, `e2e/email-verification.spec.ts`, `playwright.config.ts` -- test patterns

## Tasks & Acceptance

**Execution:**
- `packages/shared/src/index.ts` -- request/response schemas for requesting, checking and performing a reset
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/` -- nullable `used_at` on `email_tokens`, so a used reset link still names its email; generated migration
- `apps/api/src/mail/index.ts` -- a message option that keeps the link off the console
- `apps/api/src/auth/password-reset.ts`, `routes.ts`, `apps/api/src/app.ts` -- public `POST /api/auth/forgot-password`, `/api/auth/check-reset-link`, `/api/auth/reset-password`; mail work runs after the answer and is awaited on app close
- `apps/game/src/pages/LoginPage.tsx` -- `K1.1` Forgot password? link
- `apps/game/src/pages/ForgotPasswordPage.tsx` -- `K2.1` `K2.2` `K2.3` `K2.4` `K2.5` `K3.1` `K3.2` `K3.3` `K7.1`; email prefilled from history state
- `apps/game/src/pages/ResetPasswordPage.tsx` -- `K4.1` `K4.2` `K4.3` `K4.4` `K5.1` `K7.1`
- `apps/game/src/pages/LinkExpiredPage.tsx` -- reset variant `K6.1` `K6.2`
- `apps/game/src/App.tsx`, `router.ts`, `api.ts`, `strings.ts`, `theme.css` -- routes `/forgot-password` and `/reset-password`, session update after reset
- `apps/api/src/auth/password-reset.test.ts`, `apps/game/src/pages/password-reset.test.tsx`, `apps/game/src/test/fakeApi.ts`, `e2e/password-reset.spec.ts` -- cover every matrix row, expiry and that no token reaches the logs
- `README.md` -- reset emails are in the mail folder only

**Acceptance Criteria:**
- Given an email with no Account, when a reset is requested, then the same confirmation is shown and nothing is sent.
- Given a valid link, when a new password is saved, then the Player is on Mode Select, the old password no longer works and other sessions are logged out.
- Given a used link or one older than 60 minutes, when it is opened, then the Link expired page is shown.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T5 |
| `K2.1` | T6 |
| `K2.2` | T6 |
| `K2.3` | T6 |
| `K2.4` | T6 |
| `K2.5` | T6 |
| `K3.1` | T6 |
| `K3.2` | T6 |
| `K3.3` | T6 |
| `K4.1` | T7 |
| `K4.2` | T7 |
| `K4.3` | T7 |
| `K4.4` | T7 |
| `K5.1` | T7 |
| `K6.1` | T8 |
| `K6.2` | T8 |
| `K7.1` | T6 |

## Spec Change Log

- 2026-12-24 (archive drift check, code wins): a successful reset also voids the Account's other reset links and its verify links; a dead link with a weak password shows the password error first; reset requests have no rate limit until FF-16; a login with the old password that overlaps a reset is refused.

## Review Triage Log

### 2026-12-24 — Review pass
- verdicts: 29 findings — high 0, medium 3, low 25, false 1, maybe-false 0
- findings:
  - `[medium]` `[patch]` blind: an old-password login in flight survives a reset — login re-reads the hash after startSession and drops the session if it changed; test added
  - `[low]` `[reject]` blind: a database failure logs bound params (password hash, email, token hash) — needs a database failure; same pattern in existing routes; no raw token among the params; sanitising adds code
  - `[low]` `[reject]` blind: a lost save response ends at Link expired — needs a lost response; the new password works at Login; fix adds copy and branching
  - `[low]` `[reject]` blind: weak password on a dead link shows the field error first — client validation only; the next save shows Link expired
  - `[low]` `[reject]` blind: reset rows are never removed and keep naming their email — needed for the email prefill; negligible at local scale; retention adds code
  - `[low]` `[reject]` blind: Set new password does not name the Account — DESIGN.md has no such part; needs a new response field
  - `[low]` `[patch]` blind: not waiting for the mail work is untested — test added with a held mailer
  - `[low]` `[reject]` blind: Origin check and rollback untested on two routes — the Origin hook is global and tested; rollback is the database transaction
  - `[low]` `[patch]` blind: leaving the page while pending is untested — tests added
  - `[low]` `[reject]` blind: late save answer moves a visitor who pressed Back — the Player is logged in by then, so leaving a public page is correct
  - `[low]` `[reject]` blind: link check line is silent to screen readers — same as the FF-11 checking line; needs extra focus and role logic
  - `[low]` `[reject]` blind: console prints links unless privateLink — only two message kinds exist; inverting the default changes FF-11 code
  - `[false]` `[reject]` blind: migration meta files missing from the change — they are in the working tree and are committed; only left out of the review diff
  - `[medium]` `[patch]` edge: old-password login inserts a session after the reset — as the first blind row
  - `[low]` `[reject]` edge: startSession failure or lost response after commit — as the lost-response row
  - `[low]` `[defer]` edge: unlimited forgot-password requests — rate limits are FF-16 by the decomposition
  - `[low]` `[reject]` edge: back-forward restore unmounts Forgot password for a logged-in visitor — rare: logged-in Player on this page restored from cache; only typed email is lost
  - `[medium]` `[patch]` edge claim: an attacker with the old password is not always shut out — as the first blind row
  - `[low]` `[patch]` gap: no test that other Accounts are untouched — two-Account test added
  - `[low]` `[patch]` gap: answer-before-mail untested — test added
  - `[low]` `[patch]` gap: leaving the reset page untested — tests added
  - `[low]` `[patch]` gap: ?next= through Forgot password untested — test added
  - `[low]` `[patch]` gap: form surviving a session re-check untested — test added
  - `[low]` `[reject]` intent: no rate-limited state on Forgot password — FF-16 owns rate limits; see the deferred item
  - `[low]` `[reject]` intent: some token-log paths and expiry/unknown-email are not exercised in the browser — tokens are only in POST bodies and the fragment; both criteria pass through the real API in API tests
  - `[low]` `[defer]` design: DESIGN.md has no busy state heading for Forgot password — Design stage update (bmad-ux)
  - `[low]` `[defer]` design: DESIGN.md has no busy state heading for Set new password — Design stage update (bmad-ux)
  - `[low]` `[defer]` design: EXPERIENCE.md lacks the failed-request state of Forgot password — Design stage update (bmad-ux)
  - `[low]` `[defer]` design: EXPERIENCE.md lacks the failed-request states of Set new password — Design stage update (bmad-ux)

## Design Notes

Request-time rate limits of the Epic belong to FF-16. A new request leaves earlier live links valid, as verification does; a successful reset voids them all.

## Implementation Notes

- Design Auditor checked: K1, K6 — forge-first-project/README.md@99ec018ba812c1d9be96cc643a81f9cca73c962e, forge-first-project/apps/api/drizzle/0003_steep_scarecrow.sql@e940aab62769a8df16de32709498ca45ffdff831, forge-first-project/apps/api/drizzle/meta/0003_snapshot.json@b3ffa3523ac3b4b354795d27de7b099e1b782b7b, forge-first-project/apps/api/drizzle/meta/_journal.json@a234d9769e80a734e500e4d02108a45b0dbfa25c, forge-first-project/apps/api/src/app.ts@42900e15d96fb07d4bc3d4578cd73c2aee925e41, forge-first-project/apps/api/src/auth/password-reset.test.ts@669ac806c97257450c5d391c59d14e158edef751, forge-first-project/apps/api/src/auth/password-reset.ts@4b11949d6feb513fdbdf14442bb5b6a701f50c1e, forge-first-project/apps/api/src/auth/routes.ts@cda222aa877617fd2784dc74f07052f232fce73a, forge-first-project/apps/api/src/auth/sessions.ts@b28553b6ad78d444ce4ec8dc0627a0c284ec5cf5, forge-first-project/apps/api/src/db/schema.ts@1daa5e325699edc2afe9f2282523f8b02f097024, forge-first-project/apps/api/src/mail/index.ts@11c33930569a65d7e1b4d71d38a4c272425da70f, forge-first-project/apps/game/src/App.tsx@87f49a329e2e2bbab89481118fa18f37c0de16f7, forge-first-project/apps/game/src/api.ts@0a6db92a66c8fdd463dddb9a0544d76776e6694d, forge-first-project/apps/game/src/pages/ForgotPasswordPage.tsx@e472b97193e3195ed4b98bba005497e0cb65e70e, forge-first-project/apps/game/src/pages/LinkExpiredPage.tsx@8ddc815211cbfb8881a35564eec725c65bfd2bdb, forge-first-project/apps/game/src/pages/LoginPage.tsx@cd4df08fc97ccc8bcdfcf0d98a8e1bca84ccfd60, forge-first-project/apps/game/src/pages/ResetPasswordPage.tsx@08c25c5a7e521c23da2802f1fc65a436fc6dbfcd, forge-first-project/apps/game/src/pages/parts.tsx@b70d45a547612b5c75a6c95df0064089aaba7f95, forge-first-project/apps/game/src/pages/password-reset.test.tsx@5721db077861244a897fe57e35a50a0ea52f4909, forge-first-project/apps/game/src/router.ts@25a8109b6eb79d563eb80a02b7cf65f37ef93f19, forge-first-project/apps/game/src/strings.ts@a563bee1e65878928fc52e2e912353d939b9bad8, forge-first-project/apps/game/src/test/fakeApi.ts@876971ae525d27daa0f471ec2a986a5eb8c39833, forge-first-project/apps/game/src/theme.css@788cd4258b4750cd0db09af6b018c31dd052619b, forge-first-project/e2e/password-reset.spec.ts@f0756aa68fdf20599b2171769b521d30cc50c319, forge-first-project/packages/shared/src/index.ts@878105d11f1ae45366bc5475ff448c9df0985b7b, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@f7fbe8f2ffcd720395abeb8051d82647b01bd3a0 (bmad-build-auto, run 2026-12-24T16:30)

## Verification

**Commands:**
- `npm test` -- all pass
- `npm run build` -- type check and build succeed
- `npm run test:e2e` -- verification and reset flows pass against a temporary server

## Auto Run Result

Status: done

**Summary:** Forgot password, Set new password and a reset variant of Link expired, with a single-use 60-minute link written to the mail folder; a successful reset logs in, verifies the Account and ends its other sessions.

**Files (code repository):**
- `apps/api/src/auth/password-reset.ts`, `routes.ts`, `sessions.ts` — reset tokens, three public routes, login re-check against a concurrent reset
- `apps/api/src/db/schema.ts`, `apps/api/drizzle/0003_steep_scarecrow.sql` — `email_tokens.used_at`
- `apps/api/src/mail/index.ts` — `privateLink` keeps the link off the console
- `apps/api/src/app.ts` — logger option accepts a config (tests capture the log)
- `apps/game/src/pages/ForgotPasswordPage.tsx`, `ResetPasswordPage.tsx`, `LinkExpiredPage.tsx`, `LoginPage.tsx`, `App.tsx`, `router.ts`, `api.ts`, `strings.ts`, `theme.css` — screens and routes
- `packages/shared/src/index.ts` — request schemas, `email` on a known dead link
- tests (`password-reset.test.ts(x)`, `e2e/password-reset.spec.ts`), `README.md`

**Review:** 29 findings, rows in the triage log. Patched (1 medium entry: old-password login racing a reset; low: missing tests, one comment). Deferred: reset rate limits (FF-16). Rejected rows carry their reason in the log. Follow-up review recommended: false.

**Design-file deferrals:** busy state headings of Forgot password and Set new password (DESIGN.md); failed-request states of both (EXPERIENCE.md).

**Verification:** `npm test` 237 passed; `npm run build` succeeded; `npm run test:e2e` 2 passed; a scripted Chrome run against a temporary server: unknown email sent nothing, reset logged in on Mode Select, old sessions 401, old password 401, link reuse showed Link expired with the email prefilled, no token or reset link in server output.

**Residual risks:** no rate limit on reset requests until FF-16; used and expired reset rows are kept and a holder of an old link can still learn its email; a lost save response ends at Link expired although the new password works.
