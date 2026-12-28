---
id: "ff-21-new-enemies-bosses-and-bonus-levels"
title: "New Enemies, Bosses and bonus Levels"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: "FF-4"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-4"
tracker_id: "FF-21"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-21"
created_at: "2026-12-28T00:00:00Z"
last_updated: "2026-12-28"
last_synced: "2026-12-28T09:20:06Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
    kind: "epic-prd"
---

# PBI ff-21-new-enemies-bosses-and-bonus-levels: New Enemies, Bosses and bonus Levels

## Parent

[FF-4 Fixed-shooter gameplay](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## Deliverables

- Zig-zag Enemies that sway inside the Formation and diving Enemies that swoop at the Hero, joining as Levels rise and worth more than normal ones.
- Levels 5, 15 and 25 as bonus Levels: 15 s timed, no enemy fire, no Cover Shields, a Formation that never comes closer; clearing one pays double the usual Level-clear bonus, running out of time pays none.
- Simple Bosses on Levels 10, 20 and 30: one Boss with a visible health bar and two alternating attack patterns, tougher each time, Cover Shields present, no regular Enemies and no Bonus Targets; a Boss bonus larger than any Level-clear bonus.
- Clearing Level 30 ends the Run on a "More levels coming soon" screen with the Run Score.

## Acceptance criteria

1. **Given** a Level with diving Enemies, **When** a diver hits the unprotected Hero, **Then** one Life is lost.
2. **Given** bonus Level 5, **When** the time runs out with Enemies left, **Then** the next Level starts with no clear bonus.
3. **Given** Level 10, **When** the Boss's health reaches zero, **Then** the Boss bonus is shown and added and Level 11 starts.
4. **Given** Level 30, **When** the Boss is destroyed, **Then** "More levels coming soon" appears with the Run Score.
5. **Given** the reference mid-range laptop, **When** Boss Levels are played, **Then** gameplay holds 60 FPS.

## Depends on

- [FF-20](https://forge-first-project.youtrack.cloud/issue/FF-20)

## References

- epic-prd: [epic-ff-4-core-gameplay.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)
- epic-architecture: [fixed-shooter-gameplay-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
