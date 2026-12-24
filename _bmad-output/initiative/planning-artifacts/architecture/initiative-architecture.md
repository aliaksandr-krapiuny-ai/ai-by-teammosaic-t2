---
date: 2026-12-18
author: Aliaksandr.Krapiuny
status: completed
# draft     — one or more ADRs are still open
# completed — all ADRs are decided and the document is finalized
inputDocuments:
  - _bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md
  - _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
  - sources/forge-first-project (empty repository; greenfield, no existing architecture)
---

# Initiative Architecture: Vention Holiday Invaders

## Summary

Vention Holiday Invaders (FF-1) is a public, desktop-browser fixed-shooter game with three Holiday Modes, Accounts (email + Google), server-validated Runs with Checkpoints and Banked Scores, an all-time Leaderboard, an internal Admin tool, and a GDPR baseline. Release 1 ships Levels 1–30 per mode; later Release Phases add Levels by data and content only.

The code repository `sources/forge-first-project` is empty, so every decision here is greenfield. This document records only the initiative-level decisions that must be settled before the child Epics can start: the system shape, the main technology choices, identity, Admin access, the Leaderboard and Run-validation approach, content and asset delivery, third-party providers that touch privacy, hosting, repository layout and rollout. Domain models, API contracts, schemas and code patterns are left to the Epic architectures.

**Scope change (product owner, 2026-12-18):** Release 1 (the MVP) is **local only** — no hosting, no cloud — and has **no bot check**. It replaces the public Release 1 of the PRD. This contradicts PRD D-14 (public on the internet), FR-26 and the bot-check criteria of FR-1 and FR-4, and NFR-REL-2 (availability), and affects the GDPR and legal launch gates (D-16, D-23, OQ-15, OQ-16). The PRD must be updated to match before this document is finalized. ADR3, ADR5, ADR8, ADR9, ADR10 and ADR13 record the local-only decisions.

**Change (2026-12-24):** Release 1 runs without Docker (PRD D-35). The hosted Public Release uses free-tier hosting (D-36). Release 1 is lightweight (D-37): embedded PGlite instead of an installed PostgreSQL server, and emails saved to a folder instead of a mail catcher.

---

## ADR1: Overall system shape

How the product is split into deployable parts: the game client, the Player-facing API, the Admin tool, and supporting services. This sets the team boundaries and the shape of every Epic.

**Status:** decided

### Decision

Modular monolith API + static SPA game client + separate Admin SPA.

### Rationale

Simplest to build, test and run for Release 1, and it runs as a few processes on one machine (ADR3). A Boss defeat updates Checkpoint, Banked Score and Best Score in one transaction (FR-15). Modules can be split out later if load requires it.

## ADR2: Game client technology

What renders the game at a steady 60 FPS (NFR-PERF-1), with data-driven Levels (NFR-MNT-1) and new Holiday Modes by Skin + data only (NFR-MNT-2). The menu screens (Login, Mode Select, Leaderboard) also need accessible, keyboard-operable HTML UI (NFR-A11Y-1).

**Status:** decided

### Decision

TypeScript + Phaser 3 for gameplay, React for menus, forms and overlays.

### Rationale

A mature 2D framework is the fastest path to 60 FPS gameplay (NFR-PERF-1) with data-driven Levels. Menus stay real HTML, which keeps them keyboard-accessible (NFR-A11Y-1). TypeScript is the team's preferred language.

## ADR3: Backend stack, database and hosting

The language/runtime of the API, the primary database, and where the system is hosted. Release 1 is public and open to EU residents (NFR-PRIV-1), needs 99.5% availability (NFR-REL-2) and p95 ≤ 500 ms on core APIs (NFR-PERF-4).

**Status:** decided

### Decision

Release 1 (the MVP) runs locally only, with no hosting and no cloud: Node.js + TypeScript API, PostgreSQL and the static game and Admin apps run directly on one machine, without Docker, and are reached at localhost. Only Node.js is installed, in a pinned version; PostgreSQL runs embedded in the API process (PGlite) with its data in a local folder; the API serves the built game and Admin apps; one script starts the app. All addresses and secrets come from configuration (environment variables), so a free-tier host can be used for the Public Release. Cloud hosting is out of scope for Release 1.

### Rationale

Product owner decision (2026-12-18): the first MVP release is local, without hosting or clouds, and replaces the public Release 1 of the PRD. A plain local installation is simpler for the team (2026-12-24). Pinned versions and written setup steps keep machines alike. PGlite keeps the PostgreSQL dialect, so moving to a PostgreSQL server when hosted changes configuration, not the schema or queries (D-37). This changes PRD D-14 and NFR-REL-2, and the PRD must be updated (see the Summary note).

## ADR4: Player identity and sessions

Whether the product builds its own Account system or uses a managed identity provider, and how sessions are held. The PRD has unusual rules: one Account per email, Google takeover of an unverified email Account that removes its password and ends its sessions (FR-3, D-18), "end all other sessions" on reset (FR-4), 30-day persistent sessions (FR-2), age and Terms acceptance before Mode Select (FR-23), and a session-only browser storage rule (FR-23).

**Status:** decided

### Decision

In-house Accounts with server-side sessions in PostgreSQL, referenced by a secure, HttpOnly session cookie; password hashing with a modern adaptive algorithm; Google sign-in via OpenID Connect as decided in ADR14.

### Rationale

Every PRD Account rule (FR-1…FR-5, Google takeover D-18, ending other sessions) is implementable exactly, with only a strictly necessary cookie (FR-23) and no external identity vendor, which also fits the local-only Release 1.

## ADR5: Admin provisioning and sign-in

Open question carried over from the UX design and NFR-SEC-5: how Admin accounts are created and how Admins sign in. Admin functions must be a separate role, unreachable from Player Accounts, and audited (FR-25). OQ-15 (who the Admins are) is still open.

**Status:** decided

### Decision

Admin accounts in the product's own auth, in a separate table with the Admin role, created by a seed/CLI script; Admin sign-in is separate from Player login. Mandatory MFA is not required for the local Release 1.

### Rationale

Corporate SSO needs an app registration with IT and an external identity provider, which does not fit a local-only Release 1. A seeded Admin account keeps Admin functions separate from Player Accounts (NFR-SEC-5). Company SSO and MFA are revisited when the product is hosted.

## ADR6: Leaderboard computation

How Per-mode and Overall rankings are produced: top 100, ties ordered by who reached the score first, the Player's own rank when outside the top 100, only Verified and non-hidden Players, freshness ≤ 10 s (FR-20…22), p95 ≤ 500 ms (NFR-PERF-4).

**Status:** decided

### Decision

Rankings computed by PostgreSQL queries on a Best Score table with indexes, with a short cache (about 5 s) for the top 100 of each view; the Player's own rank computed per request.

### Rationale

One source of truth, so moderation, hiding, verification and deletion take effect at once; meets the 10 s freshness (FR-22) and 500 ms targets (NFR-PERF-4) at the expected scale, with no extra store to run locally.

## ADR7: Game data, Release Phases and Run validation source of truth

Level, difficulty, scoring, Power-up, Boss parameters and the set of Available Levels must be data (NFR-MNT-1), and FR-24 validation uses the data-defined maximum points and minimum time per Level. The client and the server must read the same values.

**Status:** decided

### Decision

Versioned game-data files (JSON) in the repository, in a shared package built into both the client and the server; the Available Levels per mode are set in server configuration and served to the client.

### Rationale

Client tuning and the server's Run-validation limits (FR-24) read the same values. A Release Phase becomes a data and content change (NFR-MNT-1), reviewed through pull requests.

## ADR8: Asset delivery and per-mode loading

The first load to an interactive Login page must take ≤ 3 s, and each mode's Skin loads on demand in ≤ 5 s on 20 Mbps (NFR-PERF-3). Assets are AI-assisted and each needs a provenance record (NFR-LEG-1).

**Status:** decided

### Decision

Static assets served locally by the API process (no CDN in Release 1), packaged as one asset pack per Holiday Mode (texture atlases and compressed audio) loaded when the mode is first chosen. Provenance records are kept as a manifest next to the assets in the repository.

### Rationale

There is no CDN in the local-only Release 1 (ADR3), so assets are served by the application itself. Per-mode packs keep a new mode a new pack (NFR-MNT-2), and the provenance record is reviewed with its asset (NFR-LEG-1).

## ADR9: Bot-check provider

FR-26 requires a bot check on registration and password reset; the PRD leaves the provider to architecture. The privacy baseline allows only strictly necessary cookies and no third-party trackers (FR-23, NFR-PRIV-3), which affects the choice.

**Status:** decided

### Decision

No bot check in Release 1. Registration and password reset rely on the rate limits of FR-26 and NFR-SEC-3 only. The bot-check provider is chosen when the product is hosted publicly.

### Rationale

Product owner decision (2026-12-18): no bot check for the first release. With a local-only Release 1 (ADR3) there is no public traffic and no bot risk. This removes the bot-check criteria of FR-1, FR-4 and FR-26 from Release 1, and the PRD must be updated.

## ADR10: Transactional email

Verification, password reset and takeover notices are sent by email (FR-1, FR-4). The provider processes Player emails (GDPR processor).

**Status:** decided

### Decision

Release 1 saves all transactional email (verification, password reset) as files in a local folder, the test inbox, and prints the link to the server console; testers read the emails there. No real email is delivered in Release 1 (D-37). The delivery method comes from configuration.

### Rationale

Product owner decision (2026-12-18). Verification and reset flows (FR-1, FR-4) work end to end with nothing leaving the machine, matching the local-only decision of ADR3. A real email provider is chosen when the product is hosted.

## ADR11: First-party analytics

Success metrics (SM-1…SM-6) are measured from first-party events only, with no third-party SDKs (NFR-PRIV-3).

**Status:** decided

### Decision

Own event endpoint in the API writing first-party events to PostgreSQL; metrics computed with SQL.

### Rationale

Fully first-party (NFR-PRIV-3) with no extra system to run in the local setup; retention rules apply in one place.

## ADR12: Repository layout

How code is organized in `sources/forge-first-project` (or more repositories), which drives how Epics and Stories are cut and where shared game data lives (ADR7).

**Status:** decided

### Decision

One monorepo, `sources/forge-first-project`, with workspaces: `apps/game`, `apps/admin`, `apps/api`, `packages/game-data`, `packages/shared`, plus the setup and start scripts and an example configuration file at its root.

### Rationale

Shared types and game data (ADR7) live in one place with one CI pipeline, and changes across client and server are atomic. It matches the workspace's single source repository.

## ADR13: Rollout strategy

Release 1 is public (D-14) and launch is blocked by the legal and asset reviews (OQ-15, OQ-16). Later Release Phases add Levels by data and content.

**Status:** decided

### Decision

No public rollout in Release 1: the MVP is delivered as a local installation (ADR3) and shown and tested on one machine. The Public Release follows as a second step on free-tier hosting (PRD D-36); the provider is chosen then, after checking current limits. Holiday Modes and Available Levels stay switchable in server configuration, so a mode whose Skin is not signed off (D-22) can stay hidden.

### Rationale

A staged public rollout does not apply to a local-only Release 1. Configuration switches keep the benefit of hiding an unready mode at no extra cost. The rollout strategy for a hosted release is decided when hosting is in scope.

## ADR14: Google sign-in in the local Release 1

Raised by the local-only decision of ADR3. Google sign-in (FR-3) needs an OAuth client registered in a Google Cloud project and an internet connection from the machine running the MVP. Google accepts `http://localhost` redirect addresses, so it can work locally, but it is the one external service left in Release 1.

**Status:** decided

### Decision

Keep Google sign-in in Release 1. An OAuth client is registered in a Google Cloud project with an `http://localhost` redirect address; its client ID and secret are supplied through local configuration, never committed. The machine running the MVP needs internet access for Google sign-in.

### Rationale

Product owner decision (2026-12-18). FR-3, D-7, D-18 and UJ-1 stay in Release 1 as written, so nothing has to be rebuilt for the hosted release. The OAuth client is the one external dependency of the local Release 1; its owner is named with the PRD update.
