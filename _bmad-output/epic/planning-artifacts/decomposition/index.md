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
  "playable-christmas-game":
    kind: pbi
    type: "User Story"
    order: 1
    output_file: "userstory-01-playable-christmas-game.md"
    status: approved
    covers: "FR8, FR9, FR10, FR17, FR18, NFR-PERF-1, NFR-PERF-2, NFR-PRIV-3, NFR-COMP-1, NFR-COMP-2, NFR-EVO-3"
  "holidays-and-sound":
    kind: pbi
    type: "User Story"
    order: 2
    output_file: "userstory-02-holidays-and-sound.md"
    status: approved
    covers: "FR8, NFR-A11Y-1, NFR-EVO-3"
  "power-ups-and-bonus-targets":
    kind: pbi
    type: "User Story"
    order: 3
    output_file: "userstory-03-power-ups-and-bonus-targets.md"
    status: approved
    covers: "FR11, FR17, FR18, FR19, NFR-A11Y-2, NFR-EVO-3"
  "new-enemies-bosses-and-bonus-levels":
    kind: pbi
    type: "User Story"
    order: 4
    output_file: "userstory-04-new-enemies-bosses-and-bonus-levels.md"
    status: approved
    covers: "FR9, FR10, FR17, NFR-PERF-1"
  "pause-quit-and-end-screens":
    kind: pbi
    type: "User Story"
    order: 5
    output_file: "userstory-05-pause-quit-and-end-screens.md"
    status: approved
    covers: "FR12, FR17, FR18, NFR-REL-1, NFR-A11Y-1, NFR-EVO-3"
---

# Epic FF-4 — Fixed-shooter gameplay

## Parent Reference

[FF-4](https://forge-first-project.youtrack.cloud/issue/FF-4) — [Epic PRD](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## playable-christmas-game — Playable Christmas game

**Type:** User Story
**Depends on:** —
[pbi file](./userstory-01-playable-christmas-game.md)

## holidays-and-sound — Three holidays and sound

**Type:** User Story
**Depends on:** playable-christmas-game
[pbi file](./userstory-02-holidays-and-sound.md)

## power-ups-and-bonus-targets — Power-ups and Bonus Targets

**Type:** User Story
**Depends on:** playable-christmas-game
[pbi file](./userstory-03-power-ups-and-bonus-targets.md)

## new-enemies-bosses-and-bonus-levels — New Enemies, Bosses and bonus Levels

**Type:** User Story
**Depends on:** power-ups-and-bonus-targets
[pbi file](./userstory-04-new-enemies-bosses-and-bonus-levels.md)

## pause-quit-and-end-screens — Pause, Quit and end screens

**Type:** User Story
**Depends on:** new-enemies-bosses-and-bonus-levels
[pbi file](./userstory-05-pause-quit-and-end-screens.md)

## Open risks

- The FF-4 ticket, parent PRD, design, initiative architecture and FF-5 Epic PRD still carry the old requirements; see [ff-4-drift-resolutions.md](../ff-4-drift-resolutions.md). The FF-4 ticket was not re-read and YouTrack was not written.
- Until the last story, the game has only a simple pause and Game Over.

## Coverage

| Parent requirement | Covered by |
|---|---|
| FR8 | playable-christmas-game, holidays-and-sound |
| FR9 | playable-christmas-game, new-enemies-bosses-and-bonus-levels |
| FR10 | playable-christmas-game, new-enemies-bosses-and-bonus-levels |
| FR11 | power-ups-and-bonus-targets |
| FR12 | pause-quit-and-end-screens |
| FR17 | playable-christmas-game, power-ups-and-bonus-targets, new-enemies-bosses-and-bonus-levels, pause-quit-and-end-screens |
| FR18 | playable-christmas-game, power-ups-and-bonus-targets, pause-quit-and-end-screens |
| FR19 | power-ups-and-bonus-targets |
| NFR-PERF-1 | playable-christmas-game, new-enemies-bosses-and-bonus-levels |
| NFR-PERF-2 | playable-christmas-game |
| NFR-REL-1 | pause-quit-and-end-screens |
| NFR-PRIV-3 | playable-christmas-game |
| NFR-COMP-1 | playable-christmas-game |
| NFR-COMP-2 | playable-christmas-game |
| NFR-A11Y-1 | holidays-and-sound, pause-quit-and-end-screens |
| NFR-A11Y-2 | power-ups-and-bonus-targets |
| NFR-EVO-3 | playable-christmas-game, holidays-and-sound, power-ups-and-bonus-targets, pause-quit-and-end-screens |

## Validation

- Parent-requirement coverage: 100% covered
- Ordering: passed
- Full details: [validation-report.md](validation-report.md)

## Next Steps

The children are ready for review; after review, run `vention-decomposition-sync` to publish them to the issue tracker.
