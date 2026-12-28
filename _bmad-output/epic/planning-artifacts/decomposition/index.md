---
parent_kind: epic
parent_prd: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
parent_tracker_id: "FF-4"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-4"
status: complete
approved: true
steps_completed:
  - step-01-gather-context-and-route
  - step-02-gate-and-plan
  - step-03-carve-children
  - step-04-validate-and-finalize
  - step-01-sync
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
    kind: "epic-prd"
  - path: "_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md"
    kind: "epic-architecture"
  - path: "_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md"
    kind: "initiative-architecture"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
created_at: "2026-12-28T00:00:00Z"
last_updated: "2026-12-28"
completed_at: "2026-12-28T00:00:00Z"

# STATUS DEFINITIONS (child_status[*].status) — this is the full set; never write a value outside it:
#   - pending: planned child, no child file carved yet
#   - in-progress: child file is being carved (step-03/step-04)
#   - approved: child file carved and self-checks passed, not yet synced to the tracker
#   - failed: carving or validation failed for this child
#   - published: child synced to the issue tracker by vention-decomposition-sync
# Transitions: pending -> in-progress -> approved | failed ; approved -> published
# (re-syncing an already-published child leaves it published).
child_status:
  "ff-18-playable-christmas-game":
    kind: pbi
    type: "User Story"
    order: 1
    output_file: "userstory-ff-18-playable-christmas-game.md"
    status: published
    tracker_id: "FF-18"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-18"
    covers: "FR8, FR9, FR10, FR17, FR18, NFR-PERF-1, NFR-PERF-2, NFR-PRIV-3, NFR-COMP-1, NFR-COMP-2, NFR-EVO-3"
  "ff-19-holidays-and-sound":
    kind: pbi
    type: "User Story"
    order: 2
    output_file: "userstory-ff-19-holidays-and-sound.md"
    status: published
    tracker_id: "FF-19"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-19"
    covers: "FR8, NFR-A11Y-1, NFR-EVO-3"
  "ff-20-power-ups-and-bonus-targets":
    kind: pbi
    type: "User Story"
    order: 3
    output_file: "userstory-ff-20-power-ups-and-bonus-targets.md"
    status: published
    tracker_id: "FF-20"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-20"
    covers: "FR11, FR17, FR18, FR19, NFR-A11Y-2, NFR-EVO-3"
  "ff-21-new-enemies-bosses-and-bonus-levels":
    kind: pbi
    type: "User Story"
    order: 4
    output_file: "userstory-ff-21-new-enemies-bosses-and-bonus-levels.md"
    status: published
    tracker_id: "FF-21"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-21"
    covers: "FR9, FR10, FR17, NFR-PERF-1"
  "ff-22-pause-quit-and-end-screens":
    kind: pbi
    type: "User Story"
    order: 5
    output_file: "userstory-ff-22-pause-quit-and-end-screens.md"
    status: published
    tracker_id: "FF-22"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-22"
    covers: "FR12, FR17, FR18, NFR-REL-1, NFR-A11Y-1, NFR-EVO-3"
---

# Epic FF-4 — Fixed-shooter gameplay

## Parent Reference

[FF-4](https://forge-first-project.youtrack.cloud/issue/FF-4) — [Epic PRD](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## ff-18-playable-christmas-game — Playable Christmas game (FF-18)

**Type:** User Story
**Depends on:** —
[pbi file](./userstory-ff-18-playable-christmas-game.md)

## ff-19-holidays-and-sound — Three holidays and sound (FF-19)

**Type:** User Story
**Depends on:** ff-18-playable-christmas-game
[pbi file](./userstory-ff-19-holidays-and-sound.md)

## ff-20-power-ups-and-bonus-targets — Power-ups and Bonus Targets (FF-20)

**Type:** User Story
**Depends on:** ff-18-playable-christmas-game
[pbi file](./userstory-ff-20-power-ups-and-bonus-targets.md)

## ff-21-new-enemies-bosses-and-bonus-levels — New Enemies, Bosses and bonus Levels (FF-21)

**Type:** User Story
**Depends on:** ff-20-power-ups-and-bonus-targets
[pbi file](./userstory-ff-21-new-enemies-bosses-and-bonus-levels.md)

## ff-22-pause-quit-and-end-screens — Pause, Quit and end screens (FF-22)

**Type:** User Story
**Depends on:** ff-21-new-enemies-bosses-and-bonus-levels
[pbi file](./userstory-ff-22-pause-quit-and-end-screens.md)

## Open risks

- The FF-4 ticket, parent PRD, design, initiative architecture and FF-5 Epic PRD still carry the old requirements; see [ff-4-drift-resolutions.md](../ff-4-drift-resolutions.md). The FF-4 ticket was re-read at sync and left unchanged.
- Until the last story, the game has only a simple pause and Game Over.

## Coverage

| Parent requirement | Covered by |
|---|---|
| FR8 | ff-18-playable-christmas-game, ff-19-holidays-and-sound |
| FR9 | ff-18-playable-christmas-game, ff-21-new-enemies-bosses-and-bonus-levels |
| FR10 | ff-18-playable-christmas-game, ff-21-new-enemies-bosses-and-bonus-levels |
| FR11 | ff-20-power-ups-and-bonus-targets |
| FR12 | ff-22-pause-quit-and-end-screens |
| FR17 | ff-18-playable-christmas-game, ff-20-power-ups-and-bonus-targets, ff-21-new-enemies-bosses-and-bonus-levels, ff-22-pause-quit-and-end-screens |
| FR18 | ff-18-playable-christmas-game, ff-20-power-ups-and-bonus-targets, ff-22-pause-quit-and-end-screens |
| FR19 | ff-20-power-ups-and-bonus-targets |
| NFR-PERF-1 | ff-18-playable-christmas-game, ff-21-new-enemies-bosses-and-bonus-levels |
| NFR-PERF-2 | ff-18-playable-christmas-game |
| NFR-REL-1 | ff-22-pause-quit-and-end-screens |
| NFR-PRIV-3 | ff-18-playable-christmas-game |
| NFR-COMP-1 | ff-18-playable-christmas-game |
| NFR-COMP-2 | ff-18-playable-christmas-game |
| NFR-A11Y-1 | ff-19-holidays-and-sound, ff-22-pause-quit-and-end-screens |
| NFR-A11Y-2 | ff-20-power-ups-and-bonus-targets |
| NFR-EVO-3 | ff-18-playable-christmas-game, ff-19-holidays-and-sound, ff-20-power-ups-and-bonus-targets, ff-22-pause-quit-and-end-screens |

## Validation

- Parent-requirement coverage: 100% covered
- Ordering: passed
- Full details: [validation-report.md](validation-report.md)

## Next Steps

The five children are published to YouTrack as FF-18..FF-22.
