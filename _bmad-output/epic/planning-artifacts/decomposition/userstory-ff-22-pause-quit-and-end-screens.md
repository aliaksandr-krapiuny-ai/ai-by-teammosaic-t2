---
id: "ff-22-pause-quit-and-end-screens"
title: "Pause, Quit and end screens"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: "FF-4"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-4"
tracker_id: "FF-22"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-22"
created_at: "2026-12-28T00:00:00Z"
last_updated: "2026-12-28"
last_synced: "2026-12-28T09:20:32Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md"
    kind: "epic-prd"
---

# PBI ff-22-pause-quit-and-end-screens: Pause, Quit and end screens

## Parent

[FF-4 Fixed-shooter gameplay](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)

## Deliverables

- A keyboard-operable Pause overlay that freezes everything, with Resume (initial focus), Quit, mute, separate music and sound-effect volume sliders (0–100%, kept for the browser session) and the controls legend.
- Auto-pause when the tab loses focus or the window drops below 1280×720, with "Paused while you were away — press P or Esc to resume."; only P, Esc or Enter/Space on Resume resume, always with a 3-2-1 countdown.
- Quit asks "Quit and submit your Run Score?" (Cancel focused) and ends the Run as "Game Over", cause "You quit".
- A "How to play" overlay (controls, Power-ups) before the first Run of each holiday per browser session, dismissed with Enter, Space or Esc; the canvas is labelled "game area", and Level start, Game Over and end results are announced to screen readers.
- A single Run-saving interface with a browser-tab stand-in keyed by the nickname: submits the Run Score, keeps the Best Score, shows saving, saved, retrying, rejected or lost states, retries a failed submission, warns before leaving with a save pending and drops a Run left mid-play without counting it.
- End screens with title, cause, Run Score, Best Score ("New Best!"), Level reached, Retry (initial focus) and Menu (button or Esc); no rank, Leaderboard or Log out yet. The HUD shows "Offline" while offline, and losing a Life emphasizes the Lives counter.

## Acceptance criteria

1. **Given** a Run in progress, **When** the Player presses P, **Then** gameplay, Power-up countdowns and invulnerability freeze until resume and the 3-2-1 countdown.
2. **Given** the Pause overlay, **When** the Player moves a volume slider with the keyboard, **Then** that channel's loudness changes and is kept for the browser session.
3. **Given** the Pause overlay, **When** the Player confirms Quit, **Then** the end screen shows "Game Over", "You quit" and the Run Score.
4. **Given** a Run Score above the nickname's Best Score in that holiday, **When** the Run ends and is saved, **Then** "New Best!" is shown.
5. **Given** a submission that fails, **When** the end screen is shown, **Then** it reads "Couldn't save yet — keep this tab open, retrying.", the actions stay usable and leaving the page warns first.

## Depends on

- [FF-21](https://forge-first-project.youtrack.cloud/issue/FF-21)

## References

- epic-prd: [epic-ff-4-core-gameplay.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md)
- epic-architecture: [fixed-shooter-gameplay-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
