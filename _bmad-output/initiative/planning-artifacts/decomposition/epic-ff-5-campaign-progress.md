---
id: "ff-5-campaign-progress"
title: "Levels, Bosses, Checkpoints and fair scoring"
kind: epic
type: "Epic"
status: published
parent_kind: "initiative"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
tracker_id: "FF-5"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-5"
created_at: "2026-12-18T10:05:07Z"
last_updated: "2026-12-18T10:29:09Z"
last_synced: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "initiative-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
---

# Levels, Bosses, Checkpoints and fair scoring

## Executive Summary

This Epic PRD turns the fixed-shooter gameplay into a 100-Level campaign per Holiday Mode, delivered in Release Phases starting with Levels 1–30 in Release 1. It owns the Mode Select home and the Mode-entry chooser, the Level sequence and difficulty curve, Boss Levels every 10th Level, the Checkpoint and Banked Score saved at each Boss defeat, Continue with the Banked Score, and the server-side Run validation that keeps Checkpoints, Banked Scores and Best Scores fair. The business outcome is that a Player can pick up any mode days or weeks later from their Checkpoint with their score intact (UJ-3), and that the Leaderboard ranks only validated Best Scores. It carves FR-6, FR-13, FR-14, FR-15, FR-16 and FR-24 from the parent PRD (§4.2, §4.4, §4.8).

## Scope

### In Scope

1. Mode Select and mode-entry chooser (FR-6). Evidence: [EXPERIENCE.md § Data › Mode Select tile](../design/EXPERIENCE.md#mode-select-tile), [§ Component Patterns (Mode tile, Mode-entry chooser)](../design/EXPERIENCE.md#component-patterns), [§ State Patterns (Mode Select, Mode-entry chooser)](../design/EXPERIENCE.md#state-patterns).

- Mode Select (home) shows three Holiday Mode tiles in fixed order (Christmas / New Year, Saint Valentine's Day, Defender of the Fatherland Day), always available regardless of the calendar date.
- Each tile shows the Player's Checkpoint Level, Banked Score and Best Score from the server, with the tile states unplayed ("Not played yet"), in progress, locked ("New levels coming soon") and completed ("Mode complete"); the Banked Score never shows above the Best Score.
- Activating a tile opens the Mode-entry chooser: "Continue from Level N — X pts" (primary, initial focus) when the Checkpoint is above Level 1 and Available, and "Start from Level 1" with the note "Your Checkpoint and Banked Score are kept."
- Locked Continue is shown disabled with "New levels coming soon" and "We'll unlock Level N in a future update."; completed or Checkpoint 1 offers Start only; Esc closes the chooser.
- Loading, empty and error states: skeleton tiles, "Couldn't load your progress." + Retry, busy while requesting a Run ID, Run-start limit message inline and "Couldn't start the Run." + Retry.
- Keyboard operation: arrow keys move between tiles, Enter/click opens the chooser, focus moves into the chooser and returns to the tile on close.

2. Levels 1–30 and Release Phases (FR-13). Evidence: [PRD §4.4](../prd-FF-1/prd.md#44-levels-difficulty--bosses), [EXPERIENCE.md § Component Patterns (Level interstitial)](../design/EXPERIENCE.md#component-patterns).

- Levels 1–30 available in every Holiday Mode: 27 standard Levels and 3 Boss Levels per mode, played in order within a Run.
- Clearing Level N below the Last Available Level advances the Run to Level N+1 with Lives and Run Score kept, through the Level interstitial ("Level N", or "Boss incoming" before a Boss Level).
- Clearing the Last Available Level ends the Run with the "More levels coming soon" outcome (or "Mode complete" at Level 100); nothing follows Level 100.
- The set of Available Levels is data, so a later Release Phase adds Levels by shipping content and data only, and saved Checkpoints waiting beyond the Last Available Level (for example 31) unlock as soon as that Level ships.

3. Difficulty curve (FR-14). Evidence: [PRD §4.4 FR-14](../prd-FF-1/prd.md#fr-14-difficulty-curve) (not a UI feature).

- Within a Level, Formation movement speed and fire rate rise as Enemies are destroyed.
- From one standard Level to the next, exactly one parameter rises, alternating speed and fire rate; Boss Levels are skipped and the alternation resumes after them.
- Each successive Boss in a mode has more health and/or more complex attack patterns than the previous one.
- Step sizes and Boss parameters are data, tunable per Level and per mode.

4. Boss Levels and Checkpoint save (FR-15). Evidence: [EXPERIENCE.md § State Patterns (Boss defeat)](../design/EXPERIENCE.md#state-patterns), [§ Key Flows, Flow 3](../design/EXPERIENCE.md#flow-3--uj-3-olga-returns-keeps-her-score-and-beats-the-level-20-boss).

- Boss Levels 10, 20 and 30 per mode in Release 1: one Boss with a visible health bar and at least two attack patterns, Cover Shields present, no regular Enemies and no Bonus Targets.
- The Boss-defeat event is validated by the server before it changes anything, then the Checkpoint advances to Level 10·k+1 and the Banked Score becomes the validated Run Score (Boss bonus included), saved immediately; for the Level 100 Boss the mode becomes completed.
- Replay of the Checkpoint Boss raises the Banked Score to the higher value; a lower Boss changes nothing; the Checkpoint never moves backwards; the Best Score is raised whenever a new Banked Score exceeds it.
- Confirmation feedback: "Checkpoint saved: Level N" or "Banked Score raised: X pts" toasts, no toast when nothing changes, announced politely to screen readers.
- Save recovery: HUD notice "Couldn't save your Checkpoint yet — retrying." while play continues; on session expiry the save is held in memory and sent after re-login, in Level order with the same Run ID, before the final submission.

5. Continue with Banked Score (FR-16). Evidence: [EXPERIENCE.md § Component Patterns (Mode-entry chooser)](../design/EXPERIENCE.md#component-patterns), [§ Key Flows, Flow 3](../design/EXPERIENCE.md#flow-3--uj-3-olga-returns-keeps-her-score-and-beats-the-level-20-boss).

- Continue starts a new Run at the Checkpoint Level with 3 Lives and a Run Score equal to the Banked Score.
- Start from Level 1 starts a Run with a Run Score of 0 and keeps the Checkpoint and Banked Score.
- Checkpoint and Banked Score are stored per Account and per mode on the server, the same on any desktop browser the Player logs in from.
- The Best Score is never lower than the Banked Score, so a Continued Run that scores nothing more, or is abandoned, leaves the Best Score unchanged.

6. Server-side Run validation (FR-24). Evidence: [PRD §4.8 FR-24](../prd-FF-1/prd.md#fr-24-server-side-run-validation), [EXPERIENCE.md § State Patterns](../design/EXPERIENCE.md#state-patterns), [§ Voice and Tone › Microcopy](../design/EXPERIENCE.md#microcopy).

- Run start issues a server Run ID bound to the Account, Holiday Mode, start Level and starting Run Score (0 or the Banked Score), expiring after 24 hours.
- Each Run ID accepts exactly one final score submission and one Boss-defeat event per Boss Level from the first Boss Level at or after the start Level, in Level order.
- Every submission is rejected and logged when the Run Score exceeds the starting Run Score plus the data-defined maximum points of the Levels cleared, or when the elapsed time is below the data-defined minimum for those Levels.
- Run starts and submissions are rate-limited per Account.
- A validated final submission that exceeds the Player's Best Score in that mode updates the Best Score; a rejected one shows "Score could not be verified. Your previous scores are kept." and keeps the previous Best Score, Checkpoint and Banked Score.
- Run records and the rejected-submission log are kept for the retention period (NFR-PRIV-2).

### User Value

- Players choose any Holiday Mode at any time and see at a glance where they stand in each: Checkpoint, Banked Score and Best Score.
- Players play a long campaign across many short sessions, resuming after the highest defeated Boss without losing the score earned before it.
- Players feel progress as difficulty rises Level by Level and as each Boss falls and saves their Checkpoint.
- Players know when new Levels are coming, and their waiting Checkpoint unlocks as soon as a Release Phase ships them.
- Players trust that Checkpoints, Banked Scores and Best Scores come only from validated Runs, so the Leaderboard is fair.

## Dependencies

- Depends on [FF-4](https://forge-first-project.youtrack.cloud/issue/FF-4): Run events and the Run Score (Level clears, Boss destruction, Game Over, Quit, abandoned Runs and the final submission) that this Epic validates and turns into Checkpoints, Banked Scores and Best Scores.
- Produces for [FF-7](https://forge-first-project.youtrack.cloud/issue/FF-7): validated Best Scores per Holiday Mode.
- Produces for [FF-8](https://forge-first-project.youtrack.cloud/issue/FF-8): Run records, the rejected-submission log, and the Checkpoints and Banked Scores that Admins correct.

## Out Of Scope

- Boss and Enemy art, backgrounds and music — owned by `ff-6-holiday-skins`.
- The scoring point table, Lives, Power-ups and end screens — owned by `ff-4-core-gameplay`.
- Leaderboard views — owned by `ff-7-leaderboard`.
- Admin corrections of Best Scores, Checkpoints and Banked Scores — owned by `ff-8-admin-moderation`.
- Levels 31–100 (63 standard Levels and 7 Bosses per mode) — later Release Phases, sized by OQ-13.
- Server-authoritative anti-cheat (replay or simulation verification) — deferred to later hardening (PRD §9.3).

## Open Questions

### Q1: OQ-13 Release Phase block size and cadence

**Status:** open
**Resolver:** product owner
**Deadline:** before planning Levels 31+

Release 1 ships Levels 1–30 in every Holiday Mode. The block size and cadence of the later Release Phases up to Level 100 are not decided, and they drive Epic planning for content. Not blocking for Release 1: each Release Phase is a content and data release (NFR-MNT-1), and Checkpoints waiting beyond the Last Available Level unlock when the next Level ships.

#### Options

- **Option A: +10 Levels per phase** - smaller, more frequent content releases.
- **Option B: +35 Levels twice** - two larger content releases to reach Level 100.

## User Journeys

- **UJ-3. Olga returns, keeps her score and beats the Level 20 boss.**
  A few days later Olga logs in again at the demo machine and picks Christmas / New Year. Her Checkpoint is Level 11. The tile shows **Continue from Level 11 — 18,400 pts**, which is her **Banked Score**. She continues, and her Run Score starts at 18,400. She later faces the Level 20 **Boss**, a large devil with a health bar and its own attack patterns.
  - **Climax:** the Boss is destroyed, a Boss bonus is added, and her Checkpoint advances to Level 21 with her new Run Score banked.
  - **Resolution:** she loses her last Life on Level 23. Her Best Score updates to the higher Run Score, and the next Continue starts from Level 21 with the newly Banked Score.

## Rule Blocks

- None.

## Functional Requirements

### Parent PRD FRs

#### FR-6: Mode Select
A Player can choose any of the three Holiday Modes at any time. Realizes UJ-1, UJ-3.

**Acceptance criteria:**
- Mode Select shows all three Holiday Modes. They are always available, regardless of the calendar date (D-5).
- Each tile shows the Player's Checkpoint Level, Banked Score and Best Score in that mode.
- Choosing a mode always offers **Start from Level 1**, and **Continue from Level N (Banked Score)** when the Checkpoint is above Level 1 and is an Available Level.
- If the Checkpoint lies beyond the Last Available Level (for example 31 in Release 1), Continue is shown disabled with a "New levels coming soon" note. Start from Level 1 stays available.
- If the Player has defeated the Level 100 Boss, the tile shows the mode as **completed** ("Mode complete"), Continue is hidden, and Start from Level 1 stays available (D-10).

#### FR-13: Levels and Release Phases
Each Holiday Mode contains Levels 1–100, played in order within a Run. Only the Available Levels are playable.

**Acceptance criteria:**
- Release 1 makes Levels 1–30 available in every Holiday Mode: 27 standard Levels and 3 Boss Levels per mode.
- Clearing Level N, where N is below the Last Available Level, advances the Run to Level N+1 with the current Lives and Run Score kept.
- Clearing the Last Available Level ends the Run. If the Last Available Level is below 100, the end screen says "More levels coming soon". If it is Level 100, the end screen says "Mode complete". There is nothing after Level 100: no endless mode and no loop (D-10).
- A later Release Phase adds Levels by shipping content and data only (NFR-MNT-1). Saved Checkpoints and Banked Scores stay valid, so a Player whose Checkpoint was waiting (for example at 31) can Continue as soon as that Level ships.
- The HUD always shows the Holiday Mode, Level number, Run Score and Lives remaining.

#### FR-14: Difficulty curve
Difficulty increases within a Level, and from Level to Level one parameter at a time (D-19).

**Acceptance criteria:**
- Within a Level, Formation movement speed and fire rate increase as Enemies are destroyed.
- From one standard Level to the next, exactly one of two parameters rises, alternating: Formation movement speed first, then Enemy fire rate on the following Level, then speed again, and so on (Level 2: speed up; Level 3: fire rate up; Level 4: speed up; …). The other parameter is carried over unchanged.
- Boss Levels don't take part in the alternation. The standard Level after a Boss Level continues the alternation where it stopped.
- Bosses get stronger every 10 Levels: each successive Boss has more health and/or more complex attack patterns than the previous Boss in the same mode.
- Step sizes and Boss parameters live in data (tunable per Level and per mode) rather than being hard-coded (NFR-MNT-1).

#### FR-15: Boss Levels
Every 10th Level (10, 20 … 100) is a Boss Level.

**Acceptance criteria:**
- A Boss Level features one Boss with a visible health bar and at least two distinct attack patterns [ASSUMPTION], instead of a standard Formation. Cover Shields are present. There are no regular Enemies and no Bonus Targets (D-21). [ASSUMPTION: no regular Enemies alongside the Boss.]
- Destroying the Boss clears the Level and awards the Boss bonus.
- The Boss-defeat event is validated by the server (FR-24) before it changes anything.
- When a Player defeats the Boss of Level 10·k, and Level 10·k+1 is higher than their current Checkpoint, the Checkpoint becomes Level 10·k+1 (for the Level 100 Boss, the mode becomes completed instead, and the Checkpoint stays 100). At the same time, the Banked Score becomes the validated Run Score at that moment (including the Boss bonus). Both are saved on the server immediately, so a crash or Quit afterwards doesn't lose them.
- When the defeated Boss is the one that set the current Checkpoint (a replay), the Banked Score becomes the higher of the saved Banked Score and the current validated Run Score.
- Whenever a Boss defeat changes the Banked Score (either rule above) and the new Banked Score exceeds the Player's Best Score in the mode, the Best Score is raised to it at the same time.
- Defeating a lower Boss changes neither the Checkpoint nor the Banked Score. The Checkpoint never moves backwards.

#### FR-16: Checkpoint resume with Banked Score
A Player resumes a Holiday Mode from their Checkpoint, keeping the score earned before it (D-8). Realizes UJ-3.

**Acceptance criteria:**
- **Continue** starts a new Run at the Checkpoint Level with 3 Lives and a Run Score equal to the Banked Score.
- **Start from Level 1** starts a Run with a Run Score of 0, and does not reset the Checkpoint or the Banked Score.
- Checkpoint and Banked Score are stored per Account and per mode on the server, and are the same on any desktop browser the Player logs in from.
- The Best Score is never lower than the Banked Score (FR-15 raises it at the Boss defeat), so a Continued Run that scores nothing more leaves the Best Score unchanged, even if the Run is abandoned.

#### FR-24: Server-side Run validation
The server accepts Checkpoints, Banked Scores and scores only from validated Runs.

**Acceptance criteria:**
- Starting a Run obtains a server-issued Run ID bound to the Account, Holiday Mode, start Level and starting Run Score (0 or the Banked Score). Run IDs expire after 24 hours. [ASSUMPTION.]
- A Run ID accepts exactly one final score submission.
- A Run ID accepts one Boss-defeat event per Boss Level, starting from the first Boss Level at or after the Run's start Level. Events must arrive in Level order (for a Run starting at Level 11: Level 20, then Level 30).
- **Every** submission, both Boss-defeat events and the final score, is rejected and logged when the reported Run Score exceeds the starting Run Score plus the data-defined maximum points of the Levels cleared so far. It is also rejected when the elapsed time since Run start is below the data-defined minimum for those Levels.
- Run starts and submissions are rate-limited per Account. [ASSUMPTION: for example, 60 Run starts per hour.]
- A rejected submission shows the Player a neutral "score could not be verified" message. Their previous Best Score, Checkpoint and Banked Score are kept.
- Server-authoritative gameplay simulation or replay verification is out of scope for Release 1 (§9.3).

### Epic-specific FRs

- None.

## Non-Functional Requirements

Canonical NFR definitions live in the parent PRD § Non-Functional Requirements. This epic applies the following NFRs:

| NFR | Epic-specific applicability |
|---|---|
| NFR-PERF-4 | The Run-start, Boss-defeat, score-submit and Checkpoint-save API calls of this Epic respond in no more than 500 ms (p95); the Leaderboard calls belong to `ff-7-leaderboard`. |
| NFR-SEC-3 | The Run endpoints (Run start, Boss-defeat and final submissions) are rate-limited per Account here; login, registration, verification-email and password-reset limits belong to `ff-3-player-accounts`. |
| NFR-SEC-4 | Score, Banked Score and Checkpoint integrity is enforced server-side by this Epic's Run validation; the client is never the sole source of a score. |
| NFR-PRIV-2 | The 90-day retention applies to the Run records and rejected-submission logs this Epic creates; other retention rules belong to `ff-3-player-accounts` and `ff-8-admin-moderation`. |
| NFR-REL-1 | Checkpoint, Banked Score and Best Score writes at Boss defeats and validated submissions are durable; the client retry of failed final submissions belongs to `ff-4-core-gameplay`. |
| NFR-REL-2 | Public Release only: the 99.5% monthly availability target covers this Epic's save APIs (Run start, Boss-defeat and score submission). |
| NFR-A11Y-1 | Mode Select tiles and the Mode-entry chooser are fully keyboard-operable and meet WCAG 2.1 AA contrast. |
| NFR-MNT-1 | Level, difficulty and Boss parameters, the validation limits per Level, and the set of Available Levels are data-driven, so Release Phases and tuning need no engine change. |
