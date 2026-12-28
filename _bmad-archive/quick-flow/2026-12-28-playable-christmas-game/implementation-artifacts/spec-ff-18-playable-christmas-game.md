---
title: 'FF-18 Playable Christmas game'
type: 'feature'
created: '2026-12-28'
status: 'done'
review_loop_iteration: 0
followup_review_recommended: true
context:
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-18-playable-christmas-game.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/index.md'
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
warnings: ['oversized']
deferred:
  - summary: >-
      Design stage update needed: DESIGN.md lacks the "More levels coming soon" state and the Play now link.
    evidence: |-
      bmad-ux for FF-18; design/DESIGN.md, Components.
    severity: low
  - summary: >-
      Design stage update needed: EXPERIENCE.md lacks public /play, nickname and temporary menu, and says 4 Cover Shields.
    evidence: |-
      bmad-ux for FF-1; initiative design/EXPERIENCE.md, Information Architecture and Playfield.
    severity: low
  - summary: >-
      60 FPS, input timing and Edge, Firefox, Safari are not verified.
    evidence: |-
      Measure with ?timing=1 on the reference laptop.
    severity: medium (unverified)
  - summary: >-
      No automated check that the test hook is absent from the production bundle.
    evidence: |-
      Only a manual grep of apps/game/dist.
    severity: low
  - summary: >-
      /play has no Login or legal links.
    evidence: |-
      Public page that stores a nickname.
    severity: low
  - summary: >-
      Canvas is upscaled on large or high-DPI screens.
    evidence: |-
      Backing store is fixed at 800x600.
    severity: low
  - summary: >-
      Prototype sky bands per ten Levels are not ported.
    evidence: |-
      DESIGN.md names only the night sky.
    severity: low
baseline_revision: '10606f1c2c36dadc102f8c41f3456df70881f642'
---

<intent-contract>

## Intent

**Problem:** The application has accounts but no game.

**Approach:** Port the liked prototype into the app as a public `/play` page: nickname, temporary start-Level menu and a Christmas Run, with rules separated from drawing and screens (epic-ADR1..4, 6, 8). The story file in `context:` holds the deliverables and acceptance criteria; all of them are in scope.

## Boundaries & Constraints

**Always:**
- All paths below are relative to the code repository `sources/forge-first-project` (branch `userstory/ff-18-playable-christmas-game`). Do not commit; the caller commits.
- The prototype `sources/forge-first-project-prototype/apps/game/src/play/` is read-only and is the model for rules numbers, drawing and look; port it in pieces with tests (epic-ADR2). A server may be running on port 3100: leave it alone.
- Rules core: pure, no DOM, timers, network or `Math.random` inside; fixed step 1/60 s from an input snapshot; random source injected; reports events (epic-ADR3). Renderer only reads state. HUD and overlays are React HTML, re-rendered only when a shown value changes.
- Data (formations, shield layouts, enemy types, scoring, one explicit entry for each Level 1-30) is JSON in `packages/game-data`, checked by zod schemas.
- On-screen text in `apps/game/src/strings.ts`. Existing accounts pages, routes, API and tests keep working.
- `/play` works with and without a session and even when the session check fails (public page like the legal pages). No server calls from the game, no third-party analytics.

**Never:** merge the prototype branch; Power-ups, Bonus Targets, extra Lives, shouts, screen shake, particles (FF-20); zig-zag, diver, Bosses, bonus Levels (FF-21; Levels 5, 10, 15, 20, 25, 30 are standard Levels for now); audio and other holidays (FF-19); Quit, Pause volume controls, countdown, "How to play", Run saving, Best Score (FF-22); new runtime dependencies other than zod in game-data.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Start | nickname "  Ann  ", Level 7 | name "Ann"; Run at Level 7, 3 Lives, Score 0 | blank name: Continue disabled; over 16 chars cut |
| Bad level input | "", "0", "99", "abc" | clamped into 1-30 | no crash |
| Move and fire | arrow + Space held | Hero stays inside the field; capped rate; at most 2 Hero Projectiles | tap shorter than a frame still applies |
| Tough enemy | one hit, then another | survives first, destroyed by second, worth more | |
| Level clear | last enemy destroyed | bonus added, "Level N" interstitial, fresh shields, same Lives and Score | clearing Level 30 ends the Run ("More levels coming soon") |
| Hit | enemy shot on Hero | -1 Life, about 2 s invulnerable and blinking, no screen flash | hits ignored while invulnerable |
| Game Over | last Life, or enemy reaches Hero line | "Out of Lives" / "The invaders landed", Score, Retry and Menu | a key held at death must not activate Retry |
| Pause | P/Esc; tab blur; window under 1280x720 | nothing advances; auto-pause shows the "Paused while you were away" hint; window restore needs no reload | held keys are released; a held Space must not press Resume |
| Storage blocked | sessionStorage throws | game still works | swallow |

</intent-contract>

## Code Map

- `sources/forge-first-project-prototype/apps/game/src/play/{game.ts,draw.ts,PlayPage.tsx,play.css,results.ts,skins/christmas.ts,skins/shapes.ts,game.test.ts}` -- model (read-only).
- `apps/game/src/App.tsx` -- `Pages()` routes; legal pages render before the session check: do the same for `/play`.
- `apps/game/src/router.ts` -- path constants; `safeNext`, `isLegalPath`.
- `apps/game/src/device/DeviceGate.tsx`, `deviceSupport.ts` -- notice; hides (does not unmount) the page; `isDeviceSupported(window)`.
- `apps/game/src/pages/{parts.tsx,LoginPage.tsx}`, `theme.css`, `strings.ts`, `App.test.tsx` -- reuse classes, `AppLink`, test setup.
- `packages/game-data/src/index.ts` -- empty placeholder.
- `playwright.config.ts`, `vitest.config.ts`, `tsconfig.json`, `README.md`.

## Tasks & Acceptance

**Execution:**
1. `packages/game-data/` -- JSON catalogs, zod schemas, typed export, test (30 entries, unknown formation rejected); add zod dependency, vitest include and tsconfig support.
2. `apps/game/src/play/rules.ts` (split if large) + `rules.test.ts` -- port the in-scope rules on that data with events and end cause; seeded random in tests; cover every matrix rule row.
3. `apps/game/src/play/skins/` + `render.ts` -- replaceable per-holiday skin interface (epic-ADR6) and Christmas skin; draws `K3.1` sky, snow, rounded playfield, `K3.3` Santa hero blinking, `K3.4` imps with armour frame, `K3.5` shields, `K3.6` popper and coal. `TK` tokens: none.
4. `apps/game/src/play/PlayPage.tsx`, `play.css`, `results.ts` (nickname in sessionStorage) -- `K1.1` panel, `K1.2` field, `K1.3` Continue; `K2.1` panel with name and Change, `K2.2` start Level with quick picks 1/10/20/30, `K2.3` "Start Christmas run" with initial focus, `K2.4` key hint; `K3.2` HUD row above the field (Mode, Level, Score, Lives), `K3.7` key bar; `K4.1` interstitial with Level, Score, Lives (about 2 s, rules frozen); `K5.1` pause panel, `K5.2` Resume with focus; `K6.1` Game Over panel, `K6.2` Retry with focus, `K6.3` Menu. Fits 1280x720 without scrolling. Canvas has `aria-label` "game area".
5. `apps/game/src/{App.tsx,router.ts,strings.ts,pages/LoginPage.tsx}` -- public `/play` route, strings, a "Play now" link on Login.
6. `apps/game/src/play/{timing.ts,testHook.ts}` -- `?timing=1` logs FPS and key-to-frame time to the console; a `window` hook (read state, set up Level clear / Game Over) only when `import.meta.env.DEV` or mode `test`, absent from the production bundle.
7. `apps/game/src/play/PlayPage.test.tsx`, `App.test.tsx` -- entry, menu, pause, public route with and without session.
8. `e2e/play.spec.ts`, `playwright.config.ts` (build with `--mode test`) -- no session: nickname, start, play to Game Over through the hook, Retry, Menu.
9. `README.md` -- short "Play" section.

**Acceptance Criteria:**
- Given a visitor without a session, when they open `/play`, enter a nickname and start, then a Christmas Run begins at the chosen Level with 3 Lives and Score 0.
- Given a Run, when the window shrinks below 1280x720 and grows again, then the notice shows, the Run is paused and intact.
- Given `npm run build`, when the bundle is searched, then the test hook is not in it.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T4 |
| `K1.2` | T4 |
| `K1.3` | T4 |
| `K2.1` | T4 |
| `K2.2` | T4 |
| `K2.3` | T4 |
| `K2.4` | T4 |
| `K3.1` | T3 |
| `K3.2` | T4 |
| `K3.3` | T3 |
| `K3.4` | T3 |
| `K3.5` | T3 |
| `K3.6` | T3 |
| `K3.7` | T4 |
| `K4.1` | T4 |
| `K5.1` | T4 |
| `K5.2` | T4 |
| `K6.1` | T4 |
| `K6.2` | T4 |
| `K6.3` | T4 |

## Spec Change Log

## Review Triage Log

### 2026-12-28 — Review pass
- verdicts: 54 findings — high 0, medium 11, low 28, false 14, maybe-false 1
- findings:
  - `[low]` `[patch]` no-scroll e2e check cannot fail — e2e asserts HUD and key bar boxes inside the viewport
  - `[medium]` `[patch]` e2e leaves a hook build in dist — global teardown rebuilds the production build
  - `[low]` `[defer]` no automated check that the hook is absent from production — dist is grepped by hand this run
  - `[medium]` `[patch]` nickname cut before trimming — maxLength removed, tested through the field
  - `[false]` `[reject]` /play has no unsupported-browser banner — PRD and Epic put the banner on Login and Mode Select
  - `[low]` `[defer]` /play has no Login or legal links — new UI not in DESIGN.md
  - `[medium]` `[patch]` keys act under the device notice — keys ignored while unsupported
  - `[low]` `[defer]` canvas is upscaled on large or high-DPI screens — same as the prototype
  - `[medium]` `[patch]` drawing code never exercised — render.test.ts added
  - `[low]` `[patch]` shield erosion by enemies and speed-up untested — tests added
  - `[low]` `[reject]` schema accepts broken catalogs — our own data, covered by tests; guards would cover unreached states
  - `[low]` `[reject]` game data error would blank account pages — tests parse the catalog; lazy loading adds complexity
  - `[low]` `[patch]` timing log counts interstitial presses — not counted now
  - `[low]` `[patch]` panels lose focus on click; canvas label without role — focus kept on mouse down, role="img"
  - `[medium]` `[patch]` Hero shot can skip a shield block — swept span tested
  - `[low]` `[patch]` /play/ redirects to Login — isPlayPath accepts the slash
  - `[medium]` `[patch]` carried: nickname maxLength — as above
  - `[low]` `[patch]` held Enter on Change submits the name form — repeats cancelled
  - `[low]` `[patch]` held Space can press Start — repeats cancelled
  - `[medium]` `[patch]` carried: Esc at Game Over under the notice — as above
  - `[low]` `[reject]` schema allows a level top on the Hero line — own data, unreached
  - `[medium]` `[patch]` carried: hook build left in dist — as above
  - `[medium]` `[patch]` render has no test — added
  - `[low]` `[patch]` safeNext /play untested — added
  - `[low]` `[patch]` KeyA and KeyD untested — added
  - `[low]` `[patch]` visibilitychange pause untested — added
  - `[low]` `[patch]` menu held-Enter guard untested — added
  - `[low]` `[patch]` difficulty scaling unpinned — added
  - `[low]` `[patch]` enemy erosion untested — added
  - `[low]` `[patch]` frame gap cap untested — added
  - `[low]` `[defer]` carried: production bundle hook check not automated — as above
  - `[medium]` `[patch]` carried: test build left in dist — as above
  - `[maybe-false]` `[defer]` 60 FPS, input timing and four browsers not verified — needs the reference laptop and Edge, Firefox, Safari
  - `[low]` `[defer]` prototype sky bands per ten Levels not ported — DESIGN.md names only the night sky
  - `[low]` `[reject]` account e2e tests now run on a test-mode build — the mode only adds the test hook
  - `[false]` `[reject]` auto-pause on tab blur is beyond the story — the spec matrix asks for it
  - `[medium]` `[patch]` carried: nickname maxLength — as above
  - `[low]` `[defer]` "More levels coming soon" has no DESIGN.md heading — Design stage update needed; the code follows the story
  - `[low]` `[defer]` "Play now" link in no design file — Design stage update needed; the code follows the story
  - `[low]` `[defer]` public guest path missing from EXPERIENCE.md — Design stage update needed; the code follows the story
  - `[low]` `[defer]` nickname and temporary menu missing from EXPERIENCE.md — Design stage update needed; the code follows the story
  - `[low]` `[defer]` Cover Shields 3 to 5 against EXPERIENCE.md "4" — Design stage update needed; the code follows the story
  - `[false]` `[reject]` no Lives emphasis or hit animation — FF-22 owns the emphasis; the Hero blinks
  - `[false]` `[reject]` Game Over not announced by a live region — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no offline indicator — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` Pause has no controls legend — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no Quit or countdown — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no "How to play" overlay — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no mute, volume or M key — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no Power-ups or Bonus Targets — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no Boss Levels — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no Level reached — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` no Best Score, save state or rank — excluded by the story: delivered by FF-19 to FF-22
  - `[false]` `[reject]` end screen actions differ — excluded by the story: delivered by FF-19 to FF-22

## Design Notes

Entry screens are new and not in EXPERIENCE.md; the FF-4 Epic document and the story govern them. The HUD sits above the playfield (DESIGN.md `K3.2`), not drawn on canvas as in the prototype.

## Implementation Notes

- Design Auditor checked: K4, K5, K6 — forge-first-project/README.md@fcf2d1329810f623399d4a13bb7afda5a9e387eb, forge-first-project/apps/game/package.json@4b22be8e1075392f00f7e8cba1a888bf8396f881, forge-first-project/apps/game/src/App.test.tsx@9da97f6797dc35c82957f3c3fcc7b69b78254d84, forge-first-project/apps/game/src/App.tsx@59c1a6ebbe315b85e5b3db974b0c67fddd48621a, forge-first-project/apps/game/src/pages/LoginPage.tsx@d72459b73fdf36bd94cb06c975bccc8b8541730e, forge-first-project/apps/game/src/play/PlayPage.test.tsx@22d50b3e08e591ef9eb4981520fa6153831d0474, forge-first-project/apps/game/src/play/PlayPage.tsx@b4c13b46208b80f87aebcc84f83f0835f09d2cf3, forge-first-project/apps/game/src/play/RunScreen.tsx@4c4805622a94f203f3548e42240cbe113ebd2378, forge-first-project/apps/game/src/play/play.css@40ea43ff01545277b709978c061942742bbd5f9b, forge-first-project/apps/game/src/play/render.test.ts@a346fe507eead0e707330bf3ed14a30a01b6bc89, forge-first-project/apps/game/src/play/render.ts@ca941de36fd132a7228b3a2cd114db95a7314742, forge-first-project/apps/game/src/play/results.ts@62b6a3b9af7d6f51193cbbddb76ee9fd45db1722, forge-first-project/apps/game/src/play/rules.test.ts@ff490c079cbf23a907d065adad3df9d666962bc5, forge-first-project/apps/game/src/play/rules.ts@f5afe65edfbf413c495d58d7b74d6da4d93abbfe, forge-first-project/apps/game/src/play/skins/christmas.ts@450aa9ef0e3759bf650ce954f3a5057bd3fcec99, forge-first-project/apps/game/src/play/skins/shapes.ts@be097a2092d69ae10cd95ff3b920fe509b1dc6fd, forge-first-project/apps/game/src/play/skins/types.ts@e3c2b846afb0f985f6e0290493158d096bfbf25d, forge-first-project/apps/game/src/play/testHook.ts@f2565d68c2f0b0358cb9d09326bd29b93273d897, forge-first-project/apps/game/src/play/timing.ts@b47c7b21f253fbef23d24d711c74348697fbbee0, forge-first-project/apps/game/src/router.ts@2b06210cab6fc2f7d9fdf39b97c004376583e418, forge-first-project/apps/game/src/strings.ts@9e4277461268d207b7af8c3cc2205987a53bb999, forge-first-project/e2e/global-teardown.ts@208a8c3a608994da910a28d7f97561b394d7245b, forge-first-project/e2e/play.spec.ts@a8383e7a260ccecd69e945d85ebecc7c7ab7a851, forge-first-project/package-lock.json@7a01036838c9b2604283470f7c001c7b2ebaba84, forge-first-project/packages/game-data/package.json@ec527949bae9ab5286e51e4d75bf39774e65d83e, forge-first-project/packages/game-data/src/data/enemies.json@ad16583fc18e3ada1f6f04da57072b209325ee68, forge-first-project/packages/game-data/src/data/formations.json@412aadda91d402c61abdd003ab4d763bed5a8a2d, forge-first-project/packages/game-data/src/data/levels.json@60348f753f4f722b9909d12f781cb1ba6275274e, forge-first-project/packages/game-data/src/data/scoring.json@06fda908175b548196f393344083891c2d2a1539, forge-first-project/packages/game-data/src/data/shields.json@5aea2b4d1e7701cc18b1fa0586f2c6998acaf66a, forge-first-project/packages/game-data/src/index.test.ts@b57b27a671013dc17a31f0206132a30c226d7ede, forge-first-project/packages/game-data/src/index.ts@ebc47c17009fff17ba369c3a771acdceae56f146, forge-first-project/packages/game-data/src/schema.ts@e9f46177846ad8c42ecb1caf8822c986d4dcdb7e, forge-first-project/playwright.config.ts@51454475725777ee92ec8e34081830b8cb7da0af, forge-first-project/tsconfig.base.json@bf648b3b05865b0b4ca9ea9032c6ebdb5a271d8a, forge-first-project/vitest.config.ts@2acf559c1a0abd76a6672c9be37797f1f082a672, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@d1059835f43804d09fffa2123012056493ec62e2 (bmad-build-auto, run 2026-12-28T13:00)

## Verification

**Commands:**
- `npm test` -- expected: all pass
- `npm run build` -- expected: typecheck and build succeed
- `npm run test:e2e` -- expected: all pass

## Auto Run Result

Public `/play` page: nickname, temporary start-Level menu, Christmas Run on a canvas, HUD, pause, Game Over; rules apart from drawing; game data in `packages/game-data`.

Files (code repository): `packages/game-data/` catalogs, schema, test; `apps/game/src/play/` rules, render, Christmas skin, screens, timing, test hook, tests; `App.tsx`, `router.ts`, `strings.ts`, `LoginPage.tsx`; `e2e/play.spec.ts`, `e2e/global-teardown.ts`, `playwright.config.ts`; `vitest.config.ts`, `tsconfig.base.json`, `README.md`.

Review: medium and low patches applied, seven items deferred, rejections and reasons in the triage log.

Design-file deferrals: DESIGN.md (end state, Login link); EXPERIENCE.md (guest entry flow, Cover Shield count).

Follow-up review recommended: yes. Unverified risk: whether a Space held into a panel can still press its button on keyup in Firefox.

Verification after patches (2026-12-28): `npm test` 348 passed in 16 files; `npm run build` ok; `npm run test:e2e` 4 passed; no test hook in `apps/game/dist` afterwards. Played in the built-in browser on a separate server (port 3198, temporary database): Login page with its link, nickname, menu, Level 1 with shooting and scoring, pause, Game Over, Level 30. That pane was not in view, so frames were driven by a page shim; speed and smoothness were not judged there.

Residual risks: performance on the reference laptop and browsers other than Chrome are untested.
