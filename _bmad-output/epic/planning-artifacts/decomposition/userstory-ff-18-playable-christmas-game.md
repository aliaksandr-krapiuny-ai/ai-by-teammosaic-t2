---
id: "ff-18-playable-christmas-game"
title: "Playable Christmas game"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: "FF-4"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-4"
tracker_id: "FF-18"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-18"
created_at: "2026-12-28T00:00:00Z"
last_updated: "2026-12-28"
last_synced: "2026-12-28T09:18:51Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
    kind: "epic-prd"
---

# PBI ff-18-playable-christmas-game: Playable Christmas game

## Parent

[FF-4 Fixed-shooter gameplay](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## Deliverables

- A public game page at `/play`, open without login: the Player enters a nickname (up to 16 characters, surrounding spaces ignored) kept for the open browser tab, then picks a start Level (1–30) in a temporary menu and starts a Christmas / New Year Run. The Login page links to it with "Play now".
- Keyboard control: Left/A and Right/D move the Hero inside the playfield; Space fires, holding it auto-fires at a capped rate with at most 2 Hero Projectiles in flight; P or Esc pauses and resumes; the Run also pauses when the tab loses the focus or is hidden. A key press is applied on the next rendered frame. No mouse, gamepad or rebinding.
- Game rules kept apart from drawing and screens: they advance in fixed steps of 1/60 s, use a replaceable random source and report what happened, so they are testable without a browser. The playfield is drawn on a plain 2D canvas with code-drawn Christmas art, supplied through a replaceable per-holiday skin, and scales to fit with its aspect ratio kept.
- A Formation of normal and tough Enemies (tough ones take two hits and are worth more) that moves as a unit, steps down at each edge and fires downward; fresh Cover Shields every Level (3 to 5, layouts vary) eroded by shots from either side and by Enemies; a Level is cleared when the Formation is destroyed, with a short "Level N" interstitial. Levels 1–30 and the point table are data checked by a schema, the same for every Holiday Mode. Clearing Level 30 ends the Run.
- A HUD with Mode, Level, Score and Lives; 3 Lives, about 2 s of blinking invulnerability after a hit and no screen flash; Level-clear bonus; a simple Game Over screen with the cause ("Out of Lives" or "The invaders landed"), the Run Score, Retry and Menu.
- Below 1280×720 during a Run the game pauses under the "Desktop browser required (min 1280×720)" notice; all on-screen text is English and kept apart for later translation; no third-party analytics or trackers on the game page.
- Automated rule tests with a seeded random source, one end-to-end start-to-Game-Over test through a hook present only in test and development builds, and a switchable frame and input timing log.

## Acceptance criteria

1. **Given** a visitor without a session on a desktop browser (latest two versions of Chrome, Edge, Firefox or Safari), **When** they open `/play`, enter a nickname and start, **Then** a Christmas Run begins at the chosen Level with 3 Lives and Score 0.
2. **Given** a Run in progress, **When** the Player holds an arrow key and Space, **Then** the Hero moves without leaving the playfield and fires at the capped rate.
3. **Given** a Run in progress, **When** all Enemies are destroyed, **Then** the Level-clear bonus is added and the next Level starts with fresh Cover Shields and the same Lives and Score.
4. **Given** a Run in progress, **When** the last Life is lost or an Enemy reaches the Hero's line, **Then** Game Over shows the matching cause and the Run Score.
5. **Given** the reference mid-range laptop, **When** a standard Level is played with the timing log on, **Then** gameplay holds 60 FPS and each movement or shot key press is applied on the next frame.
6. **Given** a Run in progress, **When** the window shrinks below 1280×720, **Then** the notice appears and the game is paused; enlarging the window restores it without a reload.

## Depends on

- None.

## References

- epic-prd: [epic-ff-4-core-gameplay.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)
- epic-architecture: [fixed-shooter-gameplay-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
