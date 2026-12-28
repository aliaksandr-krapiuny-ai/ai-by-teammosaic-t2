---
id: "ff-20-power-ups-and-bonus-targets"
title: "Power-ups and Bonus Targets"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: "FF-4"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-4"
tracker_id: "FF-20"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-20"
created_at: "2026-12-28T00:00:00Z"
last_updated: "2026-12-28"
last_synced: "2026-12-28T09:19:39Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
    kind: "epic-prd"
---

# PBI ff-20-power-ups-and-bonus-targets: Power-ups and Bonus Targets

## Parent

[FF-4 Fixed-shooter gameplay](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## Deliverables

- A Bonus Target crosses the top of the screen once at random intervals; shooting it awards 300 points shown where it was hit.
- Destroyed Enemies occasionally drop (about 5%, set in data) rapid fire, spread shot, temporary shield or extra Life; they fall, are collected by touching them and are lost off-screen. Space also fires the spread shot.
- A strong weapon with its own name per holiday drops from the top from time to time; for 7 s its wide shots pass through Enemies and clear enemy fire.
- An extra Life every 10,000 points, up to 5 Lives, labelled "+1 Life" or "Lives full"; the HUD shows each active timed Power-up with its remaining seconds, and a floating label names each pickup.
- Holiday shouts (for Christmas "Ho-ho-ho!"), bursts and screen shake on big moments; shake and bursts are toned down when the system asks for reduced motion, and nothing flashes full-screen more than 3 times per second.

## Acceptance criteria

1. **Given** a Run in progress, **When** the Player shoots the Bonus Target, **Then** 300 points are added and shown at its position.
2. **Given** a falling Power-up, **When** the Hero touches it, **Then** its effect starts and, if timed, the HUD counts down its seconds.
3. **Given** 5 Lives, **When** an extra Life is earned or collected, **Then** Lives stay at 5 and "Lives full" appears.
4. **Given** the strong weapon is active, **When** the Player fires into a column of Enemies, **Then** every Enemy in the shot's path is destroyed.
5. **Given** reduced motion is requested by the system, **When** a Life is lost, **Then** screen shake is toned down.

## Depends on

- [FF-18](https://forge-first-project.youtrack.cloud/issue/FF-18)

## References

- epic-prd: [epic-ff-4-core-gameplay.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)
- epic-architecture: [fixed-shooter-gameplay-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
