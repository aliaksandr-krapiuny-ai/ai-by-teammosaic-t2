---
parent_kind: initiative
parent_prd: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
status: complete
approved: true
steps_completed:
  - step-01-gather-context-and-route
  - step-02-gate-and-plan
  - step-03-carve-children
  - step-04-validate-and-finalize
  - step-01-sync
completed_at: "2026-12-18T10:11:19Z"
last_updated: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "epic-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
created_at: "2026-12-18T10:05:07Z"

# STATUS DEFINITIONS (child_status[*].status) — this is the full set; never write a value outside it:
#   - pending: planned child, no child file carved yet
#   - in-progress: child file is being carved (step-03/step-04)
#   - approved: child file carved and self-checks passed, not yet synced to the tracker
#   - failed: carving or validation failed for this child
#   - published: child synced to the issue tracker by vention-decomposition-sync
# Transitions: pending -> in-progress -> approved | failed ; approved -> published
# (re-syncing an already-published child leaves it published).
child_status:
  "ff-3-player-accounts":
    kind: epic
    type: "Epic"
    order: 1
    output_file: "epic-ff-3-player-accounts.md"
    status: published
  "ff-4-core-gameplay":
    kind: epic
    type: "Epic"
    order: 2
    output_file: "epic-ff-4-core-gameplay.md"
    status: published
  "ff-5-campaign-progress":
    kind: epic
    type: "Epic"
    order: 3
    output_file: "epic-ff-5-campaign-progress.md"
    status: published
  "ff-6-holiday-skins":
    kind: epic
    type: "Epic"
    order: 4
    output_file: "epic-ff-6-holiday-skins.md"
    status: published
  "ff-7-leaderboard":
    kind: epic
    type: "Epic"
    order: 5
    output_file: "epic-ff-7-leaderboard.md"
    status: published
  "ff-8-admin-moderation":
    kind: epic
    type: "Epic"
    order: 6
    output_file: "epic-ff-8-admin-moderation.md"
    status: published
---

# FF-1 Vention Holiday Invaders — Decomposition

## Decomposition Plan

- **Frame:** by player outcome — each Epic is an outcome a Player or an Admin can see and demo on the Release 1 demo machine.
- **Rationale:** every outcome needs several independently deliverable stories and more than a sprint, so all six are Epics and there are no direct PBIs. The local Release 1 setup (native installation scripts, repository) lands in the first story of `ff-3-player-accounts` instead of a technical Epic. Outcome boundaries follow the PRD features and the design surfaces, not FR numbering.
- **Ordering rationale:** Accounts gate every screen (FR-5), so they come first. The gameplay engine comes next; Campaign progress and Skins both build on it and can run in parallel. The Leaderboard ranks the Best Scores that Campaign progress validates and saves. The Admin tool moderates Accounts, scores and the Leaderboard, so it comes last.

## Business Epics

| # | Slug | Name | Type | Scope | Out Of Scope |
|---|---|---|---|---|---|
| 1 | [ff-3-player-accounts](./epic-ff-3-player-accounts.md) (FF-3) | Player accounts, login and privacy | Epic | 1. Release 1 demo-machine setup · 2. Email registration and verification · 3. Email login, logout and shared-machine session protections · 4. Google sign-in and onboarding · 5. Password reset · 6. Access control · 7. Privacy Notice, Terms, age confirmation and Account deletion · 8. Abuse controls: rate limits and profanity filter | Bot check (Public Release); Admin tool; internet hosting |
| 2 | [ff-4-core-gameplay](./epic-ff-4-core-gameplay.md) (FF-4) | Fixed-shooter gameplay | Epic | 1. Game screen, HUD and keyboard control · 2. Formation, Cover Shields and Bonus Targets · 3. Pause, Quit and abandoned Runs · 4. Scoring, Lives and end screens · 5. Power-ups · 6. Unsupported device and viewport notice | Per-mode art and audio (ff-6-holiday-skins); Levels, Bosses, Checkpoints and Run validation (ff-5-campaign-progress) |
| 3 | [ff-5-campaign-progress](./epic-ff-5-campaign-progress.md) (FF-5) | Levels, Bosses, Checkpoints and fair scoring | Epic | 1. Mode Select and mode-entry chooser · 2. Levels 1–30 and Release Phases · 3. Difficulty curve · 4. Boss Levels and Checkpoint save · 5. Continue with Banked Score · 6. Server-side Run validation | Levels 31–100; Boss and Enemy art (ff-6-holiday-skins); Leaderboard views |
| 4 | [ff-6-holiday-skins](./epic-ff-6-holiday-skins.md) (FF-6) | Three Holiday Mode Skins and content | Epic | 1. Christmas / New Year Skin · 2. Saint Valentine's Day Skin · 3. Defender of the Fatherland Day Skin · 4. Skin loading and per-mode asset packs · 5. Asset provenance records | Legal and cultural-sensitivity review (Public Release); item-level visual direction |
| 5 | [ff-7-leaderboard](./epic-ff-7-leaderboard.md) (FF-7) | Leaderboard | Epic | 1. Overall and per-mode views · 2. Top 100 and own position · 3. Freshness | Time-windowed boards, paging and search (PRD non-goals) |
| 6 | [ff-8-admin-moderation](./epic-ff-8-admin-moderation.md) (FF-8) | Admin tool and moderation | Epic | 1. Admin sign-in and access separation · 2. Player search and detail · 3. Score and progress corrections, hide and unhide · 4. Forced rename · 5. Audit log and rejected-submission log | Company SSO and MFA (Public Release); self-service data export |

## Delivery Map

| Order | Child | Depends on |
|---|---|---|
| 1 | ff-3-player-accounts | — |
| 2 | ff-4-core-gameplay | ff-3-player-accounts |
| 3 | ff-5-campaign-progress | ff-4-core-gameplay |
| 4 | ff-6-holiday-skins | ff-4-core-gameplay |
| 5 | ff-7-leaderboard | ff-5-campaign-progress |
| 6 | ff-8-admin-moderation | ff-3-player-accounts, ff-7-leaderboard |

## UX Alignment

| Design surface (EXPERIENCE.md) | Child |
|---|---|
| 1 Login page; 2 Onboarding step; 8 Registration form; 9 Forgot password; 10 Set new password; 11 Link expired; 12 Email verification landing; 13 Account menu + Delete-account confirmation; 17 Privacy Notice / Terms of Use | ff-3-player-accounts |
| 4 Game screen; 5 End screens; 15 Unsupported device / viewport notice | ff-4-core-gameplay |
| 3 Mode Select (home); 16 Mode-entry chooser | ff-5-campaign-progress |
| 18 Skin loading | ff-6-holiday-skins |
| 6 Leaderboard | ff-7-leaderboard |
| 7 Admin tool; 14 Forced rename | ff-8-admin-moderation |

## Journey Coverage

| Journey | Child |
|---|---|
| UJ-1 Olga signs up with Google and starts her first Christmas Run | ff-3-player-accounts (sign-up and onboarding); ff-4-core-gameplay (first Run and Game Over) |
| UJ-2 Pavel resets a forgotten password | ff-3-player-accounts |
| UJ-3 Olga returns, keeps her score and beats the Level 20 boss | ff-5-campaign-progress |
| UJ-4 Marina checks where she stands | ff-7-leaderboard |

## Requirement Ownership

| Child | Owned FRs | Referenced FRs |
|---|---|---|
| ff-3-player-accounts | FR-1, FR-2, FR-3, FR-4, FR-5, FR-23, FR-26 | — |
| ff-4-core-gameplay | FR-8, FR-9, FR-10, FR-11, FR-12, FR-17, FR-18, FR-19 | — |
| ff-5-campaign-progress | FR-6, FR-13, FR-14, FR-15, FR-16, FR-24 | — |
| ff-6-holiday-skins | FR-7 | — |
| ff-7-leaderboard | FR-20, FR-21, FR-22 | — |
| ff-8-admin-moderation | FR-25 | — |

## Rule and NFR Applicability

The parent PRD has no Rule Blocks.

| Child | NFRs |
|---|---|
| ff-3-player-accounts | NFR-PERF-3, NFR-SEC-1, NFR-SEC-2, NFR-SEC-3, NFR-PRIV-1, NFR-PRIV-2, NFR-PRIV-3, NFR-COMP-1, NFR-COMP-2, NFR-REL-2, NFR-A11Y-1, NFR-EVO-1, NFR-EVO-2, NFR-EVO-3 |
| ff-4-core-gameplay | NFR-PERF-1, NFR-PERF-2, NFR-REL-1, NFR-PRIV-3, NFR-COMP-1, NFR-COMP-2, NFR-A11Y-1, NFR-A11Y-2, NFR-EVO-3 |
| ff-5-campaign-progress | NFR-PERF-4, NFR-SEC-3, NFR-SEC-4, NFR-PRIV-2, NFR-REL-1, NFR-REL-2, NFR-A11Y-1, NFR-MNT-1 |
| ff-6-holiday-skins | NFR-PERF-3, NFR-A11Y-2, NFR-LEG-1, NFR-LEG-2, NFR-LEG-3, NFR-MNT-2, NFR-EVO-2, NFR-EVO-3 |
| ff-7-leaderboard | NFR-PERF-4, NFR-PRIV-1, NFR-REL-2, NFR-A11Y-1 |
| ff-8-admin-moderation | NFR-SEC-5, NFR-PRIV-1, NFR-PRIV-2, NFR-A11Y-1 |

## Parent Reference

- Initiative: FF-1 Vention Holiday Invaders — [prd.md](../prd-FF-1/prd.md)
- Drift check before decomposition: [ff-1-drift-resolutions.md](../ff-1-drift-resolutions.md)

## Validation

- FR ownership: 100% exactly once
- RB / NFR coverage: 100% at least once (parent has no Rule Blocks)
- Ordering: passed
- Full details: [validation-report.md](validation-report.md)

## Next Steps

The six Epics are published. Published to YouTrack under [FF-1](https://forge-first-project.youtrack.cloud/issue/FF-1) on 2026-12-18 as FF-3 to FF-8.
