---
id: "holidays-and-sound"
title: "Three holidays and sound"
kind: pbi
type: "User Story"
status: "approved"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: ""
tracker_url: ""
created_at: "2026-12-28T00:00:00Z"
last_updated: "2026-12-28"
last_synced: ""
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
    kind: "epic-prd"
---

# PBI holidays-and-sound: Three holidays and sound

## Parent

[FF-4 Fixed-shooter gameplay](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## Deliverables

- The temporary menu offers Christmas / New Year, Saint Valentine's Day and Defender of the Fatherland Day, and the chosen holiday is named in the HUD.
- Code-drawn art, names and texts for Saint Valentine's Day and Defender of the Fatherland Day, supplied through the same replaceable per-holiday skin as Christmas, with no change to the game rules.
- Synthesized sound effects and per-holiday music on separate effects and music channels; audio starts on the first user interaction and is on by default at a moderate volume.
- Keys M (mute all), S (effects) and N (music) work in the game and menus, not while a text field has the focus; the choice lasts for the browser session and the HUD shows the mute state. Every sound cue has a visual counterpart.

## Acceptance criteria

1. **Given** the temporary menu, **When** the Player picks a holiday and starts, **Then** the Run shows that holiday's art and music, with the same rules and points.
2. **Given** a new browser session, **When** the Player first presses a key or clicks, **Then** sound effects and music are audible.
3. **Given** sound is on, **When** the Player presses M, **Then** all audio stops and the HUD shows it muted; pressing M again restores it.
4. **Given** the nickname field has the focus, **When** the Player types m, s or n, **Then** the letter is entered and no audio setting changes.

## Depends on

- playable-christmas-game

## References

- epic-prd: [epic-ff-4-core-gameplay.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)
- epic-architecture: [fixed-shooter-gameplay-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
