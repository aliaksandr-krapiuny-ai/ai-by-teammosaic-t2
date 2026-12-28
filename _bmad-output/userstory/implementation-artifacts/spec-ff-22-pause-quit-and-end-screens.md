---
title: 'Pause, Quit and end screens'
type: 'feature'
created: '2026-12-28'
status: 'done'
baseline_revision: '8516fa54b17f96279d58fd1a8c2bf2b016dcac4b'
review_loop_iteration: 0
followup_review_recommended: false
context:
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-22-pause-quit-and-end-screens.md'
warnings: ['oversized']
deferred:
  - summary: >-
      EXPERIENCE.md lacks the "Your results" table and still lists a Checkpoint rule, Retry busy, rank, Leaderboard and Log out for screens that do not have them yet.
    evidence: |-
      Design Auditor; only the Design stage may change the file.
    severity: low
  - summary: >-
      DESIGN.md has no state for session expiry or Retry busy/failure.
    evidence: |-
      Design Auditor; they arrive with Accounts and FF-5.
    severity: low
---

<intent-contract>

## Intent

**Problem:** The game has only a bare Pause panel (Resume), no Quit, no volume control, no "How to play", and its end panel saves and compares nothing.

**Approach:** Build the FF-22 ticket in `sources/forge-first-project` (all paths below are relative to it): full Pause overlay with Quit and 3-2-1 countdown, "How to play", a Run-saving interface with a browser-tab stand-in, full end screens with a "Your results" table (also on the menu), HUD Offline and Lives emphasis, screen-reader announcements.

## Boundaries & Constraints

**Always:** Canvas 2D; rules core stays pure (no DOM, timers, network). Sound and music on by default. All copy in `strings.ts`, exact texts from EXPERIENCE.md. Everything fits 1280×720 without scrolling. Keyboard-operable. Settings, seen flags, results and Best Scores live in `sessionStorage` and everything works with storage blocked. A pending submission is never stored.

**Never:** No server/API/database change, no login, rank, Leaderboard or Log out, no new dependency, no component library, no change to Level data or scoring. Do not edit files outside the code repo except this spec; never edit a design file; never touch `sources/forge-first-project-prototype`; do not commit or push; do not start servers on ports 3000 or 3100.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Pause | P/Esc in a Run | Rules, Power-up timers, invulnerability, effects, music freeze; Resume focused | — |
| Resume | P, Esc, or Resume by Enter/Space/click | 3, 2, 1 (1 s each), then play; a key tapped during the countdown does nothing | P/Esc or tab-away during countdown pauses again |
| Auto-pause | tab blur/hidden or window < 1280×720 | Paused with the away hint; never resumes by itself; also during countdown | — |
| Volume | arrow keys on a slider | that channel only changes loudness; kept in sessionStorage | broken value → default |
| Quit | Quit → confirm | "Quit and submit your Run Score?", Cancel focused; Esc/Cancel returns to Pause; Quit → "Game Over" / "You quit", submitted | held key cannot confirm |
| New Best | saved score > Best at Run start (same nickname, holiday) | "New Best!" | equal or 0 → no flag |
| Save fails | stand-in unavailable (offline) | "Couldn't save yet — keep this tab open, retrying."; Retry/Menu usable; leave warning; retried until saved | warning gone after save |
| Rejected / lost | service answers so | "Score could not be verified. Your previous scores are kept." / "Lost" + "This Run expired and its score can't be saved."; previous Best kept | no more retries |
| Abandoned | reload/leave mid-Run | nothing submitted, no result row | — |
| How to play | first Run of a holiday in this session | overlay before play; Enter/Space/Esc dismiss; not again for that holiday | held Enter from the menu does not dismiss |

</intent-contract>

## Code Map

- `apps/game/src/play/RunScreen.tsx` -- frame loop, keys (`down`/`up`, `armed` set keeps held keys off buttons), `Pause` state `'asked'|'away'`, `stopped()`, end panel, `retry`. Extend; move panels to new component file(s) if it grows large.
- `apps/game/src/play/PlayPage.tsx` -- nickname, temporary menu, holds `useGameAudio`; `FormScreen` from `pages/parts.tsx` (`keepFocus` there is used on the Run's `<main onMouseDown>`: it must not block dragging `input[type=range]`).
- `apps/game/src/play/results.ts` -- nickname in sessionStorage key `holiday-invaders:player` (keep its shape).
- `apps/game/src/play/rules.ts` -- `EndCause`, `end()`, `step()`; `Game.cause`.
- `apps/game/src/play/useGameAudio.ts`, `audio/engine.ts` (`EFFECTS_VOLUME` 0.8, `MUSIC_VOLUME` 0.6, `say`), `audio/settings.ts` (`AUDIO_KEY`), `AudioControls.tsx` (`AudioSwitches`).
- `apps/game/src/play/testHook.ts` -- test/dev-only hook `window.__holidayInvaders`.
- `packages/shared/src/index.ts` -- shared types.
- `apps/game/src/strings.ts`, `apps/game/src/play/play.css`, `apps/game/src/theme.css` tokens.
- `apps/game/src/play/PlayPage.test.tsx`, `rules.test.ts`, `audio/*.test.ts`, `e2e/play.spec.ts` -- existing tests assume instant resume and no "How to play"; update them.
- Read only: `../forge-first-project-prototype/apps/game/src/play/PlayPage.tsx` (~line 225) and `results.ts` -- the "Your results" table (columns Mode, Level, Score; short holiday names; best five of the nickname).

## Tasks & Acceptance

**Execution:**
- `packages/shared/src/index.ts`, `apps/game/src/play/saves.ts` (new) -- T1: types for the single Run-saving interface (`RunService`: `start(player, holiday)` → run id and Best Score; `submit(run)` → promise of saved/rejected/lost, a thrown/rejected promise means retry; read Best Score and results) and `createTabRunService()`, the stand-in: keeps Best Score per nickname+holiday and the results (cap 50, best first) in sessionStorage with an in-memory fallback; fails while `navigator.onLine` is false; answers lost for a run id it never issued, rejected for a score that is not a non-negative integer. Plus a save queue living outside React components (module level, resettable and service-injectable for tests): states saving/saved/retrying/rejected/lost per run, retry every 5 s and on the `online` event, `beforeunload` warning exactly while something is pending, continues after Menu or Retry, one submission per Run, no storage of pending ones.
- `apps/game/src/play/rules.ts` -- T2: `EndCause` gains `'quit'`; exported `quit(game)` ends the Run once and returns its `runEnded` event.
- `apps/game/src/play/audio/settings.ts`, `engine.ts`, `useGameAudio.ts` -- T3: `musicVolume` and `effectsVolume` 0–100, default 70 (loudness at 70 equals today's), saved with the switches; applied to the channel gains and to the spoken shout's volume.
- `apps/game/src/play/RunScreen.tsx`, `PlayPage.tsx`, new panel components, `strings.ts`, `play.css` -- T4: "How to play" panel (`K1.1`): title, controls list, Power-ups with one line each, focused "Start"; Enter/Space/Esc; seen flag per holiday in sessionStorage (in-memory fallback); Run does not advance and the tune is silent until dismissed.
- same files -- T5: Pause panel (`K2.1`) with Resume (initial focus) and Quit; audio controls (`K2.2`): existing three switches and labelled sliders "Music" and "Sound effects" (step 5, percent shown); key legend (`K2.3`); confirm panel replacing it (`K3.1`); countdown (`K4.1`) after every resume. Key rules of the matrix; arrows must work on sliders; M/S/N keep working.
- same files -- T6: end screen: title, cause after Game Over/Quit only, Run Score, Best Score, Level reached, "New Best!" only once saved (`K5.1`); "Saving score…" stands for Best Score until confirmed, save-state line "Saving score…"/"Saved"/retrying/rejected/lost (`K5.2`); Retry (initial focus) and Menu button or Esc (`K5.3`); "Your results" table (`K5.4`). Retry reads the Best Score afresh.
- same files -- T7: HUD "Offline" from browser online/offline events (`K6.1`); Lives figure emphasis on each lost Life, colour only under reduced motion (`K6.2`); visually hidden live region announcing Game Over with cause, Run Score, Level reached, then the save result and "New Best!" (Level start and Boss incoming are already in the banner's live region); canvas stays labelled "game area".
- `apps/game/src/play/PlayPage.tsx`, `play.css` -- T8: menu: "Your results" panel to the right of the menu panel (`K7.1`), absent without results; the menu still fits 1280×720.
- `apps/game/src/play/testHook.ts`, tests (`PlayPage.test.tsx`, `saves.test.ts` new, `rules.test.ts`, audio tests), `e2e/play.spec.ts` -- T9: hook gains a way to make submissions fail and succeed again (test/dev builds only); cover every matrix row and AC; e2e: How to play, pause + slider + countdown, Quit → end screen, New Best, failing save with leave warning; keep all flows inside 1280×720.
- `README.md` -- T10: update the game section if it describes controls or flows.

**Acceptance Criteria:**
- Given a Run, when P is pressed, then gameplay, Power-up countdowns and invulnerability freeze until resume and the 3-2-1 countdown.
- Given the Pause overlay, when a slider is moved by keyboard, then that channel's loudness changes and is kept for the browser session.
- Given the Pause overlay, when Quit is confirmed, then the end screen shows "Game Over", "You quit" and the Run Score.
- Given a Run Score above the nickname's Best Score in that holiday, when the Run ends and is saved, then "New Best!" is shown.
- Given a failing submission, when the end screen shows, then it reads "Couldn't save yet — keep this tab open, retrying.", actions stay usable and leaving warns first.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T4 |
| `K2.1` | T5 |
| `K2.2` | T5 |
| `K2.3` | T5 |
| `K3.1` | T5 |
| `K4.1` | T5 |
| `K5.1` | T6 |
| `K5.2` | T6 |
| `K5.3` | T6 |
| `K5.4` | T6 |
| `K6.1` | T7 |
| `K6.2` | T7 |
| `K7.1` | T8 |

## Spec Change Log

## Review Triage Log

### 2026-12-28 — Review pass
- verdicts: 36 findings — high 0, medium 2, low 29, false 5, maybe-false 0
- findings:
  - `[medium]` `[patch]` False "New Best!" while an earlier save is pending (blind) — fixed in queue.submit, test added
  - `[low]` `[reject]` 50-result cap shared by nicknames — needs 50+ Runs in one tab under several names; same as prototype; fix adds logic
  - `[false]` `[reject]` "How to play" takes Enter/Space from other buttons (blind) — the only other button is tabIndex -1 and clicks keep focus (keepFocus)
  - `[false]` `[reject]` Countdown silent for screen readers — EXPERIENCE: the live region announces only Level start, Game Over, end results and the like
  - `[false]` `[reject]` "Offline" not announced — same EXPERIENCE rule
  - `[low]` `[reject]` Pending or failed save invisible after Menu — retry and leave warning work; no menu status is required
  - `[low]` `[reject]` Sliders uneven above 70 (clipping, shout capped) — cue peaks are small; speech cannot exceed 1
  - `[low]` `[reject]` No audible preview while paused — loudness does change; a preview cue adds behavior
  - `[low]` `[reject]` Key held before a keyboard resume ignored — same as the earlier release of held keys on pause
  - `[low]` `[patch]` Lives cap hard-coded in "How to play" — uses MAX_LIVES
  - `[low]` `[patch]` Holiday id union defined twice — Skin.id is HolidayId
  - `[low]` `[reject]` Stored results only partly validated — needs hand-edited storage
  - `[low]` `[patch]` e2e begin() comment wrong — comment corrected
  - `[low]` `[patch]` Fake timers leak between tests — restored in afterEach
  - `[low]` `[patch]` Screenshot scaffolding left in e2e — removed
  - `[low]` `[patch]` New Best: earlier Run retrying (edge) — same fix as row 1
  - `[false]` `[reject]` Enter/Space on Tab-focused HUD button in "How to play" — tabIndex -1: it cannot be Tab-focused
  - `[low]` `[reject]` submit promise that never settles — the stand-in always settles; FF-5 owns request timeouts
  - `[low]` `[reject]` Malformed stored result crashes table — needs hand-edited storage
  - `[medium]` `[patch]` Blur during "How to play"/Quit untested — tests added
  - `[low]` `[patch]` Focus after device notice untested on new panels — tests added
  - `[low]` `[patch]` Resume focus after Cancel then Pause untested — test added
  - `[low]` `[patch]` Level tie-break untested — test added
  - `[false]` `[reject]` "How to play" keydown cancels other buttons (gap layer) — no other button can hold focus
  - `[low]` `[reject]` Intent audit: no "report events" in RunService (ADR5) — Run events already come from step(); FF-5 adds the operation it needs
  - `[low]` `[reject]` Intent audit: start/best/results are synchronous — stand-in is local; noted in Design Notes
  - `[low]` `[reject]` Intent audit: blur on Quit/How to play keeps that panel, hint after Cancel unchanged — nothing runs under either panel
  - `[low]` `[patch]` Design: 4px literal instead of game-panel-tight token — CSS variable added
  - `[low]` `[patch]` Design: countdown and table typography literals — CSS variables added
  - `[low]` `[defer]` Design: no Checkpoint rule in "How to play" — open deviation recorded
  - `[low]` `[defer]` Design: a gained Life has no emphasis — open deviation recorded
  - `[low]` `[defer]` Design: Retry has no busy/start-failure state — open deviation recorded
  - `[low]` `[defer]` Design: end screen lacks Mode Select, Leaderboard, Log out, rank, session expiry — excluded by the Epic; open deviation recorded
  - `[low]` `[defer]` Design: "Your results" not in EXPERIENCE.md — Design stage change; asked for by the user
  - `[low]` `[defer]` Design: no DESIGN heading for session expired — arrives with Accounts
  - `[low]` `[defer]` Design: no DESIGN heading for Retry busy/error — arrives with FF-5

## Design Notes

`start` is synchronous in the stand-in; FF-5's server service will need it to be async with a busy Retry. Run events for FF-5 already come from `step()`; the interface adds no event reporting.

## Implementation Notes

- Open design deviation: `How to play (EXPERIENCE)` — no Checkpoint rule; Checkpoints arrive with FF-5.
- Open design deviation: `Game screen HUD, Lives (EXPERIENCE)` — only a lost Life is emphasized, as the ticket and `K6.2` say.
- Open design deviation: `End screen, Retry (EXPERIENCE)` — no busy or start-failure state: the stand-in starts a Run at once (FF-5).
- Open design deviation: `End screen actions (EXPERIENCE)` — no Mode Select, Leaderboard, Log out, rank or session expiry until FF-5, FF-7 and Accounts.
- Open design deviation: `End screen summary (EXPERIENCE)` — adds the "Your results" table of `K5.4`, asked for by the user.
- Design Auditor checked: K2, K3, K4 — forge-first-project/README.md@2d625114bb574afb088d2c0dfcc892106843f244, forge-first-project/apps/game/src/pages/parts.tsx@04178353f524dda25981b95de995bd71c1d030ae, forge-first-project/apps/game/src/play/AudioControls.tsx@f974af20aaaaf08531e2656c7e76219c477c59fd, forge-first-project/apps/game/src/play/PlayPage.test.tsx@746d3cb33435a118167cf0bf7ebc7fff0c2e46cc, forge-first-project/apps/game/src/play/PlayPage.tsx@da84d2603d3495914fc982b485589cf76d11e6cd, forge-first-project/apps/game/src/play/RunScreen.tsx@2bb2bbea1afcabd91571c1112682a4556842d5eb, forge-first-project/apps/game/src/play/audio/engine.test.ts@733e6f265981cc34ed74be49e1b2eaf6dfdf07f7, forge-first-project/apps/game/src/play/audio/engine.ts@14c3c28e3d2c649415e3ec6ed8d14dbcebd5251b, forge-first-project/apps/game/src/play/audio/settings.test.ts@02e2cf911d05c00c7cebedbe27559a0c7f1d7ad2, forge-first-project/apps/game/src/play/audio/settings.ts@34d1d7a6bb68277c1e11ffdc966cef12cf94f2ca, forge-first-project/apps/game/src/play/play.css@f7432cd2d1192c692c6aed2f97c3d69b803dcd42, forge-first-project/apps/game/src/play/rules.test.ts@ae69277c7c8a78ebee1265bb3f765d8a860d4ff5, forge-first-project/apps/game/src/play/rules.ts@3aa09a00d9d0b814ea543ac16970cc6f073eeb1c, forge-first-project/apps/game/src/play/skins/types.ts@6303880f7976ba83e405885a542ebf172b764dbd, forge-first-project/apps/game/src/play/testHook.ts@56ef2af27580adbd0e437edccbeb6de791199cd7, forge-first-project/apps/game/src/play/useGameAudio.ts@0a6ef69efd61de25201efe96492ea9800bc66ae5, forge-first-project/apps/game/src/strings.ts@48d126ee4b4c88fe2f32c4e55a0b6b784bb7d6bf, forge-first-project/apps/game/src/theme.css@fc624aad2aaee5e88364a2e5ec4b6e558bfd3015, forge-first-project/e2e/play.spec.ts@b6a4d40862bda833148c279bad09b6872142e290, forge-first-project/packages/shared/src/index.ts@6f3510563204f746f63de4428b5ea82c195c838d, forge-first-project/apps/game/src/play/Panels.tsx@a4d44e4e169731637a04404789b8d2e514000423, forge-first-project/apps/game/src/play/saves.test.ts@0faf84537c6934cd7263915a6219d7b77df4a9c6, forge-first-project/apps/game/src/play/saves.ts@f0254e4240a9f103af1865a0b44d4e3b351ee3e9, forge-first-project/apps/game/src/play/seen.ts@010e97db686181e4bf0d3efc5230ca298f251932, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@b4ec804752f7148057c8da2edf80f4db07013030 (bmad-build-auto, run 2026-12-28T15:00)

## Verification

**Commands (in `sources/forge-first-project`):**
- `npm test` -- expected: all pass
- `npm run build` -- expected: typecheck and build succeed
- `npm run test:e2e` -- expected: all pass

## Auto Run Result

**Summary:** "How to play", Pause with volume and resume countdown, Quit, the end screen with Retry and Menu, saving through the Run service stand-in, and the tab's "Your results" table.

**Files (sources/forge-first-project):**
- `apps/game/src/play/Panels.tsx` — How to play, Pause, Quit question, end panel, results table.
- `apps/game/src/play/saves.ts` (+ test) — Run service stand-in and the save queue with retry.
- `apps/game/src/play/seen.ts` — "How to play" seen mark per tab.
- `RunScreen.tsx`, `PlayPage.tsx`, `rules.ts`, `play.css`, `theme.css`, `strings.ts`, audio settings and engine — overlays, Quit, volume.
- `packages/shared/src/index.ts`, `pages/parts.tsx`, `skins/types.ts`, `testHook.ts`, `e2e/play.spec.ts`, `README.md` — shared types, menu aside, test hook, tests, docs.

**Review:** 38 findings from five layers. Patched: "New Best!" with a pending save (medium), missing tests for blur and focus (medium group and low), Lives cap text, holiday id type, design token variables, fake-timer cleanup, e2e cleanup. Deferred: two design-document gaps (frontmatter). Rejected: see the Review Triage Log, with the reason on each row.

**Open design deviations** (not deferred items; listed in Implementation Notes):
- How to play: no Checkpoint rule.
- Lives: no emphasis on a gained Life.
- Retry: no busy or start-failure state.
- End screen: no Mode Select, Leaderboard, Log out, rank or session expiry.
- End screen: adds the "Your results" table.

**Follow-up review recommended:** true (patched: 2 medium entries, the rest low). Unverified risk: the changed "New Best!" rule when a pending Run is later rejected (it can hide the flag).

**Verification:** `npm test` 593/593; `npm run build` passed; `npm run test:e2e` 10/10. Built-in browser at 1280x720 on a temporary database (port 3333): nickname, How to play, Pause, slider by keyboard (stored), Quit question, end screen with results, menu with results.

**Residual risks:** slider loudness not checked by ear; no screen reader run; Offline indicator, Lives animation and reduced motion not checked on screen.

