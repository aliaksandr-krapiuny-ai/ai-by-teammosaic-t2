---
date: 2026-12-24
author: Kiryl.Hlazkou
status: completed
# draft     — one or more ADRs are still open
# completed — all ADRs are decided and the document is finalized
inputDocuments:
  - _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md
  - _bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md
  - _bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md
  - _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
  - _bmad-output/initiative/planning-artifacts/sprint-change-proposal-2026-12-24.md
  - sources/forge-first-project (README only; greenfield, no existing code)
---

# Epic Architecture: Player accounts, login and privacy

## Summary

FF-3 is the gate to Vention Holiday Invaders: email and Google Accounts, sessions, password reset, access control, privacy rights and abuse limits, plus the local demo-machine setup. It is the first Epic with code, so it also lays the foundation that FF-4…FF-8 build on.

The initiative architecture already fixes the stack (Node.js + TypeScript modular monolith, PostgreSQL, React, one monorepo), server-side sessions in PostgreSQL with an HttpOnly cookie, emails saved to a local folder, Google sign-in over OpenID Connect, and no Docker. This document does not reopen those decisions. In Release 1, PostgreSQL means PGlite, PostgreSQL embedded in the API process (PRD D-37).

---

## Delivery order: visible product first

The decisions below stay as they are; only the order of work is simplified, so that a running product can be seen early. No Release 1 requirement is dropped.

1. **First slice:** repository skeleton, database, `npm run setup` / `npm start`, email registration, login, logout and protected routes. Email sending, Google, the fake Google provider and the end-to-end tests are not needed yet.
2. **Then the game:** FF-4 can start on top of this slice.
3. **Before Release 1 is done:** email verification, password reset, Google sign-in and onboarding, idle logout, rate limits and the profanity filter, legal pages and acceptance records, Account deletion.

---

## ADR1: API framework and database access

Which HTTP framework the API uses, and how it reads and writes PostgreSQL and changes the schema. All later Epics inherit this.

**Status:** decided

### Decision

Fastify for the HTTP API and Drizzle, with SQL migrations, for PostgreSQL access (PGlite in Release 1; a PostgreSQL server later, chosen by configuration). Module boundaries inside the API are a short written rule that all Epics follow.

### Rationale

Little code and few concepts, SQL stays visible for the Leaderboard queries, and migrations are plain SQL files.

## ADR2: Authentication building blocks

Whether Account rules are written on top of small proven libraries or delegated to an authentication framework. The rules are unusual: takeover of an unverified Account by Google (FR-3), ending other sessions (FR-4), onboarding before Mode Select (FR-23).

**Status:** decided

### Decision

The team's own auth module on focused libraries: Argon2id for password hashes, `openid-client` for Google sign-in, random single-use tokens stored only as hashes, and a profanity-filter library for Display Names. No authentication framework.

### Rationale

The takeover, session-ending and onboarding rules (FR-3, FR-4, FR-23) are implemented exactly, with full control of the data model. The cost is more tests and a security review of these flows.

## ADR3: Account and sign-in identity model

How an Account, its password, its Google identity and an unfinished onboarding are represented. NFR-EVO-1 requires more providers later without changing the Account model.

**Status:** decided

### Decision

The Account holds email, an optional password hash, the Verified flag and the Display Name. Each sign-in provider link is a separate record (provider, subject). Acceptance records are kept separately with version and time. An Account without a Display Name and acceptance is onboarding-incomplete, and only onboarded Accounts are Players.

### Rationale

A new provider is only new records (NFR-EVO-1), and linking and takeover stay simple.

## ADR4: Idle logout and end of session

The session must end when the browser closes and after 10 minutes without input, but not during a Run, including Pause (FR-2, D-29). The server does not see keyboard input by itself. Some browsers restore session cookies after a restart.

**Status:** decided

### Decision

The server session expires 10 minutes after the last activity. The client reports activity (input, or a Run in progress including Pause) about once a minute and shows the logout message. FF-3 defines this session-activity contract and FF-4 reports the active Run through it.

### Rationale

The rule of D-29 is enforced on the server, so a closed or restored browser does not keep a valid session, and a long Run or form filling does not log the Player out.

## ADR5: Account deletion and erasure

Deletion must remove the Account from the Leaderboard at once and erase personal data within 30 days (FR-23). Data owned by later Epics must be deleted or pseudonymised too.

**Status:** decided

### Decision

The Account and everything it owns are erased at once in one transaction. Admin audit entries keep only the internal Account ID. Each later Epic declares its Account data as deleted with the Account or pseudonymised.

### Rationale

No purge job and no half-deleted state, and both time limits of FR-23 are met. A mistaken deletion cannot be restored; the PRD asks for no recovery.

## ADR6: Contract between client, API and other Epics

How the game client calls the API, how requests are protected from other sites, and how FF-4…FF-8 get the current Player.

**Status:** decided

### Decision

REST/JSON on one origin, with request and response schemas in `packages/shared` used by both sides. Every API route requires a session by default and public routes are listed explicitly. Other modules get the current Player only from the auth module. Cross-site requests are blocked by a SameSite cookie plus an Origin check. The development server proxies the API to keep one origin.

### Rationale

Each contract is defined once, a new route cannot be left open by mistake, and email links and Google redirects use the same style as the rest of the API.

## ADR7: Where rate-limit counters live

Login throttling and limits for registration, resend and reset (FR-26, NFR-SEC-3).

**Status:** decided

### Decision

Rate-limit counters live in a PostgreSQL table with expiring rows, which are cleaned up.

### Rationale

Blocks survive a restart, the behaviour is the same when hosted, and per-IP limits can be added for the Public Release.

## ADR8: Setup and start scripts for the demo machine

The first Story delivers setup and one-command start without Docker (D-35). Which machines the scripts support and how much they install.

**Status:** decided

### Decision

Cross-platform Node scripts. Only a pinned version of Node.js is installed by hand, following written steps. `npm run setup` checks the version, creates the PGlite database folder, applies migrations and writes the example configuration; `npm start` starts the API, which saves emails to a local folder and prints their links to the console.

### Rationale

Works on Windows and macOS with small scripts and no admin-rights installers inside them. The written setup steps are part of the first Story.

## ADR9: Test infrastructure, including Google sign-in and email

What automated tests run against. Google sign-in cannot be driven reliably by automated tests, and FF-3 sets the pattern for all Epics.

**Status:** decided

### Decision

Vitest, a separate in-memory PGlite database, and Playwright end-to-end tests that read emails from the mail folder. The Google issuer address comes from configuration, so tests use a local fake provider; real Google is checked by hand. The issuer override must be impossible in a hosted release.

### Rationale

The riskiest rules, takeover and linking, are tested automatically without real secrets.
