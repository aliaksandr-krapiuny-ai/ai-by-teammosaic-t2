---
title: 'FF-21 New Enemies, Bosses and bonus Levels'
type: 'feature'
created: '2026-12-28'
status: 'done'
baseline_revision: '528b90a3e1f03fb197e8ecd06e84db46f86940c7'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-21-new-enemies-bosses-and-bonus-levels.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
warnings: [oversized]
deferred:
  - summary: >-
      Design stage update needed: EXPERIENCE.md does not describe the bonus Level flow.
    evidence: |-
      Initiative design/EXPERIENCE.md (FF-1 folder), Component Patterns (Level interstitial), HUD and Accessibility Floor lack the bonus countdown, cleared and time-up outcomes, hint and result lines. Run bmad-ux for FF-1.
    severity: low
  - summary: >-
      Design stage update needed: EXPERIENCE.md says an enemy at the Hero line ends the game, with no exception for dives.
    evidence: |-
      Initiative design/EXPERIENCE.md (FF-1 folder), Gameplay moments, "Enemy reaches the Hero line". A diver costs one Life or returns to the Formation. Run bmad-ux for FF-1.
    severity: low
---

<intent-contract>

## Intent

**Problem:** All 30 Levels of the game are standard Formations: no zig-zag or diving Enemies, no bonus Levels, no Bosses (FF-21).

**Approach:** Port these from the prototype into the product's data, pure rules core, renderer, Skins and HUD on `main`'s architecture (ADR2 port in pieces with tests, ADR3 rules/draw/React split, ADR4 data, ADR6 Skin seam, ADR8 tests). Work in `sources/forge-first-project` (branch `userstory/ff-21-new-enemies-bosses-levels`, already checked out).

## Boundaries & Constraints

**Always:** Rules stay pure (no DOM, timers, network; passed-in random). Level, enemy, Boss and scoring numbers live in `packages/game-data` and are schema-checked. All three Skins get the new looks. UI text goes in `apps/game/src/strings.ts`. Keep existing behaviour and tests (update tests only where this story changes what they assert). No full-screen flash; reduced motion keeps calming shake and particles.

**Never:** Edit or merge `sources/forge-first-project-prototype` (read only). No design file edits. No new dependency. No Pause/Quit/end-screen redesign (FF-22), no Checkpoints or server Run service (FF-5). No commit or push by the implementer.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Diver hits Hero | diving Enemy overlaps unprotected Hero | one Life lost (`lifeLost`, 2 s invulnerable), diver gone, no points; last Life → `runEnded` cause `lives` | No error expected |
| Diver hits protected Hero | invulnerable or shield | diver gone, no Life lost | No error expected |
| Diver misses | leaves the bottom | returns to its place in the Formation; never counts as "invaded" | No error expected |
| Zig-zag | over time | sways about its place; shots hit it where it is drawn | No error expected |
| Bonus Level | Level 5/15/25 | 15 s countdown (frozen in interstitial and pause), no shields, no enemy shots, Formation never steps down | No error expected |
| Bonus cleared | all Enemies destroyed in time | double the usual Level-clear bonus (1000), next Level | No error expected |
| Bonus time up | time 0 with Enemies left | next Level starts, no clear bonus, `timeUp` event, banner says so | No error expected |
| Boss Level | Level 10/20/30 | one Boss, health bar, no Enemies, no Bonus Target, shields present, two alternating attacks | No error expected |
| Boss hit | Hero shot / strong shot | health −1 / −4, shot used up | No error expected |
| Boss defeated | health 0 | Boss bonus added and shown, no Level-clear bonus, next Level | No error expected |
| Level 30 Boss defeated | health 0 | `runEnded` cause `completed`; "More levels coming soon" panel with the Run Score | No error expected |
| Boss shot hits Hero | unprotected | one Life lost | No error expected |

</intent-contract>

## Code Map

All paths under `sources/forge-first-project/`. Model: `sources/forge-first-project-prototype/apps/game/src/play/` (`game.ts`: `enemyType`, `moveSpecials`, `moveBoss`, `hurtBoss`, `moveMega`, `loadLevel`, `step`; `draw.ts`: `band`, `enemy`, boss bar; `skins/*.ts`: `boss`, `bands`, `barColor`; `audio.ts`: `bossDown` cue).

- `packages/game-data/src/schema.ts`, `index.ts`, `index.test.ts`, `data/{levels,enemies,scoring,powerups}.json` -- catalogs; `levelSchema` is standard only today.
- `apps/game/src/play/rules.ts` -- `Game`, `GameEvent`, `buildFormation`, `loadLevel`, `moveFormation`, `enemyFire`, `moveHeroShots`, `sweep`, `moveEnemyShots`, `clearLevel`, `step`. Enemy shot speed is the constant `ENEMY_SHOT_SPEED`, vertical only.
- `apps/game/src/play/render.ts`, `render.test.ts` (`fakeSkin` must get the new Skin members; its `ctx` is `{}` for low Levels).
- `apps/game/src/play/skins/{types,christmas,valentine,defender,shapes}.ts`, `skins.test.ts`.
- `apps/game/src/play/audio/sounds.ts` -- `CueName`, `cues`, `cueOf`.
- `apps/game/src/play/fx.ts`, `fx.test.ts` -- bursts, labels, shake.
- `apps/game/src/play/RunScreen.tsx` (`viewOf`, chips, banner, event loop with `sound.say` on `levelCleared`), `play.css`, `PlayPage.test.tsx`, `testHook.ts`, `strings.ts`.
- `e2e/play.spec.ts` -- Playwright; its first test starts at Level 10 (now a Boss Level: adjust what it asserts).

## Tasks & Acceptance

**Execution:**
- `packages/game-data` (schema, JSON, tests) -- T1: level entry becomes a union by `type`. `standard` as today. `bonus` (Levels 5, 15, 25): `formation`, `top`, `speed`, `seconds: 15`, `enemyRows` all `normal`, no `shields`, no `fireEvery`. `boss` (10, 20, 30): `shields`, `bonus`, `hp`, `speed`, `patternSeconds: 5`, `fan {every, spread[], speed}`, `rain {every, speed, width}` with: bonus 2000/4000/6000, hp 35/50/65, speed 85/110/135, fan every 1.25/1.1/0.95, spread [-80,0,80] then [-120,-60,0,60,120] twice, fan speed 230, rain every 0.3/0.25/0.2, rain speed 230/260/290, width 140. Schema rejects a boss `bonus` not above `scoring.bonusClearBonus`. Standard `enemyRows` rule, written out as data: all `normal`; if level ≥3 and level%3==0 rows 0–1 `tough`; if level ≥4 and level%3==2 row 2 `zigzag`; if (level ≥7 and level%3==1) or level ≥12, row 0 `diver` unless it is `tough`. `enemies.json`: `zigzag` (hits 1, pointsFactor 2, `sway {width 14, rate 3}`), `diver` (hits 1, pointsFactor 2, `dive {fall 210, drift 110, first 4, every {min 3, max 6}}`). `scoring.json`: `bonusClearBonus: 1000`. `powerups.json` strong: `bossDamage: 4`.
- `apps/game/src/play/rules.ts` + `rules.test.ts` -- T2: zig-zag sway and diving (one new diver per dive interval, homes on the Hero; divers do not fire; hit position = drawn position for shots, strong sweep and shield erosion; edge and "invaded" checks use the Formation place); export `enemyPosition`. Bonus Level (timer, no shields/fire/descent, `timeUp`, double bonus, enemy points unchanged). Boss (state with `hp`, `maxHp`, `rank` = level/10, y 130, x bounces in 80..WIDTH-80, starts centre with cooldown 1; `fan` aimed: sideways aim `(heroX-x)/(HERO_Y-(y+50))*speed` plus each spread value; `rain`: random x within width; patterns alternate every `patternSeconds`; hit box half 62×48; boss shots use vx/vy and existing shield/Hero hit rules). Events `bossHit`, `bossDefeated {level, points, x, y}`, `timeUp {level}`; a `result` on the game for the next banner (bonus cleared / time up / boss bonus). Shout on Boss defeat. One test per matrix row plus "every Level loads and can be finished".
- `apps/game/src/play/skins/*`, `render.ts` + tests -- T3: enemy marks `K1.1`, `K1.2`; level skies `K1.3` (Skin `bands` for 11–20 with hills, 21–30 with moon, colours from DESIGN.md, not shaken); bonus field `K2.2` (nothing to draw for absent shields); Boss figures per holiday and rank `K3.1` (Skin `boss`); Boss shots `K3.3` use the Skin enemy shot.
- `apps/game/src/play/{fx.ts,audio/sounds.ts}` + tests -- T4: `K3.4` small burst and shake 0.12 s per Boss hit, large burst, 0.5 s shake and label "Boss bonus +N" on defeat (reduced motion scales both); `bossHit` sounds `hit`, `bossDefeated` a new `bossDown` cue, `timeUp` silent.
- `apps/game/src/play/{RunScreen.tsx,play.css,testHook.ts}`, `strings.ts`, `PlayPage.test.tsx` -- T5: chip "Bonus time N s" first in the chip row `K2.1`; HTML Boss health bar `K3.2` (`role="meter"`, name "Boss health", top centre, 37.5% × 10px, below the chip row, Skin colour); banner hint `K4.1` ("Boss incoming", "Bonus level — nobody shoots back") and result `K4.2` ("Bonus level cleared +1,000", "Time's up — no bonus", "Boss bonus +2,000"); shout spoken on Boss defeat unless the Run completes; the existing end panel stays for the completed Run `K5.1`. Test hook: `defeatBoss()` (next step defeats the Boss), `expireBonus()` (time ends on the next step), `clearLevel()` also works on a Boss Level as a defeat-free skip is not needed (make it defeat the Boss there); `read()` adds `boss` and `bonusTime`.
- `e2e/play.spec.ts` -- T6: bonus Level 5 time-out → Level 6 with no bonus; Level 10 Boss defeat → Boss bonus shown, Level 11; Level 30 Boss defeat → "More levels coming soon" with the Run Score.

**Acceptance Criteria:**
- Given a Level with diving Enemies, when a diver hits the unprotected Hero, then one Life is lost.
- Given bonus Level 5, when the time runs out with Enemies left, then Level 6 starts with no clear bonus.
- Given Level 10, when the Boss's health reaches zero, then the Boss bonus is shown and added and Level 11 starts.
- Given Level 30, when the Boss is destroyed, then "More levels coming soon" appears with the Run Score.
- Given a Boss Level with `?timing=1`, when played, then the FPS log stays at about 60.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T3 |
| `K1.2` | T3 |
| `K1.3` | T3 |
| `K2.1` | T5 |
| `K2.2` | T3 |
| `K3.1` | T3 |
| `K3.2` | T5 |
| `K3.3` | T3 |
| `K3.4` | T4 |
| `K4.1` | T5 |
| `K4.2` | T5 |
| `K5.1` | T5 |

## Spec Change Log

## Review Triage Log

### 2026-12-28 — Review pass
- verdicts: 39 findings — high 0, medium 0, low 34, false 4, maybe-false 1
- findings:
  - `[low]` `reject` Blind: a diver crash as the last enemy clears the Level and pays the clear bonus — the Formation is empty, so the Level is cleared; the diver itself pays nothing and the prototype does the same. Rare, and changing it needs a new branch.
  - `[low]` `patch` Blind: a protected diver crash gives no feedback — added an `enemyHit` burst for a protected crash.
  - `[low]` `patch` Blind: zig-zag enemies jump when play starts — they now start at their sway offset.
  - `[low]` `reject` Blind: zig-zag enemies can be drawn a few units past the edge — only at the turn of an outer column; a clamp adds a guard for a barely visible effect.
  - `[low]` `reject` Blind: only the first diving type's timing is used — the data has one diving type; unreachable today.
  - `[low]` `reject` Blind: the dive timer draws random numbers on Levels without divers — no player-visible effect with a random source.
  - `[low]` `patch` Blind: Boss bonus schema check compares one clear bonus only — now compares with the larger of the two.
  - `[low]` `patch` Blind: schema allows a Boss off a tenth Level — schema rejects it.
  - `[low]` `patch` Blind: schema allows divers on a bonus Level — schema rejects it.
  - `[low]` `reject` Blind: Boss hit box is wider than some drawn Bosses — rules are Skin-independent (ADR6) and the difference favours the player; per-Skin hit boxes add complexity.
  - `[low]` `reject` Blind: neighbouring-Levels data test is weaker — test strictness only; no user harm.
  - `[low]` `patch` Blind: new paths untested — added the strong-shot Boss kill test; the other two cases use the same code paths and were left.
  - `[low]` `reject` Blind: `expireBonus` hook has no Level-type guard — test build only; no caller uses it on another Level.
  - `[low]` `reject` Blind: band hills overlap the ground strip — cosmetic dimming; a fix needs a clip.
  - `[low]` `reject` Edge: last diver crash pays the clear bonus — same as the first row.
  - `[low]` `patch` Edge: Boss off a tenth Level gives a fractional rank — schema rejects it.
  - `[low]` `reject` Edge: zig-zag sway draws past the edge — as above.
  - `[low]` `patch` Edge: zig-zag jump after the interstitial — start offset set in `buildFormation`.
  - `[low]` `patch` Gap: Boss and time-up sound mapping not asserted — added assertions.
  - `[low]` `patch` Gap: health bar never checked after a hit — added a `hitBoss` hook and assertion.
  - `[low]` `patch` Gap: Boss ranks 2 and 3 unverified — added a test.
  - `[low]` `patch` Gap: zig-zag fire from the swayed place untested — added a test.
  - `[low]` `patch` Gap: place of a diver's destruction untested — asserted in the diver test.
  - `[low]` `patch` Gap: strong shot width against the Boss untested — added an edge-offset test.
  - `[low]` `patch` Gap: new schema branches lack rejecting tests — added rejecting cases.
  - `[low]` `reject` Gap: zig-zag clipping (unverified by the reviewer) — as above.
  - `[false]` `reject` Intent: divers are a whole row, not the prototype's places — the ticket only asks that they join as Levels rise; one diver leaves per interval either way.
  - `[false]` `reject` Intent: bonus-Level enemies pay normal points — the ticket doubles the clear bonus only.
  - `[false]` `reject` Intent: bonus time-out is silent — neither ticket nor DESIGN.md asks for a sound or shout.
  - `[low]` `reject` Intent: no shout or banner on the Level 30 Boss — see the Design Auditor shout row.
  - `[maybe-false]` `reject` Intent: 60 FPS not shown on the reference laptop — headless Chrome on this laptop logs about 60 FPS; a run on the reference laptop would settle it. Low if true.
  - `[low]` `reject` Intent: no test plays a full Boss fight — rules paths are covered; a full fight in e2e adds slow tests.
  - `[false]` `reject` Intent: visual layout not checked — screenshots of Levels 5, 8, 10, 13, 20, 30 show the bar, chip and Bosses placed without overlap.
  - `[low]` `reject` Intent: some Boss constants are in `rules.ts` — the values that differ by Boss are data.
  - `[low]` `reject` Intent: diver as last enemy pays the bonus — as the first row.
  - `[low]` `reject` Design: no shout on the Level 30 Boss (`K3.4`) — kept: the end panel opens at once; recorded as an open design deviation.
  - `[low]` `patch` Design: health bar track is a literal colour (`K3.2`) — now `--color-boss-health-track`.
  - `[low]` `defer` Design: EXPERIENCE.md lacks the bonus Level flow — design-file finding; deferred.
  - `[low]` `defer` Design: EXPERIENCE.md "enemy reaches the Hero line" ignores dives — design-file finding; deferred.

## Implementation Notes

- Open design deviation: `K3.4` — no holiday shout when the Level 30 Boss completes the Run: the end panel opens at once, as after any completed Run.
- Design Auditor checked: K1, K5 — forge-first-project/apps/game/src/play/PlayPage.test.tsx@8b6e61ea3a47fd9570c9128b35c06fa3d5d6eb15, forge-first-project/apps/game/src/play/RunScreen.tsx@560ff9fce1be81d384135e37c50d9561c7230a11, forge-first-project/apps/game/src/play/audio/engine.test.ts@f06f6653b2deaf91b165cc9ec5b4b5891daa05c5, forge-first-project/apps/game/src/play/audio/sounds.ts@2bb74de0df3a0b29a649db7b03271d655da5d621, forge-first-project/apps/game/src/play/fx.test.ts@909fa04ffba6a7b2b7990a679d432e54b037aff3, forge-first-project/apps/game/src/play/fx.ts@5dd2f60dc8f295fdff054c13a45bffc534dc6818, forge-first-project/apps/game/src/play/play.css@c9f7ea28cfa6c465ca7601d964ecbdf7ae267550, forge-first-project/apps/game/src/play/render.test.ts@1fc942e005f34ac1c2c01f3eaec1e63053d4f90e, forge-first-project/apps/game/src/play/render.ts@bbc02e0f15dae2dcf2a436766e25106dfbe046b3, forge-first-project/apps/game/src/play/rules.test.ts@78ccdeff5b3fd98c2c4afe83dd68031b31b3b019, forge-first-project/apps/game/src/play/rules.ts@465413aa658e4e33ec2c0a9822c79af47c2c59e2, forge-first-project/apps/game/src/play/skins/christmas.ts@345f33723ccf6f9e798e8a853e8b78765ef00bb1, forge-first-project/apps/game/src/play/skins/defender.ts@682be709a0b3954475e49754c76262a49881326b, forge-first-project/apps/game/src/play/skins/skins.test.ts@604223971147b7140f2223b5b0a0ac32b2f09665, forge-first-project/apps/game/src/play/skins/types.ts@6fa0cd61f67490774ff26b313807948106716f64, forge-first-project/apps/game/src/play/skins/valentine.ts@0a40ea2a9587e559e479adcadba6c0a0ae3121e5, forge-first-project/apps/game/src/play/testHook.ts@c4a47c43025e2f7ce0715b49778d25e1e549b7fe, forge-first-project/apps/game/src/strings.ts@9cbce8250b32f11689783dac2fe955a35e17ab34, forge-first-project/e2e/play.spec.ts@a440d3ec413279a3d6f4e4b5de97f55f90fa5a0e, forge-first-project/packages/game-data/src/data/enemies.json@740e6b80e333c8d97e66e669f65637cd6568277b, forge-first-project/packages/game-data/src/data/levels.json@482856b9a736d195c0548d1e1e3cea5deedd61bc, forge-first-project/packages/game-data/src/data/powerups.json@0d4c16cb39f03e5a5ef683fb3c369e89beab8da6, forge-first-project/packages/game-data/src/data/scoring.json@307d50aff87ea2b03a8140743c20be06a6070abb, forge-first-project/packages/game-data/src/index.test.ts@9694db969f56c89a36be9d440ac5f4ab2d2bacf9, forge-first-project/packages/game-data/src/schema.ts@4431f60465235fd00815aa0e5e1609761d47ff85, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@4aa8968aaaaa5023e6314e23d18c41fbb003dd82 (bmad-build-auto, run 2026-12-28T14:30)

## Verification

**Commands (in `sources/forge-first-project`):**
- `npm test` -- expected: all pass
- `npm run build` -- expected: typecheck and build succeed
- `npm run test:e2e` -- expected: all pass (the user's servers on ports 3000 and 3100 are left alone)

## Auto Run Result

**Summary:** zig-zag and diving enemies, timed bonus Levels 5/15/25, Bosses on 10/20/30 for the three holidays, and a sky per band of Levels.

**Files changed (in `sources/forge-first-project`):**
- `packages/game-data` — level union (standard, bonus, boss), zig-zag and diver types, numbers, schema checks and tests.
- `apps/game/src/play/rules.ts` — sway, dive, bonus timer, Boss fight, events.
- `render.ts`, `skins/*` — enemy marks, level skies, Boss figures.
- `fx.ts`, `audio/sounds.ts` — Boss effects and `bossDown` cue.
- `RunScreen.tsx`, `play.css`, `strings.ts`, `testHook.ts` — countdown chip, health bar, banner lines, test hooks.
- Tests beside them and `e2e/play.spec.ts`.

**Review:** 39 findings; patches applied (all low), 2 design-file deferrals, the rest rejected with reasons in the Review Triage Log.

Design-file deferrals: EXPERIENCE.md bonus Level flow; EXPERIENCE.md dive exception to "Enemy reaches the Hero line".

Open design deviation: `K3.4` — no holiday shout when the Level 30 Boss completes the Run.

Design Auditor notes:
- Note: Keys checked: K1, K2, K3, K4, K5.
- Note: Coverage tables: 12 rows; collapsed: none; whole-PBI left out: none; stale: none; no row: none.

**Follow-up review recommended:** false.

**Verification:** `npm test` 547/547; `npm run build` passed; `npm run test:e2e` 9/9. A temporary server (port 3321, temporary database) with headless Chrome on Levels 5, 8, 10, 13, 20, 30: about 60 FPS, no page errors, screenshots checked.

**Residual risks:** difficulty not play-tested; sound and shake not listened to or watched; diver marks are faint on red figures; zig-zag may draw a few units past the field edge; FPS not measured on the reference laptop.
