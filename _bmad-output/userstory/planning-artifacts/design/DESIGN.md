---
name: FF-21 Fixed-shooter gameplay - New Enemies, Bosses and bonus Levels
description: Visual delta on the game screen - zig-zag and diving enemies, bonus Level timer, Boss with health bar, Level banner lines and skies per band of Levels.
colors:
  diver-halo: 'rgba(255,60,60,0.25)'
  diver-halo-diving: 'rgba(255,60,60,0.55)'
  zigzag-mark: '#80ffdb'
  boss-health-track: '#333c66'
  christmas-boss-health: '#ff6b6b'
  valentine-boss-health: '#ffaa00'
  defender-boss-health: '#c9d65b'
  christmas-band-2: 'rgba(20,110,90,0.28)'
  christmas-band-3: 'rgba(130,40,110,0.3)'
  valentine-band-2: 'rgba(255,120,60,0.2)'
  valentine-band-3: 'rgba(40,20,120,0.35)'
  defender-band-2: 'rgba(60,60,160,0.25)'
  defender-band-3: 'rgba(150,50,20,0.25)'
status: final
updated: 2026-12-28
completeness_pass: '2026-12-28T11:40:43Z'
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
  - path: _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md
    hash: 846c103c3f8d659fa0e43dd446a1d4cdbecf4fb8
components:
  boss-health-bar:
    backgroundColor: '{colors.boss-health-track}'
    width: 37.5%
    height: 10px
---

## Components

### Game — playing

- `K1.1` **Diving enemy** — the enemy of the holiday with a round halo `colors.diver-halo` behind it, `colors.diver-halo-diving` while it swoops — (new)
- `K1.2` **Zig-zag enemy** — the enemy of the holiday between two small zig-zag strokes `colors.zigzag-mark`, swaying sideways in its place — (new)
- `K1.3` **Level sky** — Levels 1–10 the holiday sky as before; Levels 11–20 a wash `colors.*-band-2` with far hills; Levels 21–30 a wash `colors.*-band-3` with a pale moon — (new)

### Game — bonus Level

- `K2.1` **Bonus time chip** — "Bonus time 12 s" at the top left of the playfield, first in the chip row, same look as the Power-up chips; gone when the Level ends — (new)
- `K2.2` **Bonus field** — no Cover Shields and no enemy shots; the Formation moves side to side and never steps down — (new)

### Game — Boss Level

- `K3.1` **Boss** — one large figure near the top moving side to side: Christmas a big devil (trident from the second, crown on the third), Saint Valentine's Day a great bonfire (torches beside the second, blue pyre for the third), Defender of the Fatherland Day a dreadnought, a ring station, a twin-hulled flagship — (new)
- `K3.2` **Boss health bar** — `components.boss-health-bar` at the top centre of the playfield, under the chip row, filled in the holiday's `colors.*-boss-health` with the share of health left; labelled "Boss health" for screen readers — (new)
- `K3.3` **Boss shots** — the holiday's enemy shot, as an aimed fan and as a rain, both eroding the Cover Shields — (new)
- `K3.4` **Boss hit and defeat** — a small burst and a short light shake per hit; on defeat a large burst, the longer shake, the holiday shout and a floating label at the Boss with the bonus of that Boss ("Boss bonus +2,000", "+4,000", "+6,000"); calmer with reduced motion, no full-screen flash — (new)

### Game — level interstitial

- `K4.1` **Banner hint** — one line under Score and Lives: "Boss incoming" before a Boss Level, "Bonus level — nobody shoots back" before a bonus Level — (new)
- `K4.2` **Banner result** — one line under the hint after a bonus or Boss Level: "Bonus level cleared +1,000", "Time's up — no bonus", "Boss bonus +2,000" — (new)

### Game — Run completed

- `K5.1` **End panel** — after the Level 30 Boss, the panel as before: "More levels coming soon", Run Score in title size, Retry and Menu — (new)

## Brand & Style

The same three arcade holidays. The new enemies are marked by shape as well as colour, so they read on every sky, and the Boss is the one big thing on the field.
