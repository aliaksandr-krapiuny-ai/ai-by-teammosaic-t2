---
id: "ff-7-leaderboard"
title: "Leaderboard"
kind: epic
type: "Epic"
status: published
parent_kind: "initiative"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
tracker_id: "FF-7"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-7"
created_at: "2026-12-18T10:05:07Z"
last_updated: "2026-12-18T10:29:09Z"
last_synced: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "initiative-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
---

# Leaderboard

## Executive Summary

Players compete on a shared Leaderboard, ranked per Holiday Mode and overall, which gives them a reason to return across holidays and to master all three modes. This Epic PRD owns parent PRD §4.6 Leaderboard (FR-20…FR-22): the all-time ranking of Verified Players in a per-mode view by Best Score and an Overall view by Overall Score (D-4), limited to the top 100 plus the Player's own position (D-11), and kept fresh as new Best Scores arrive. It owns the Leaderboard screen of the experience spec and realizes UJ-4. In Release 1 the Leaderboard is filled by the project team, QA, stakeholders and Vention colleagues playing on the demo machine (D-25).

## Scope

### In Scope

1. Overall and per-mode views (FR-20). Evidence: [EXPERIENCE.md § Data (Leaderboard row), § Component Patterns (Tabs)](../design/EXPERIENCE.md); [PRD §4.6 FR-20](../prd-FF-1/prd.md).

- Filter tabs **Overall** (default), **Christmas / New Year**, **Saint Valentine's Day**, **Defender of the Fatherland Day**; arrow keys move and select, each selection loads the view, and the last tab is remembered for the browser session only.
- Per-mode view ordered by Best Score in that mode, descending; Overall view ordered by Overall Score (sum of the three per-mode Best Scores, an unplayed mode counts 0), descending.
- Each row shows Rank, Display Name ("Player") and score ("Best Score" or "Overall Score"); the Overall view also shows the per-mode Best Scores that make up the total.
- Ties share the rank, and the Player who reached the score first is listed first.
- Only Verified Players with a score above 0 in the selected view appear; Players hidden by moderation (FR-25) don't appear.
- Screen states: skeleton rows while loading; empty state "No ranked Players yet — be the first!"; error state "Couldn't load the Leaderboard." with Retry.
- Navigation: reached from Mode Select and from end screens (with the Run's mode preselected); Esc/Back returns to Mode Select.

2. Top 100 and own position (FR-21). Evidence: [EXPERIENCE.md § Data (Leaderboard row), § Key Flows, Flow 4](../design/EXPERIENCE.md); [PRD §4.6 FR-21](../prd-FF-1/prd.md).

- At most the top 100 rows of the selected view, with no paging and no search.
- Own row highlighted in place and marked "(you)" when the Player is in the top 100.
- Own row (rank, Display Name, score) pinned at the bottom of the list, visually separated, when the Player is outside the top 100.
- Own-row messages in place of the pinned row: "Play this mode to get ranked" (no score above 0 in the selected view) and "Verify your email to get ranked" (unverified Player).
- Own row exposed to screen readers with the accessible name "your rank".

3. Freshness (FR-22). Evidence: [EXPERIENCE.md § Component Patterns (Leaderboard table)](../design/EXPERIENCE.md); [PRD §4.6 FR-22](../prd-FF-1/prd.md).

- A new Best Score appears in both the per-mode and the Overall view within 10 seconds of the Best Score changing (at a Boss defeat or at the end of a Run).
- The Leaderboard refreshes on open and on tab change, and offers a manual refresh control.
- The view may show previous values while a final score submission is still retrying.

### User Value

- Players can see where they stand overall and in each Holiday Mode, compare results with colleagues and other Players, and are motivated to climb the Overall ranking by mastering every mode.
- A Player outside the top 100 still sees their own rank, and an unranked Player learns what to do to get ranked (play the mode or verify the email).

## Dependencies

- Depends on [FF-5](https://forge-first-project.youtrack.cloud/issue/FF-5): validated Best Scores per Holiday Mode, which are the ranking values of the per-mode views and the inputs of the Overall Score.
- Consumes from [FF-3](https://forge-first-project.youtrack.cloud/issue/FF-3): the Verified flag (only Verified Players are ranked) and the Display Name shown in each row.
- Consumes from [FF-8](https://forge-first-project.youtrack.cloud/issue/FF-8): the hidden-Player flag and removed scores. [FF-8](https://forge-first-project.youtrack.cloud/issue/FF-8) is delivered later, so hiding and score removal are applied on the Leaderboard once that Epic exists.

## Out Of Scope

- Time-windowed Leaderboards (daily, weekly or seasonal), Leaderboard paging and search: excluded by the parent PRD §8; the Leaderboard is all-time only.
- Score validation and the Best Score rules: owned by `ff-5-campaign-progress`.
- Moderation actions (hiding or unhiding a Player, removing scores, force-renaming Display Names): owned by `ff-8-admin-moderation`; this Epic only respects their outcome.

## Open Questions

### Q1: Hidden Player's own row

**Status:** open
**Resolver:** product owner
**Deadline:** before this Epic's stories are planned

FR-20 excludes Players hidden by moderation from the Leaderboard, so a hidden Player would see no own row; FR-21 says the logged-in Player always sees their own standing. The experience spec currently shows "hidden by moderation → no own row, no message" and asks the PRD owner to confirm that FR-20 wins (EXPERIENCE.md Open Questions).

#### Options

- **Option A: FR-20 wins** - a hidden Player sees no own row and no message; hidden Players never appear on any Leaderboard view.
- **Option B: FR-21 wins** - the hidden Player's own row is shown only to that Player; other Players never see it.

## User Journeys

- **UJ-4. Marina checks where she stands.**
  Marina has played the Saint Valentine's Day and Defender of the Fatherland Day modes. She opens the **Leaderboard**, which defaults to Overall. Her Overall Score is the sum of her two per-mode Best Scores, which ranks her 143rd. She isn't in the top 100, so her row is pinned at the bottom of the list. She switches the filter to "Saint Valentine's Day" and sees herself at rank 37, highlighted within the list.

## Rule Blocks

- None.

## Functional Requirements

### Parent PRD FRs

#### FR-20: Leaderboard views and filters
A Player can view the Leaderboard filtered by Holiday Mode or Overall.

**Acceptance criteria:**
- Filter options: **Overall** (default), **Christmas / New Year**, **Saint Valentine's Day**, **Defender of the Fatherland Day**.
- Per-mode view: rows ordered by Best Score in that mode, descending. Overall view: rows ordered by Overall Score (the sum of the three per-mode Best Scores, where an unplayed mode counts 0), descending.
- Each row shows Rank, Display Name and score. The Overall view also shows the per-mode Best Scores that make up the total. [ASSUMPTION.]
- Ties share the rank, and the Player who reached the score first is listed first. [ASSUMPTION.]
- Only Verified Players with a score above 0 in the selected view appear. Players hidden by moderation don't appear.

#### FR-21: Top 100 and own position
The Leaderboard shows the top 100, and the logged-in Player always sees their own standing (D-11).

**Acceptance criteria:**
- At most the top 100 rows of the selected view are shown. There is no paging or search.
- If the Player is in the top 100, their row is highlighted in place.
- If the Player is outside the top 100, their row (rank, Display Name, score) is pinned at the bottom of the list, visually separated from it.
- A Player with no score above 0 in the selected view sees "Play this mode to get ranked" in place of the pinned row. An unverified Player sees "Verify your email to get ranked".

#### FR-22: Freshness
The Leaderboard reflects new Best Scores promptly.

**Acceptance criteria:**
- A new Best Score appears in both the per-mode and Overall views within 10 seconds of the Best Score changing (at a Boss defeat or at the end of a Run). [ASSUMPTION.]

### Epic-specific FRs

- None.

## Non-Functional Requirements

Canonical NFR definitions live in the parent PRD § Non-Functional Requirements. This epic applies the following NFRs:

| NFR | Epic-specific applicability |
|---|---|
| NFR-PERF-4 | Applies to the Leaderboard API part only: Leaderboard calls respond in no more than 500 ms (p95); the Run-start, Boss-defeat, score-submit and Checkpoint-save parts belong to other Epics. |
| NFR-PRIV-1 | Applies to the Leaderboard display only: rows show the Display Name and never the email, and the Leaderboard is visible only to logged-in Players. |
| NFR-REL-2 | Applies from the Public Release only, to the Leaderboard API part of the 99.5% monthly availability target; not a Release 1 requirement. |
| NFR-A11Y-1 | Applies to the Leaderboard screen: filter tabs and table are fully keyboard-operable and meet WCAG 2.1 AA contrast. |
