---
name: FF-20 Fixed-shooter gameplay - Power-ups and Bonus Targets
description: Visual delta on the game screen - Bonus Target, falling Power-ups, strong weapon, Power-up countdowns, floating labels, shouts, bursts and screen shake.
status: final
updated: 2026-12-28
completeness_pass: '2026-12-28T11:05:58Z'
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
colors:
  pickup-rapid: '#ff9f1c'
  pickup-spread: '#4cc9f0'
  pickup-shield: '#80ed99'
  pickup-life: '#ff6b9a'
  pickup-strong: '#ffffff'
  floating-text: '#fff3b0'
  christmas-spark: '#ffd166'
  valentine-spark: '#ff8fab'
  defender-spark: '#e9ff70'
---

## Components

### Game — playing

- `K3.1` **Power-up chips** — one chip per active timed Power-up at the top left of the playfield, above the Formation: name and whole seconds left ("Rapid fire 8 s", "Snow Comet 7 s"), muted panel background, accent border for the strong weapon; hidden when none is active; never covers the Hero line — (new)
- `K3.2` **HUD Lives** — unchanged place and look; counts up to 5 — (new)
- `K3.3` **Bonus Target** — crosses near the top edge: Christmas a gift, Saint Valentine's Day a love letter, Defender a supply satellite — (new)
- `K3.4` **Falling Power-up** — Christmas a tree bauble, Saint Valentine's Day a candy heart, Defender a supply crate; colour `colors.pickup-*` with a mark R (rapid), S (spread), D (shield), ♥ (extra Life), ★ (strong weapon); the strong weapon's drop has a soft pulsing glow — (new)
- `K3.5` **Strong weapon shot** — wide: Snow Comet (a snow comet), Giant Heart (a beating heart), Mega Beam (a blue-white beam) — (new)
- `K3.6` **Spread shot** — three shots fanned: fireworks, heart volley, laser beams — (new)
- `K3.7` **Shield bubble** — a translucent round bubble over the Hero while the temporary shield is active — (new)
- `K3.8` **Floating label** — bold 14 px in `colors.floating-text` with a dark outline at the event, rises for about 1 s: "+30", "+300", "Rapid fire", "+1 Life", "Lives full" — (new)
- `K3.9` **Burst** — small square particles in the holiday's `colors.*-spark`; few for a hit, many for a lost Life or the strong weapon — (new)
- `K3.10` **Holiday shout** — large accent text with a dark outline in the gap above the Cover Shields, about 2 s: "Ho-ho-ho!", "Be mine!", "Hoorah!"; with the strong weapon a second line "Snow Comet! Hold Space" — (new)
- `K3.11` **Screen shake** — the playfield only, a few pixels for under half a second on a lost Life and on the strong weapon; with reduced motion a quarter of the movement and of the particles; no full-screen flash — (new)

## Brand & Style

Same three holidays as before, now livelier. Effects are short and local to the playfield; the HUD and panels stay still.

## Colors

The `pickup-*` colours are shared by the holidays; the spark colours belong to their skin.
