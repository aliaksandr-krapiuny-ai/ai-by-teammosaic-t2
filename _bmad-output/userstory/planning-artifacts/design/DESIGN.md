---
name: FF-22 Fixed-shooter gameplay - Pause, Quit and end screens
description: Visual delta on the game screen and menu - "How to play", Pause overlay, Quit confirmation, 3-2-1 countdown, end screen with save state, results table, Offline and Lives emphasis.
status: final
updated: 2026-12-28
completeness_pass: '2026-12-28T13:00:00Z'
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
  - path: _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md
    hash: 846c103c3f8d659fa0e43dd446a1d4cdbecf4fb8
spacing:
  game-panel-tight: 4px
typography:
  countdown:
    fontFamily: system-ui, sans-serif
    fontSize: 96px
    fontWeight: 700
  table:
    fontFamily: system-ui, sans-serif
    fontSize: 14px
    lineHeight: 20px
components:
  volume-slider:
    accentColor: '{colors.accent}'
  results-panel:
    width: 280px
    typography: '{typography.table}'
---

## Components

Colours, fonts, spacing and buttons are those the game already uses. Panels are the existing centred game panel over the dimmed playfield. All text stays inside the playfield at 1280×720.

### Game — How to play

- `K1.1` **How to play panel** — title "How to play", the control legend as a list, then the Power-ups with one line each, then a primary "Start" button that has the focus — (new)

### Game — Pause overlay

- `K2.1` **Pause panel** — title "Paused", the hint line ("Press P or Esc to resume.", or after an auto-pause "Paused while you were away — press P or Esc to resume."), primary "Resume" (initial focus), secondary "Quit" — (new)
- `K2.2` **Audio controls** — the three existing switches in one row, then two labelled sliders, "Music" and "Sound effects", each with its value in percent at the right, `components.volume-slider` — (new)
- `K2.3` **Controls legend** — the existing key line, muted text, at the bottom of the panel — (new)

### Game — Quit confirmation

- `K3.1` **Confirm panel** — replaces the Pause panel: the title is the question "Quit and submit your Run Score?", secondary "Cancel" (initial focus) and secondary "Quit" side by side — (new)

### Game — countdown

- `K4.1` **Countdown** — one large `typography.countdown` digit, 3 then 2 then 1, in the accent colour with a dark outline, centred on the playfield; no panel, no dimming — (new)

### Game — end screen

- `K5.1` **End panel** — title, and the cause after Game Over and Quit only; Run Score, Best Score and Level reached in three columns, the figures large; "New Best!" in the accent colour under Best Score, only once the save is confirmed; "Saving score…" stands for Best Score until then, and a rejected Run keeps the previous Best with no flag — (new)
- `K5.2` **Save state line** — one line under the figures: muted for "Saving score…" and "Saved"; error colour for retrying, rejected and lost — (new)
- `K5.3` **Actions** — "Retry" (primary, initial focus) and "Menu" side by side — (new)
- `K5.4` **Your results** — a compact table Holiday, Level, Score of this nickname's best five, `typography.table`; absent until there is a result — (new)

### Game — HUD

- `K6.1` **Offline** — the word "Offline" with a dot, in the error colour, beside the Lives counter; hidden while online — (new)
- `K6.2` **Lives lost** — the Lives figure turns the error colour and swells once for about 1 s; with reduced motion the colour only; no screen flash — (new)

### Menu

- `K7.1` **Results panel** — "Your results" table in its own panel, `components.results-panel`, to the right of the menu panel; absent until there is a result — (new)
