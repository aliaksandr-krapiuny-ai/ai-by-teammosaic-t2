---
id: "ff-3-player-accounts"
title: "Player accounts, login and privacy"
kind: epic
type: "Epic"
status: published
parent_kind: "initiative"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
tracker_id: "FF-3"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-3"
created_at: "2026-12-18T10:05:07Z"
last_updated: "2026-12-18T10:29:09Z"
last_synced: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "initiative-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
---

# Player accounts, login and privacy

## Executive Summary

This Epic PRD covers the gate to Vention Holiday Invaders: how a Player gets an Account, logs in and out, recovers access, and exercises their privacy rights, plus the Release 1 demo-machine setup the game runs on. An Account is required to play (D-2), so every other Epic depends on the authenticated Player sessions and Accounts this Epic produces. It owns parent PRD §4.1 Accounts & Login (FR-1…FR-5), §4.7 Privacy & Legal (FR-23) and the abuse controls of §4.8 (FR-26), applied to Release 1 as a local-only MVP on one shared demo machine (D-24, D-25, D-28…D-31).

## Scope

### In Scope

1. Release 1 demo-machine setup. Evidence: [PRD §7 Platform](../prd-FF-1/prd.md#7-platform), D-24 in [PRD §11.1](../prd-FF-1/prd.md#111-confirmed-decisions-product-owner); [EXPERIENCE.md § Foundation](../design/EXPERIENCE.md#foundation); ADR3 and ADR10 in [the initiative architecture](../architecture/initiative-architecture.md).

- The game, its server and a test inbox run with one command on the demo machine, with no internet hosting (D-24).
- Verification and password-reset emails (FR-1, FR-4) arrive in the test inbox on the demo machine, not in Players' own mailboxes; the "Email sent to the test inbox on this computer." message tells the Player where to look.
- The demo machine needs internet access only for Google sign-in (FR-3).
- Accounts and their data live on the server; there is no offline play (§7).

2. Email registration and verification (FR-1). Evidence: [EXPERIENCE.md § Information Architecture › Surfaces](../design/EXPERIENCE.md#surfaces) (Registration form, Email verification landing, Link expired), [§ Key Flows › Flow 5](../design/EXPERIENCE.md#key-flows).

- Registration form with email, password (policy hint, show/hide), Display Name (availability checked on blur), 16+ confirmation and Terms of Use / Privacy Notice acceptance; success logs the Player in and opens Mode Select.
- Field-level errors for duplicate email, Display Name rules (unique, 3–20 characters, profanity filter) and password policy.
- Verification email with a single-use link valid for 24 hours; Email verification landing with the matching success message and routing; Link expired with "Log in to resend" (logged out) or resend from the verify-email banner (logged in).
- The verify-email banner content and "Resend email" action (60 s cooldown, rate-limited) required by FR-1; the Account's Verified flag, which gates Leaderboard visibility.

3. Email login, logout and shared-machine session protections (FR-2). Evidence: [EXPERIENCE.md § Information Architecture › Surfaces](../design/EXPERIENCE.md#surfaces) (Login page), [§ State Patterns](../design/EXPERIENCE.md#state-patterns) (Login page, Any authenticated screen).

- Login page with email and password login, one generic error, and a 15-minute throttle after 5 consecutive failed attempts for an email.
- Logout from the Account menu and from the Onboarding step; after logout any game screen redirects to the Login page.
- Release 1 rules (D-29): the session ends when the browser closes; the session ends after 10 minutes without input outside a Run, with "You were logged out after 10 minutes without activity."; the login form asks the browser not to save passwords.
- Session-ended handling (logout elsewhere, Google takeover, password reset, Account deletion in another session) returns the Player to the Login page, then back to the requested screen after login.

4. Google sign-in and onboarding (FR-3). Evidence: [EXPERIENCE.md § Information Architecture › Surfaces](../design/EXPERIENCE.md#surfaces) (Login page, Onboarding step), [§ Key Flows › Flow 1](../design/EXPERIENCE.md#key-flows).

- "Continue with Google" creates a Verified Account on first use from the Google-verified email, and reopens the same Account on later logins.
- In Release 1, Google's account picker is always shown, so the next Player on the demo machine is never signed in as the previous one (D-29).
- Onboarding step: 16+ confirmation, Terms of Use and Privacy Notice acceptance, Display Name under FR-1 rules, and "Log out"; incomplete onboarding is shown again at the next login, with no Mode Select until it is done.
- Account linking: automatic link to a Verified email Account; takeover of an unverified email Account (password removed, other sessions ended, Account Verified, progress and scores kept).
- Neutral messages for cancelled or denied consent and for a Google email not verified by Google.
- The dev team creates and owns the Google Cloud project and the OAuth client this needs in Release 1 (PRD D-34).

5. Password reset (FR-4). Evidence: [EXPERIENCE.md § Information Architecture › Surfaces](../design/EXPERIENCE.md#surfaces) (Forgot password, Set new password, Link expired), [§ Key Flows › Flow 2](../design/EXPERIENCE.md#key-flows).

- Forgot password with the uniform confirmation "If an account exists for this email, we've sent a reset link."
- Single-use reset link valid for 60 minutes; Set new password with policy hint and show/hide.
- Link expired with "Send a new link", which opens Forgot password with the email prefilled.
- A successful reset logs the Player in, marks the Account Verified (in Release 1 this proves only access to the shared test inbox, D-30) and ends all other sessions of the Account; it also lets a Google-created Account set a password.

6. Access control (FR-5). Evidence: [EXPERIENCE.md § Information Architecture › Navigation map](../design/EXPERIENCE.md#navigation-map).

- Every game and Leaderboard URL requires an authenticated session; without one the Player is redirected to the Login page and back to the requested screen after login.
- Public routes without a session: Login page, Registration form, Forgot password, Set new password, Link expired, Email verification landing, Privacy Notice / Terms of Use.
- No guest or anonymous play path.

7. Privacy Notice, Terms, age confirmation and Account deletion (FR-23). Evidence: [EXPERIENCE.md § Information Architecture › Surfaces](../design/EXPERIENCE.md#surfaces) (Account menu + Delete-account confirmation, Privacy Notice / Terms of Use), [§ Key Flows › Flow 6](../design/EXPERIENCE.md#key-flows); [PRD §4.7](../prd-FF-1/prd.md#47-privacy--legal).

- Privacy Notice and Terms of Use as public static pages, linked from the Login page, Registration form, Onboarding step and Account menu and opened in a new tab; Release 1 uses draft texts stating that all Release 1 data is deleted when the MVP ends (D-31).
- 16+ confirmation and Terms / Privacy acceptance for every new Account, recorded with version and timestamp.
- Account menu with Display Name, "Request a copy of your data" contact, legal links, Log out and Delete account.
- Delete-account confirmation (typed Display Name or "DELETE"); the Account leaves the Leaderboard immediately, its other sessions end, and its personal data is erased within 30 days, with Run records and rejected-submission logs deleted and Admin audit entries pseudonymised.
- Manual data copy on request via the Admin contact (no self-service export); only strictly necessary session storage, no third-party trackers.
- The dev team acts as Admin for data requests and Account deletion (PRD D-32).

8. Abuse controls: rate limits and profanity filter (FR-26). Evidence: [PRD §4.8 FR-26](../prd-FF-1/prd.md#48-fair-play-moderation--abuse-controls); [EXPERIENCE.md § Voice and Tone › Microcopy](../design/EXPERIENCE.md#microcopy).

- Registrations, verification-email resends and reset requests are rate-limited per email and per Account, with "Too many requests. Try again later."
- Display Names pass a profanity filter at email registration and at Google onboarding.
- Release 1 has no bot check (D-28) and no per-IP limits, because every Player uses the same machine.

### User Value

- A colleague at the demo machine can create an Account with Google or email in a few steps and start playing straight away.
- A Player who forgot their password can regain access on their own, and a Player who leaves the game can delete their Account and see their scores leave the Leaderboard at once.
- Players taking turns at one shared machine are protected from landing in the previous Player's Account (session ends on browser close, idle logout, Google account picker, no saved passwords).
- Players know what data is collected and why, and the product owner can show the game on one machine without any hosting.

## Dependencies

- None.
- Produces for [FF-4](https://forge-first-project.youtrack.cloud/issue/FF-4), [FF-5](https://forge-first-project.youtrack.cloud/issue/FF-5), [FF-7](https://forge-first-project.youtrack.cloud/issue/FF-7), [FF-8](https://forge-first-project.youtrack.cloud/issue/FF-8): authenticated Player sessions and Accounts (Verified flag, Display Name).

## Out Of Scope

- Bot check on registration and password reset: moves to the Public Release (D-28, FR-26).
- Per-IP rate limits: moves to the Public Release, because every Release 1 Player uses the same machine (FR-26).
- 30-day persistent session across browser restarts: applies from the Public Release (D-29, FR-2).
- Admin tool, moderation actions and forced Display Name rename: owned by `ff-8-admin-moderation` (FR-25).
- Log out button on end screens: delivered by `ff-4-core-gameplay` as part of its end screens (FR-2 shared-machine protections, D-29).
- Internet hosting: Release 1 is local-only (D-24).
- Social providers other than Google (D-1).
- Self-service data export: data copies are delivered manually by the Admin (FR-23, §9.2).

## User Journeys

- **UJ-1. Olga signs up with Google and starts her first Christmas Run.**
  Olga, a developer at Vention, joins the December team demo. At the demo machine she opens the game in Chrome and lands on the **Login page**. She clicks "Continue with Google" and picks her account. She confirms she is 16 or older, accepts the Terms and Privacy Notice, chooses a Display Name, and arrives at the **Mode Select** screen.
  - **Edge case:** if she declines Google consent, she returns to the Login page with a neutral message and can use email registration instead. Her scores then appear on the Leaderboard only after she verifies her email.

*Applicability note:* Applies to the sign-up and onboarding portion of UJ-1, up to arriving at Mode Select; the first Run, Game Over and the Leaderboard result belong to `ff-4-core-gameplay` (and the Leaderboard display to `ff-7-leaderboard`). In the edge case, this epic delivers the declined-consent return and email registration; Leaderboard visibility after verification belongs to `ff-7-leaderboard`.

- **UJ-2. Pavel resets a forgotten password.**
  Pavel registered with email two weeks ago and can't remember the password. On the Login page he clicks "Forgot password?" and enters his email. He receives a reset email and follows the link. He sets a new password and is logged in.
  - **Edge case:** if the link is older than its validity window or was already used, he sees "link expired" and can request a new one.

## Rule Blocks

- None.

## Functional Requirements

### Parent PRD FRs

#### FR-1: Email registration and verification
A visitor can create an Account with email, password and Display Name, and verify the email. Realizes UJ-1 (edge case).

**Acceptance criteria:**
- Registration requires a valid email, a password meeting the password policy (NFR-SEC-2), a unique Display Name, confirmation of the minimum age, and acceptance of the Terms of Use and Privacy Notice (FR-23). On success, the Player is logged in and taken to Mode Select.
- An email that already belongs to an Account is rejected with "An account with this email already exists — log in or reset your password". [ASSUMPTION: this email-enumeration risk is accepted, and mitigated by rate limits (FR-26, NFR-SEC-3), and from the Public Release also by the bot check.]
- A Display Name that is taken, shorter than 3 or longer than 20 characters, or fails the profanity filter is rejected with a field-level error. [ASSUMPTION: 3–20 characters.]
- A verification email with a single-use link is sent on registration. The link is valid for 24 hours, and the Player can request a new one from Mode Select. [ASSUMPTION: 24 h.]
- Until the Account is Verified, the Player can play and their Checkpoints, Banked Scores and Best Scores are saved, but the Player doesn't appear on the Leaderboard. Mode Select shows a "Verify your email to join the Leaderboard" banner. Once Verified, their existing Best Scores appear on the Leaderboard.

*Applicability note:* This epic delivers registration, the verification email and link, the Verified flag, and the verify-email banner content with its Resend action; placing the banner on Mode Select, saving progress for unverified Players and hiding them from the Leaderboard take effect in `ff-5-campaign-progress` and `ff-7-leaderboard`.

#### FR-2: Email login and logout
A registered Player can log in with email and password, and log out.

**Acceptance criteria:**
- Correct credentials take the Player to Mode Select. Incorrect ones show one generic error that does not reveal which field was wrong.
- After 5 consecutive failed attempts for an email, further attempts are throttled for 15 minutes (NFR-SEC-3). [ASSUMPTION: thresholds.]
- From the Public Release, the session persists across browser restarts for up to 30 days of inactivity. [ASSUMPTION.] In Release 1, where Players share the demo machine, the session ends when the browser closes (D-29).
- Logout ends the session. Any game screen then redirects to the Login page.
- Release 1 shared-machine protections (D-29): the session also ends after 10 minutes without input outside a Run [ASSUMPTION: 10 min]; every end screen offers Log out; the login form asks the browser not to save passwords.

*Applicability note:* This epic delivers login, logout, the throttle, the Release 1 session-end rules, the idle logout and the no-saved-passwords rule; the Log out action on end screens is placed on the end screens built elsewhere.

#### FR-3: Google social login (trusted provider)
A visitor can register or log in with a Google account. Google is treated as a trusted identity provider (D-7, D-18). Realizes UJ-1.

**Acceptance criteria:**
- On first Google login, an Account is created from the Google-verified email and is Verified. Before reaching Mode Select, the Player confirms the minimum age, accepts the Terms of Use and Privacy Notice, and chooses a Display Name under the same rules as FR-1 (unique, 3–20 characters, profanity filter).
- A later Google login with the same Google identity opens the same Account.
- In Release 1, "Continue with Google" always shows Google's account picker, so the next Player on the demo machine is never signed in as the previous one (D-29).
- If the Google-verified email matches an existing **Verified** email Account, the Google identity is linked to it automatically. Its password keeps working, and progress and scores are kept.
- If the Google-verified email matches an existing **unverified** email Account, the Google identity is linked and takes over that Account. The existing password is removed, every other session of the Account is ended, and the Account becomes Verified. Progress and scores are kept. The owner can set a password again through password reset (FR-4). This closes the path where someone pre-registers another person's email.
- If the Google account's email is not verified by Google, no Account is created or linked, and the Player is asked to use email registration.
- If the Player cancels or denies consent, they return to the Login page with a neutral message, and no Account is created.
- Other social providers are out of scope for Release 1 (D-1).

#### FR-4: Password reset
A Player can reset a forgotten password, or set one for a Google-created Account. Realizes UJ-2.

**Acceptance criteria:**
- "Forgot password?" accepts an email and always shows the same confirmation, whether or not the Account exists.
- For an existing Account, a reset email with a single-use link is sent. The link is valid for 60 minutes. [ASSUMPTION.]
- A used or expired link shows "link expired" with an option to request a new one.
- Setting a new password that meets the policy logs the Player in, marks the Account Verified (from the Public Release, the link proves ownership of the email; in Release 1 see D-30), and ends all of the Account's other sessions.

#### FR-5: Access control
Only authenticated Players can reach Mode Select, gameplay and the Leaderboard (D-2).

**Acceptance criteria:**
- Opening any game or Leaderboard URL without a session redirects to the Login page, then back to the requested screen after login.
- There is no guest or anonymous play path.

#### FR-23: Privacy, Terms, age and data rights
Players are informed how their data is used, agree to the terms, meet the minimum age, and can exercise their data rights.

**Acceptance criteria:**
- The Login page and the registration screen link to a **Privacy Notice** and **Terms of Use**, both reviewed by legal before the Public Release (OQ-15, D-26). Release 1 uses draft texts. The Release 1 Privacy Notice states that all Release 1 data is deleted when the MVP ends (D-31). The Privacy Notice states what is collected (email, Display Name, Google account identifier, password hash, age and Terms acceptance records, Checkpoints, scores, Run records, rejected-submission logs, moderation flags, Admin audit entries naming the Player, IP addresses used for rate limits, first-party usage events), why, how long it is kept (NFR-PRIV-2), the legal basis, and how to contact the Admin.
- For every new Account, email or Google, the Player must confirm they are **16 or older** and accept the Terms of Use and Privacy Notice before reaching Mode Select. The acceptance and its version are recorded with a timestamp. [ASSUMPTION: self-declared age, 16+ as the EU-wide safe default.]
- A logged-in Player can delete their Account from an Account menu, after a confirmation step. The Account leaves the Leaderboard immediately, and its personal data is erased within 30 days [ASSUMPTION]. Run records and rejected-submission logs of the Account are deleted, and Admin audit entries keep only a pseudonymous ID for it.
- A Player can request a copy of their data via the contact in the Privacy Notice. The Admin delivers it in a machine-readable format within 30 days [ASSUMPTION]. There is no self-service export in Release 1.
- Only strictly necessary cookies or storage (the session) are used, with no third-party analytics or advertising trackers, so no cookie-consent banner is required. [ASSUMPTION — confirm with legal, OQ-15.]

*Applicability note:* This epic delivers the Privacy Notice and Terms, the age confirmation, the Account deletion flow and the erasure trigger; removal from the Leaderboard, deletion of Run records and rejected-submission logs, and pseudonymisation of Admin audit entries take effect in `ff-7-leaderboard`, `ff-5-campaign-progress` and `ff-8-admin-moderation`.

#### FR-26: Abuse controls
Entry points are protected against mass sign-ups, and from the Public Release also against bots.

**Acceptance criteria:**
- From the Public Release, registration and password reset require passing a bot check (a CAPTCHA or an equivalent challenge). Release 1 has no bot check (D-28). [ASSUMPTION: the provider is chosen in architecture for the Public Release.]
- Registrations, verification-email resends and reset requests are rate-limited per email and per Account (NFR-SEC-3). From the Public Release they are also rate-limited per IP. Release 1 has no per-IP limits, because every Player uses the same machine. [ASSUMPTION: limit values are set in architecture.]
- Display Names pass a profanity filter at email registration (FR-1), at Google onboarding (FR-3) and on rename.

*Applicability note:* This epic delivers the Release 1 rate limits and the profanity filter at email registration and Google onboarding; the bot check and per-IP limits are Public Release scope, and the rename trigger belongs to the moderation flow.

### Epic-specific FRs

- None.

## Non-Functional Requirements

Canonical NFR definitions live in the parent PRD § Non-Functional Requirements. This epic applies the following NFRs:

| NFR | Epic-specific applicability |
|---|---|
| NFR-PERF-3 | The first-load part applies: the Login page is interactive within 3 s; Skin loading belongs to gameplay. |
| NFR-SEC-1 | Passwords are stored only as salted hashes with a modern adaptive algorithm; Release 1 on `localhost` is exempt from HTTPS. |
| NFR-SEC-2 | The password policy (at least 8 characters, common-password check) applies at registration and Set new password. |
| NFR-SEC-3 | The login, registration, verification-email and password-reset rate limits apply here; Run endpoint limits belong to gameplay. |
| NFR-PRIV-1 | Account data minimization applies here: email is never shown to other Players and only the Display Name is public to logged-in Players. |
| NFR-PRIV-2 | The Account, acceptance-record and rate-limit IP retention rules apply, and Account deletion pseudonymises audit entries. |
| NFR-PRIV-3 | The Privacy Notice describes first-party usage events only, and Account screens load no third-party trackers. |
| NFR-COMP-1 | The Login, registration, onboarding, reset and Account surfaces work on the supported browser matrix. |
| NFR-COMP-2 | The Account surfaces respect the 1280×720 minimum viewport and the unsupported-device notice. |
| NFR-REL-2 | Public Release only: the 99.5% availability target for the login API does not apply to Release 1. |
| NFR-A11Y-1 | The Login page, Account forms, Account menu and dialogs are fully keyboard-operable and meet WCAG 2.1 AA contrast. |
| NFR-EVO-1 | The Account model allows more social login providers to be added later without changing it. |
| NFR-EVO-2 | The Account model does not rule out later entitlements such as premium Skins. |
| NFR-EVO-3 | All Account, login, legal and error copy is externalized; English only in Release 1. |
