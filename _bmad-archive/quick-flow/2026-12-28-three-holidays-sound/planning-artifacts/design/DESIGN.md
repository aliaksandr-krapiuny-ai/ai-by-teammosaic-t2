---
name: FF-19 Fixed-shooter gameplay - Three holidays and sound
status: final
updated: 2026-12-28
completeness_pass: '2026-12-28T10:34:04Z'
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
description: Visual delta on /play - holiday choice in the temporary menu, Saint Valentine's Day and Defender of the Fatherland Day canvas art, and the audio switches and mute state.
colors:
  valentine-sky-top: '#2b0a3d'
  valentine-sky-bottom: '#8a1c4a'
  valentine-floor: '#e85d8a'
  valentine-shield: '#ff8fab'
  valentine-armour: '#ffd166'
  valentine-shot: '#ff2e55'
  valentine-robe: '#fff5f7'
  valentine-sash: '#e5254b'
  valentine-cloud: '#ffc2d1'
  valentine-flame-back: '#c77dff'
  valentine-flame-middle: '#ff5400'
  valentine-flame-front: '#ffaa00'
  defender-sky-top: '#010404'
  defender-sky-bottom: '#0e2620'
  defender-floor: '#3b4a3f'
  defender-shield: '#7d8f9f'
  defender-armour: '#ffffff'
  defender-hull: '#dbe5ee'
  defender-wing: '#7f98ac'
  defender-red-star: '#e5252a'
  defender-raider-back: '#c9d65b'
  defender-raider-middle: '#8fbf7f'
  defender-raider-front: '#8ea3b8'
  defender-plasma: '#b9ff66'
---

## Components

### Entry — nickname

- `K1.1` **Panel** — plain panel on a full screen with the nickname field and Continue button, as FF-18 built it — (new)
- `K1.2` **Audio switches** — `K2.5`, under the Continue button — (new)

### Entry — temporary menu

- `K2.1` **Panel** — the FF-18 panel with the nickname and "Change" — (new)
- `K2.2` **Holiday choice** — radio group "Holiday", three rows: "Christmas / New Year", "Saint Valentine's Day", "Defender of the Fatherland Day"; native radios with `--color-accent`, the chosen row has `--color-accent` border and text, others `--color-border-control` — (new)
- `K2.3` **Start Level field and quick picks** — as FF-18 — (new)
- `K2.4` **Start button** — primary button, initial focus, text of the chosen holiday: "Start Christmas run", "Start Valentine's run", "Start Defender run" — (new)
- `K2.5` **Audio switches** — one row of three secondary buttons with equal width, muted text size: "Sound on (M)" / "Muted (M)", "Effects on (S)" / "Effects off (S)", "Music on (N)" / "Music off (N)"; an off or muted switch has `--color-accent` border and text — (new)
- `K2.6` **Key hint** — body text in `--color-text-muted`, game keys only — (new)

### Game — playing

- `K3.1` **HUD** — the FF-18 row above the playfield; the left cell names the chosen holiday — (new)
- `K3.2` **HUD audio state** — right cell, before Lives: a small secondary button "Sound on", "Muted", "Effects off", "Music off" or "Sound off" (effects and music both off); any state but "Sound on" has `--color-accent` border and text — (new)
- `K3.3` **Playfield, Christmas** — unchanged from FF-18 — (new)
- `K3.4` **Playfield, Saint Valentine's Day** — sky gradient `colors.valentine-sky-top` to `colors.valentine-sky-bottom` with hearts drifting up and a scalloped floor `colors.valentine-floor`; Hero is Saint Valentine with halo, robe `colors.valentine-robe`, sash `colors.valentine-sash` and bow on a cloud `colors.valentine-cloud`; Enemies are bonfires with angry eyes, outer flame `colors.valentine-flame-back` (back row), `colors.valentine-flame-middle` (rows 2-3), `colors.valentine-flame-front` (front rows); Hero shot a heart `colors.valentine-shot`; Enemy shot a falling spark; Cover Shields `colors.valentine-shield`; armour a frame `colors.valentine-armour` — (new)
- `K3.5` **Playfield, Defender of the Fatherland Day** — sky gradient `colors.defender-sky-top` to `colors.defender-sky-bottom` with a ringed planet, streaking stars and a striped deck `colors.defender-floor`; Hero is a starship `colors.defender-hull` and `colors.defender-wing` with a red star `colors.defender-red-star`; Enemies are raiders, hull `colors.defender-raider-back` (back row), `colors.defender-raider-middle` (rows 2-3), `colors.defender-raider-front` saucers (front rows); Hero shot a missile; Enemy shot a plasma bolt `colors.defender-plasma`; Cover Shields `colors.defender-shield`; armour a frame `colors.defender-armour` — (new)
- `K3.7` **Cue counterparts** — each sound cue is seen as well: a shot appears (fire), armour disappears (hit), the Enemy disappears (destroyed), the Hero blinks and Lives drops (Life lost), the "Level N" banner (Level cleared or started), the end panel (Run ended) — (new)
- `K3.6` **Key bar** — the muted line under the playfield, now "← → or A D: move · Space: fire · P or Esc: pause · M: mute · S: effects · N: music" — (new)

### Game — paused

- `K4.1` **Panel** — as FF-18, same texts for every holiday; the HUD with `K3.2` stays visible and usable above it; music is silent while it shows — (new)

### Game — game over

- `K5.1` **Panel** — as FF-18; the game-over jingle plays once, the panel is its visual counterpart; same texts for every holiday; the HUD with `K3.2` stays visible above it — (new)

Each holiday supplies only two texts of its own: its name and its Start button label.

## Brand & Style

Three holidays, one game: Christmas stays a cosy snow night, Saint Valentine's Day is a warm plum-and-pink evening, Defender of the Fatherland Day is a dark green-black space patrol. All art is drawn in code and friendly. Screens around the playfield keep the app's dark theme whatever the holiday, so only the canvas changes colour. No full-screen flashes.

## Colors

The `valentine-*` and `defender-*` colours belong to their skin only; Christmas keeps the FF-18 `game-*` colours. Screen chrome uses the theme variables of `apps/game/src/theme.css`.
