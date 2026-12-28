---
title: 'FF-20 Power-ups and Bonus Targets'
type: 'feature'
created: '2026-12-28'
status: 'done'
baseline_revision: '5efc03720f7131f7c5e6e52884c3c22b49cbd36d'
review_loop_iteration: 0
followup_review_recommended: true
context:
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-20-power-ups-and-bonus-targets.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
warnings: ['oversized']
deferred:
  - summary: >-
      Design stage update needed: DESIGN.md has no heading for the Level interstitial, where the Level-clear shout shows.
    evidence: |-
      bmad-ux update of FF-20 design/DESIGN.md: add "Game - Level interstitial" saying which parts show there.
  - summary: >-
      Design stage update needed: how a change of Lives is emphasised in the HUD is not designed or built.
    evidence: |-
      EXPERIENCE.md asks for emphasis on change; DESIGN.md K3.2 says unchanged look (bmad-ux update of FF-20 design/DESIGN.md). Predates this story in code.
  - summary: >-
      Design stage update needed: DESIGN.md K3.1 text chips differ from EXPERIENCE.md "icon per Power-up" and the "7s" format.
    evidence: |-
      bmad-ux update of FF-20 design/DESIGN.md or the FF-1 design/EXPERIENCE.md.
  - summary: >-
      Design stage update needed: EXPERIENCE.md does not describe the strong weapon, the holiday shout or the points label of a destroyed enemy.
    evidence: |-
      bmad-ux update of the FF-1 design/EXPERIENCE.md, Component Patterns and Microcopy.
---

<intent-contract>

## Intent

**Problem:** The playable game (FF-18, FF-19) has no Bonus Target, Power-ups, strong weapon, extra Lives or show on big moments.

**Approach:** Port these from the prototype into the rules core, data catalogs, skins and Run screen on `main`'s structure, with tests.

## Boundaries & Constraints

**Always:** Epic ADR2-4, ADR6, ADR7: pure rules in fixed steps with a passed random source; numbers in `packages/game-data` checked by schema; holiday names, shouts and art in the Skin; renderer only reads state; text in `strings.ts`. Bonus Target 300 points; drop chance 0.05; rapid fire, spread shot, shield (8 s each, a repeat pickup restarts the time) and extra Life; strong weapon 7 s; extra Life every 10,000 points; max 5 Lives. Timers freeze while paused and during the Level interstitial. Reduced motion tones down shake and bursts. No full-screen flash.

**Never:** New Enemy types, Bosses, bonus Levels (FF-21); Pause sliders, Quit, "How to play", end-screen changes (FF-22); merging the prototype branch; new dependencies.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Bonus hit | Hero shot meets Bonus Target | +300, label at its position, target gone | — |
| Bonus missed | target leaves the side | removed, next one after 15-25 s | — |
| Drop collected / lost | drop meets Hero / leaves the bottom | effect starts / nothing | — |
| 5 Lives | milestone or extra Life pickup | Lives 5, "Lives full" | — |
| Two milestones at once | score jumps past 20,000 | two Life awards | — |
| Strong weapon | shot into a column, armoured included | all destroyed, enemy shots in path cleared, shields untouched | — |
| Shield | enemy shot on Hero | swallowed, no Life lost | — |
| Reduced motion | Life lost | a quarter of shake and particles | — |

</intent-contract>

## Code Map

Paths under `sources/forge-first-project/`; prototype (read only) under `sources/forge-first-project-prototype/apps/game/src/play/`.

- `packages/game-data/src/{schema.ts,index.ts,data/scoring.json}` -- strict zod catalogs
- `apps/game/src/play/rules.ts` -- `step`, `GameEvent`, `loadLevel`, `moveHeroShots`, `moveEnemyShots`
- `apps/game/src/play/render.ts`, `skins/*`, `audio/sounds.ts` (`cueOf`, cues), `audio/engine.ts`, `useGameAudio.ts`
- `apps/game/src/play/RunScreen.tsx` -- frame loop, `viewOf` snapshot, HUD; `play.css`; `testHook.ts`; `e2e/play.spec.ts`
- prototype `game.ts` (maybeDrop, fire, moveMega, takeBonus, timers), `fx.ts`, `skins/*.ts` (bonus, drop, mega, spread shot), `draw.ts`, `audio.ts` (say)

## Tasks & Acceptance

**Execution:**
- `packages/game-data` -- add `data/powerups.json` (drop chance, fall speed, kinds and seconds, rapid/spread fire, strong weapon seconds/spawn/width, Bonus Target timing) and Bonus points, Life milestone and cap in `scoring.json`; schema and tests (data for `K3.2` cap of 5) -- ADR4
- `apps/game/src/play/rules.ts` -- Bonus Target, drops and collection, timers, rapid/spread/shield, strong weapon drop and pass-through, `addScore` with milestones, Lives up to 5 (`K3.2`), shout timer, positioned events; unit tests for every matrix row -- ADR3
- `apps/game/src/play/fx.ts` -- particles (`K3.9`), floating labels (`K3.8`), shake toned down for reduced motion (`K3.11`); tests -- AC5
- `apps/game/src/play/{render.ts,skins/}` -- draw Bonus Target (`K3.3`), drops with glow (`K3.4`), strong shot (`K3.5`), spread shot (`K3.6`), shield bubble (`K3.7`), shake offset; names and shouts per Skin; tests -- ADR6
- `apps/game/src/play/{RunScreen.tsx,play.css}`, `strings.ts` -- Power-up chips with whole seconds (`K3.1`), Holiday shout overlay (`K3.10`), feed fx from events, read `prefers-reduced-motion` -- FR-19
- `apps/game/src/play/{audio/,useGameAudio.ts}` -- cues for Bonus, pickup and strong weapon; spoken shout obeying mute and effects switches, hushed on pause -- ADR7
- `apps/game/src/play/testHook.ts`, `e2e/play.spec.ts` -- hook to place a drop or Bonus Target; browser test of pickup countdown and Bonus points -- ADR8

**Acceptance Criteria:**
- Given a Run in progress, when the Player shoots the Bonus Target, then the HUD Score rises by 300 and "+300" shows where it was.
- Given a falling Power-up, when the Hero touches it, then its effect starts and, if timed, a chip counts down its seconds.
- Given 5 Lives, when an extra Life is earned or collected, then Lives stay 5 and "Lives full" appears.
- Given the strong weapon, when the Player fires into a column of Enemies, then every Enemy in the path is destroyed.
- Given the system asks for reduced motion, when a Life is lost, then the shake is toned down.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K3.1` | T5 |
| `K3.2` | T2 |
| `K3.3` | T4 |
| `K3.4` | T4 |
| `K3.5` | T4 |
| `K3.6` | T4 |
| `K3.7` | T4 |
| `K3.8` | T3 |
| `K3.9` | T3 |
| `K3.10` | T5 |
| `K3.11` | T3 |

## Spec Change Log

## Review Triage Log

### 2026-12-28 — Review pass
- verdicts: 39 findings — high 0, medium 18, low 16, false 5, maybe-false 0
- findings:
  - `[medium]` `[patch]` Blind: drops thrown away at a Level clear — `loadLevel` no longer clears drops; test added.
  - `[low]` `[patch]` Blind: spread shot overshoots its cap — a whole volley must fit; test added.
  - `[medium]` `[patch]` Blind: weapon caps count the other weapon's shots — each weapon counts its own; test added.
  - `[low]` `[patch]` Blind: strong hint shows on Level-clear shouts — hidden during the interstitial; test added.
  - `[low]` `[patch]` Blind: final clear speaks a shout it never shows — not spoken when the Run ends there.
  - `[low]` `[reject]` Blind: shout trigger written in two places — removing it needs a new event, more than a direct fix.
  - `[low]` `[reject]` Blind: speech calls unguarded in the frame loop — supporting browsers that have `speechSynthesis` have the utterance type; a guard adds complexity.
  - `[false]` `[reject]` Blind: glow and weapon animation ignore reduced motion — the ticket tones down shake and bursts only.
  - `[low]` `[reject]` Blind: a rising label can leave the top edge — visible for a moment only; needs more clamping logic.
  - `[false]` `[reject]` Blind: "Lives full" only as canvas pixels — EXPERIENCE.md's live-region list does not include pickups; the design puts labels on the playfield.
  - `[medium]` `[patch]` Blind: screen wiring untested — speech, hush, labels, shake and reduced motion tests added.
  - `[medium]` `[patch]` Blind: rules combinations untested — shot limit and new-Level tests added.
  - `[low]` `[patch]` Blind: browser test timing — asserts 8 s, then any later value.
  - `[low]` `[patch]` Edge: spread fan over the cap — same entry as the cap above.
  - `[medium]` `[patch]` Edge: strong fire blocked by shots in flight — same entry as per-weapon count.
  - `[low]` `[patch]` Edge: hint repeats on Level clear — same entry.
  - `[low]` `[patch]` Edge: final clear speaks without showing — same entry.
  - `[medium]` `[patch]` Gap: speech wiring untested — PlayPage test added.
  - `[medium]` `[patch]` Gap: fx wiring, `draw` and reduced motion untested — tests added.
  - `[medium]` `[patch]` Gap: Life from shooting untested — tests added.
  - `[medium]` `[patch]` Gap: new-Level reset and first delays untested — tests added.
  - `[medium]` `[patch]` Gap: Level-clear shout untested — tests added.
  - `[medium]` `[patch]` Gap: spread and strong shot limits untested — tests added.
  - `[medium]` `[patch]` Gap: spread shot look not observed — test added.
  - `[low]` `[patch]` Gap other: hint on Level clear — same entry.
  - `[low]` `[patch]` Gap other: final shout voice without text — same entry.
  - `[medium]` `[patch]` Intent: `fx.draw` and Run wiring unasserted — same entry as the fx tests.
  - `[false]` `[reject]` Intent: reduced motion read only when the Run screen mounts — every Run mounts it; a mid-Run change is not asked for.
  - `[low]` `[patch]` Intent: final Level shout heard, not seen — same entry.
  - `[low]` `[reject]` Intent: rapid/spread chip counts while the strong weapon fires — 7 s overlap, as in the prototype; pausing timers adds state.
  - `[medium]` `[patch]` Intent: drop of the last enemy vanishes — same entry as drops.
  - `[low]` `[patch]` Intent: hint line with any shout — same entry.
  - `[false]` `[reject]` Intent: pickup names only on canvas and chips outside the HUD bar — both are what DESIGN.md says.
  - `[false]` `[reject]` Intent: some geometry and effect constants stay in code — ADR4 puts gameplay catalogs in data; look and layout constants stay in code like the existing ones.
  - `[medium]` `[defer]` Design: no Level interstitial heading — design-file.
  - `[medium]` `[patch]` Design: final clear shout not shown — same entry.
  - `[medium]` `[defer]` Design: Lives have no emphasis on change — design-file.
  - `[low]` `[defer]` Design: chips differ from the behavior layer — design-file.
  - `[medium]` `[defer]` Design: strong weapon and shout missing from EXPERIENCE.md — design-file.

## Verification

**Commands** (in `sources/forge-first-project`):
- `npm test` -- all pass
- `npm run build` -- typecheck and build pass
- `npm run test:e2e` -- all pass

## Auto Run Result

Status: done

Implemented Bonus Target, drops, rapid fire, spread shot, shield, extra Life, the strong holiday weapon, Power-up chips, floating labels, bursts, screen shake and holiday shouts (shown and spoken). Code commit `bea1d19` in `sources/forge-first-project`.

Files (code repository):
- `packages/game-data/src/{data/powerups.json,data/scoring.json,schema.ts,index.ts}` — numbers and their checks
- `apps/game/src/play/rules.ts` — rules and positioned events
- `apps/game/src/play/fx.ts` — bursts, labels, shake
- `apps/game/src/play/{render.ts,skins/*}` — drawing, names and shouts
- `apps/game/src/play/{RunScreen.tsx,play.css}`, `strings.ts` — chips and shout
- `apps/game/src/play/{audio/*,useGameAudio.ts}` — cues and speech
- `apps/game/src/play/testHook.ts`, `e2e/play.spec.ts`, unit tests

Review: patched 2 medium defect entries (drops lost at a Level clear; shots in flight holding up the strong weapon), 2 medium test-gap entries and 4 low entries; deferred 4; rejected rows carry their reason in the triage log. The step-03 subagent could not be re-engaged without running detached, so the patches were applied by the main run.

Design-file deferrals: the 4 items in `deferred`.

Follow-up review recommended: the patches were not reviewed again, in particular drops that now fall on into the next Level and the per-weapon shot caps.

Verification: `npm test` 483 passed; `npm run build` passed; `npm run test:e2e` 6 passed; built-in browser at 1280×720 on a temporary database: chips, "Ho-ho-ho!", strong weapon, shield, +300, "+1 Life"/"Lives full" seen.

Residual risks: pickup labels can overlap the shout text; sounds, spoken voice, shake in motion and 60 FPS were not judged.

Note: Coverage tables: 11 rows; collapsed: none; whole-PBI left out: none; stale: none; no row: none.
Note: Keys checked: K3.
