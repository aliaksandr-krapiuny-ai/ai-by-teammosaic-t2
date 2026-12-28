---
name: FF-18 Fixed-shooter gameplay - Playable Christmas game
description: Visual delta for the public /play page, the Christmas canvas art and the plain screens around it.
status: final
updated: 2026-12-28
completeness_pass: '2026-12-28T09:47:59Z'
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
colors:
  game-sky: '#0b1026'
  game-snow: '#e8eeff'
  game-shield: '#80b918'
  game-coal: '#ff5400'
  game-coal-core: '#2b2b2b'
  game-popper: '#ffd166'
  game-imp-front: '#2a9d8f'
  game-imp-middle: '#ff7b00'
  game-imp-back: '#e5383b'
  game-armour: '#dbe5ee'
  game-santa-red: '#e63946'
  game-sleigh-red: '#c1121f'
  game-scrim: 'rgba(15,21,48,0.9)'
spacing:
  playfield-width: 800px
  playfield-height: 600px
  game-panel-width: 440px
---

## Components

### Entry — nickname

- `K1.1` **Panel** — plain panel on a full screen, heading in `--font-title`, fill `--color-surface-raised` — (new)
- `K1.2` **Nickname field** — labelled text input, body text `--font-body`, `--color-text-primary` on `--color-surface-base`, border `--color-border-control` — (new)
- `K1.3` **Continue button** — primary button, `--color-accent` fill, `--color-on-accent` text, disabled while the name is empty — (new)

### Entry — temporary menu

- `K2.1` **Panel** — the same panel as `K1.1` with the Player's nickname and a secondary "Change" button — (new)
- `K2.2` **Start Level field** — labelled number input 1–30, with quick picks 1, 10, 20, 30 as secondary buttons; the chosen one has `--color-accent` border and text — (new)
- `K2.3` **Start button** — primary button, "Start Christmas run", initial focus — (new)
- `K2.4` **Key hint** — body text in `--color-text-muted` — (new)

### Game — playing

- `K3.1` **Playfield** — 2D canvas, logical 800×600, aspect kept, as large as the window allows, corners `--rounded-md`; night sky `colors.game-sky` with falling snow and a snow floor `colors.game-snow` — (new)
- `K3.2` **HUD** — HTML row directly above the playfield, never over it: Mode left, Level and Score centre, Lives right; body text, Lives value takes `--color-accent` — (new)
- `K3.3` **Hero** — Santa in a sleigh drawn in code (`colors.game-santa-red`, `colors.game-sleigh-red`, gold runner); blinks while invulnerable — (new)
- `K3.4` **Enemies** — horned imps, one colour per row (`colors.game-imp-back`, `colors.game-imp-middle`, `colors.game-imp-front`); a tough one wears a frame `colors.game-armour` until its first hit — (new)
- `K3.5` **Cover Shields** — blocks of `colors.game-shield` that lose cells as they erode — (new)
- `K3.6` **Projectiles** — Hero: party popper `colors.game-popper`; Enemy: lump of coal `colors.game-coal` with `colors.game-coal-core` — (new)
- `K3.7` **Key bar** — one muted line of key hints under the playfield — (new)

### Game — level interstitial

- `K4.1` **Banner** — band `colors.game-scrim` across the middle of the playfield with "Level N" in title size, Score and Lives under it; HTML over the canvas, not interactive — (new)

### Game — paused

- `K5.1` **Panel** — centred over the playfield, fill `colors.game-scrim`, border `--color-border-control`, width `spacing.game-panel-width`; title "Paused" and the resume hint — (new)
- `K5.2` **Resume button** — primary button, initial focus — (new)

### Game — game over

- `K6.1` **Panel** — the same panel as `K5.1`; title "Game Over", cause line, Run Score in title size — (new)
- `K6.2` **Retry button** — primary button, initial focus — (new)
- `K6.3` **Menu button** — secondary button — (new)

## Brand & Style

Cosy arcade Christmas: a deep night sky, falling snow, warm gold accents and round, friendly shapes drawn in code. The devils are cartoonish, never frightening. Screens around the game stay quiet and reuse the app's dark theme, so the colour belongs to the playfield. No full-screen flashes; a hit shows on the Hero and the Lives counter.

## Colors

The `game-*` colours belong to the Christmas skin and its overlays; another Holiday Mode brings its own set. Screen chrome uses the existing theme variables of `apps/game/src/theme.css` unchanged. Gold (`colors.game-popper`, the same value as `--color-accent`) marks what is the Player's: shots, primary actions, the chosen option.

## Layout & Spacing

The playfield is 4:3 (`spacing.playfield-width` × `spacing.playfield-height`) and scales inside a column of HUD, playfield and key bar that fits 1280×720 without scrolling; leftover space stays empty.
