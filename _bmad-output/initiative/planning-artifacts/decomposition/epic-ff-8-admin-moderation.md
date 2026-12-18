---
id: "ff-8-admin-moderation"
title: "Admin tool and moderation"
kind: epic
type: "Epic"
status: published
parent_kind: "initiative"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
tracker_id: "FF-8"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-8"
created_at: "2026-12-18T10:05:07Z"
last_updated: "2026-12-18T10:29:09Z"
last_synced: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "initiative-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
  - path: "_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md"
    kind: "initiative-architecture"
---

# Admin tool and moderation

## Executive Summary

This Epic PRD covers the internal Admin tool that lets an Admin correct the Leaderboard and moderate Display Names (parent PRD FR-25, NFR-SEC-5). It owns the separate Admin sign-in and role, Player search and detail, Best Score removal, Checkpoint and Banked Score reset, hide and unhide, forced rename (including the Player-side Forced rename modal), and the audit log and per-Player rejected-submission log. An internal admin tool with minimal UI is acceptable in Release 1, which runs locally with a seeded Admin account (architecture ADR5).

## Scope

### In Scope

1. Admin sign-in and access separation (NFR-SEC-5; seeded Admin account, separate login; a Player session at the Admin URL sees "Not found"). Evidence: [initiative architecture, ADR5](../architecture/initiative-architecture.md); [EXPERIENCE.md § Information Architecture (Admin tool), § State Patterns (Admin tool)](../design/EXPERIENCE.md); [PRD NFR-SEC-5](../prd-FF-1/prd.md).

- Admin accounts live in the product's own auth, in a separate table with the Admin role, and are created by a seed/CLI script; no Admin account is created from a Player Account.
- A separate Admin sign-in, distinct from Player login, at the Admin tool's separate internal URL.
- No session at the Admin URL leads to Admin sign-in; a Player session at the Admin URL sees a generic "Not found", and Admin functions are never revealed.
- Every Admin function requires the Admin role and is audited (see feature 5).
- The dev team holds the seeded Admin account for Release 1 (PRD D-32).

2. Player search and detail. Evidence: [EXPERIENCE.md § Data (Admin — Player search, Admin — Player detail), Flow 7 steps 1–2](../design/EXPERIENCE.md).

- Search by Display Name, case-insensitive contains match, sorted alphabetically; first 50 results shown with "Refine your search" when more match; deleted Accounts never appear.
- Result rows show Display Name (placeholder plus "Rename pending" after a force rename), Verified, Hidden, Overall Score and rejected count (90 days).
- Player detail shows Display Name, Account email (Admin only, never shown to Players), Verified and Hidden flags, and per Holiday Mode the Checkpoint, Banked Score and Best Score.
- Empty states "No Players match" and loading skeleton per § State Patterns.

3. Score and progress corrections, hide and unhide (FR-25: remove a Best Score with fallback, reset Checkpoint and Banked Score, hide/unhide). Evidence: [EXPERIENCE.md § Component Patterns (Admin action with reason), Flow 7 steps 3–5](../design/EXPERIENCE.md); [PRD FR-25](../prd-FF-1/prd.md).

- Remove a specific Best Score per mode: the Best Score falls back to the highest remaining validated Run Score kept in Run records for that mode, or 0; the Banked Score is lowered to the Best Score when it is higher.
- Reset a Player's progress per mode: Checkpoint back to Level 1 and Banked Score to 0.
- Hide a Player from all Leaderboard views, and unhide to reverse it.
- Each action opens a Confirm dialog with an effect preview (for example "Best 52,300 → 41,000; Banked lowered to 41,000") and a mandatory Reason; Confirm stays disabled until the Reason is non-empty; Cancel is the default focus.
- Result: "Saved" toast, audit row and refreshed detail; on failure "Couldn't save — try again." and the action is not applied.

4. Forced rename (Admin action plus the Player-side Forced rename modal). Evidence: [EXPERIENCE.md § Component Patterns (Admin action with reason, Forced rename modal), § Information Architecture row 14, Flow 7 step 6](../design/EXPERIENCE.md); [PRD FR-25](../prd-FF-1/prd.md).

- Admin force rename replaces the Display Name at once with a server-assigned placeholder (for example "Player-4821"), shown on the Leaderboard and to everyone until the Player chooses a new name; preview "<old name> → Player-4821".
- The Admin tool shows "Rename pending" while the placeholder is in place.
- On the Player's next screen or Run, a blocking Forced rename modal ("Your Display Name was changed by a moderator. Choose a new one.") appears, with no close and no Esc; Save is always reachable by keyboard.
- The new name follows the same Display Name rules, including the profanity filter on rename; field errors are shown in place; on save the new name replaces the placeholder everywhere and the Player continues to the requested screen or Run.

5. Audit log and rejected-submission log. Evidence: [EXPERIENCE.md § Data (Admin — audit log, Admin — Player detail rejected log)](../design/EXPERIENCE.md); [PRD FR-25, NFR-PRIV-2](../prd-FF-1/prd.md).

- Every Admin action is recorded with the Admin, time, target (plus mode if any), action, mandatory reason and Before → After (force rename: old Display Name → placeholder).
- Audit log is newest first, filterable by Player and by Admin, read-only with no edit or delete, kept 24 months, with the Player shown as a pseudonymous ID after Account deletion; empty state "No actions yet".
- Per-Player rejected-submission log in Player detail: time, mode, Run ID, type (Boss-defeat / final), reported score and failed check (score ceiling / minimum time / order / expired); newest first, all retained entries (90 days), no paging; empty state "No rejected submissions".

### User Value

- An Admin can find a reported Player, review their progress and rejected submissions, and correct the Leaderboard or remove an offensive Display Name with a recorded reason.
- Players see a Leaderboard cleaned of offensive names and implausible scores, and a renamed Player is told why and chooses a new name before continuing.
- Every moderation decision is traceable to an Admin, time and reason.

## Dependencies

- Depends on [FF-3](https://forge-first-project.youtrack.cloud/issue/FF-3): Accounts, Display Names and the profanity filter applied on rename must exist before search, detail and forced rename work.
- Depends on [FF-7](https://forge-first-project.youtrack.cloud/issue/FF-7): hide and Best Score removal take effect on its views (hidden Players and changed scores show there).
- Consumes from [FF-5](https://forge-first-project.youtrack.cloud/issue/FF-5): Run records (for Best Score fallback), the rejected-submission log, Checkpoints and Banked Scores.

## Out Of Scope

- Company SSO and MFA for Admins — revisited for the Public Release when the product is hosted (architecture ADR5).
- Self-service data export — data copies are delivered manually by the Admin on request; no self-service export in Release 1 (PRD FR-23).
- Player-initiated rename — only the Admin-forced rename and its modal are in this Epic.
- Account deletion by the Player — owned by `ff-3-player-accounts`.

## User Journeys

- None.

*Applicability note:* None of UJ-1..UJ-4 apply to this Epic. Its design journey is EXPERIENCE.md Flow 7 (Admin Irina handles a reported Display Name).

## Rule Blocks

- None.

## Functional Requirements

### Parent PRD FRs

#### FR-25: Moderation
An Admin can correct the Leaderboard and moderate Display Names.

**Acceptance criteria:**
- An Admin can remove a specific Best Score. The Best Score then falls back to the highest remaining validated Run Score kept in Run records (NFR-PRIV-2) for that mode, or 0. If the Banked Score in that mode is now higher than the Best Score, it is lowered to the Best Score.
- An Admin can reset a Player's Checkpoint and Banked Score in a mode, and hide or unhide a Player from all Leaderboard views.
- An Admin can force-rename an offensive Display Name. The Player must choose a new one before their next screen or Run.
- Every Admin action is recorded with the Admin, time, target and reason.
- An Admin can see the log of rejected submissions per Player.
- An internal admin tool with minimal UI is acceptable in Release 1. [ASSUMPTION.]

### Epic-specific FRs

- None.

## Non-Functional Requirements

Canonical NFR definitions live in the parent PRD § Non-Functional Requirements. This epic applies the following NFRs:

| NFR | Epic-specific applicability |
|---|---|
| NFR-SEC-5 | Admin functions use a separate seeded Admin role and login, are unreachable from Player Accounts ("Not found"), and every action is audited. |
| NFR-PRIV-1 | Here applies to the Admin tool: Account email is shown only to Admins in Player detail, never to Players. |
| NFR-PRIV-2 | Here applies to audit entries (kept 24 months, Player pseudonymised after Account deletion) and the 90-day rejected-submission log shown to Admins. |
| NFR-A11Y-1 | Here applies to the Admin tool and the Forced rename modal: fully keyboard-operable with WCAG 2.1 AA contrast. |
