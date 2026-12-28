---
title: 'FF-19 Three holidays and sound'
type: 'feature'
created: '2026-12-28'
status: 'done'
baseline_revision: 'f2594bbb9b25eca0ff6ded51f59466112053ed5e'
review_loop_iteration: 0
followup_review_recommended: true
context:
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/fixed-shooter-gameplay-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/index.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-19-holidays-and-sound.md'
warnings: [oversized]
deferred:
  - summary: >-
      Design stage update needed: DESIGN.md row K2.5 asks for a "muted text size" that no token names; the switches use 14px.
    evidence: |-
      bmad-ux, ticket FF-19, _bmad-output/userstory/planning-artifacts/design/DESIGN.md, row K2.5: name the text size.
    location: >-
      apps/game/src/play/play.css
    severity: low
  - summary: >-
      Design stage update needed: EXPERIENCE.md has no effects and music switches (keys S and N) or their HUD states.
    evidence: |-
      bmad-ux, ticket FF-1, _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md, Controls map and Session preferences.
    severity: medium
  - summary: >-
      An audio context left in WebKit's "interrupted" state may never be resumed.
    evidence: |-
      The engine resumes only a "suspended" context; settle by interrupting audio in Safari.
    location: >-
      apps/game/src/play/audio/engine.ts
    severity: medium (unverified)
---

<intent-contract>

## Intent

**Problem:** The game at `/play` offers only Christmas and is silent. Story FF-19 asks for three holidays and sound.

**Approach:** Add Saint Valentine's Day and Defender of the Fatherland Day skins and a holiday choice in the temporary menu, plus a synthesized audio engine (effects and music channels, per-holiday tune) with keys M, S, N and a visible mute state. Port look and sound from the prototype in pieces with tests.

## Boundaries & Constraints

**Always:**
- Code repo is `sources/forge-first-project`, branch `userstory/ff-19-three-holidays-sound`. Holidays differ only in skin (art, name, start label, tune, cues); rules, numbers and points are identical.
- Skin supplies look, sounds, music, names and texts (epic-ADR6). Rules core stays free of audio and DOM (epic-ADR3); cues come from the `GameEvent`s that `step` returns.
- Audio is on by default at a moderate volume and starts on the first key press or click on the game page. Settings live in `sessionStorage` (epic-ADR7); blocked storage must not break the page.
- M, S, N act on the menus and in a Run, never while a text or number field has the focus, never with Ctrl/Alt/Meta, not on key repeat, not under the device notice.
- All copy in `apps/game/src/strings.ts`. English only. All art and tunes are code-made and original.

**Never:** Do not edit, merge or commit in `sources/forge-first-project-prototype` (read only). No new dependencies, audio files or images. No holiday shouts / speech, screen shake, power-ups, Bonus Targets, bosses, new enemy types or volume sliders (later stories). No push. Never edit a design file.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Pick a holiday | Menu, choose Valentine's or Defender, Start | Run draws that skin, HUD names it, its tune plays; same level/score/lives rules | — |
| First gesture | New session, first key or click | Audio context created/resumed; tune plays; effects audible | No Web Audio or constructor throws: game stays silent, no error |
| Mute and restore | Sound on, press M, press M | All audio stops, HUD says "Muted"; then previous effects/music switches restored | — |
| Channel keys | Press S or N | Only that channel toggles; HUD says "Effects off" / "Music off" / "Sound off" for both | — |
| Typing a nickname | Focus in nickname field, type m, s, n | Letters entered; no audio setting changes | — |
| Settings persist | Toggle, reload in the same tab | Same settings | Bad or blocked storage: defaults (all on) |
| Not playing | Paused, tab hidden or Run over | Music silent; game-over cue plays once on Run end; Resume restarts music | — |
| Leave page | `/play` unmounts | Music timer cleared, audio context closed | — |

</intent-contract>

## Code Map

Paths below are relative to `sources/forge-first-project/`.

- `apps/game/src/play/PlayPage.tsx` -- nickname and temporary menu; `const skin = christmas` is the seam; renders `RunScreen`
- `apps/game/src/play/RunScreen.tsx` -- frame loop, keys, HUD, panels; ignores the events returned by `step` today
- `apps/game/src/play/rules.ts` -- `GameEvent` union (`fire`, `enemyHit`, `enemyDestroyed`, `lifeLost`, `levelCleared`, `levelStarted`, `runEnded`); do not change rules
- `apps/game/src/play/skins/{types,christmas,shapes}.ts` -- Skin seam, Christmas art, canvas helpers
- `apps/game/src/play/render.ts`, `render.test.ts` -- renderer; `fakeSkin` must satisfy `Skin`
- `apps/game/src/play/{results.ts,play.css,PlayPage.test.tsx}` -- sessionStorage pattern, styles, jsdom frame-loop helpers
- `apps/game/src/theme.css`, `strings.ts` -- theme variables, copy
- `e2e/play.spec.ts` -- Playwright flow at 1280×720
- Read-only model: `../forge-first-project-prototype/apps/game/src/play/{audio.ts,audio.test.ts,fakeAudio.ts}` (engine, tunes, effects, fake context) and `skins/{valentine,defender,shapes}.ts` (art)

## Tasks & Acceptance

**Execution:**
- `apps/game/src/play/audio/settings.ts` (+ test) -- `{muted, effects, music}` with load/save in `sessionStorage` key `holiday-invaders:audio`, safe defaults
- `apps/game/src/play/audio/engine.ts`, `sounds.ts`, `fakeAudio.ts` (+ tests) -- port the Web Audio engine: injectable context, `unlock`, `play(cue)`, `music(track|null)`, `apply(settings)`, `dispose`; separate effects and music gain channels; muted or off channel is silent at once; `sounds.ts` holds the `Track` type, the three tunes and the shared cue set; a `cueOf(GameEvent)` map
- `apps/game/src/play/skins/types.ts`, `christmas.ts`, `shapes.ts` -- Skin gains `id` and `sound: {music, cues}`; add helpers `line`, `heart`, `star`, `sky`; Christmas art unchanged (`K3.3`)
- `apps/game/src/play/skins/valentine.ts` -- Valentine skin as design row `K3.4`
- `apps/game/src/play/skins/defender.ts` -- Defender skin as design row `K3.5`; `skins/index.ts` lists the three; test that each supplies every Skin member and draws without error on a recording fake context
- `apps/game/src/strings.ts` -- holiday names, start labels, switch and HUD audio texts, key bar with M/S/N
- `apps/game/src/play/AudioControls.tsx`, `useGameAudio.ts` -- the hook owns engine and settings: unlock on keydown/pointerup, M/S/N handling, stop on hidden tab, dispose; `AudioSwitches` (three buttons "Sound on (M)"/"Muted (M)", "Effects …(S)", "Music …(N)") and the HUD audio-state button (mutes all, `tabIndex={-1}`); rows `K2.5`, `K3.2`
- `apps/game/src/play/PlayPage.tsx` -- nickname screen keeps `K1.1` and gets switches `K1.2` under Continue; menu: panel `K2.1`, holiday radio group `K2.2`, Start Level unchanged `K2.3`, Start button labelled by holiday `K2.4`, switches `K2.5`, key hint `K2.6`; menus play the chosen holiday's tune
- `apps/game/src/play/RunScreen.tsx` -- HUD names the holiday `K3.1` and shows audio state `K3.2` before Lives; key bar `K3.6`; play a cue per event so each sound has its existing visual `K3.7`; music on only while playing; pause panel `K4.1` and game-over panel `K5.1` keep texts, HUD stays visible, music silent
- `apps/game/src/play/play.css` -- radio rows, switch row, HUD button; menu fits 1280×720 without scrolling
- `apps/game/src/play/PlayPage.test.tsx`, `render.test.ts`, `e2e/play.spec.ts` -- cover the matrix rows; e2e picks a holiday, types m/s/n in the nickname, toggles M, and checks the menu fits the window

**Acceptance Criteria:**
- Given the temporary menu, when the Player picks a holiday and starts, then the Run shows that holiday's art and music with the same rules and points
- Given a new browser session, when the Player first presses a key or clicks, then sound effects and music are audible
- Given sound is on, when the Player presses M, then all audio stops and the HUD shows it muted, and M again restores it
- Given the nickname field has the focus, when the Player types m, s or n, then the letter is entered and no audio setting changes

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T8 |
| `K1.2` | T8 |
| `K2.1` | T8 |
| `K2.2` | T8 |
| `K2.3` | T8 |
| `K2.4` | T8 |
| `K2.5` | T7 |
| `K2.6` | T8 |
| `K3.1` | T9 |
| `K3.2` | T7 |
| `K3.3` | T3 |
| `K3.4` | T4 |
| `K3.5` | T5 |
| `K3.6` | T9 |
| `K3.7` | T9 |
| `K4.1` | T9 |
| `K5.1` | T9 |

## Spec Change Log

## Review Triage Log

### 2026-12-28 — Review pass
- verdicts: 29 findings — high 0, medium 9, low 17, false 2, maybe-false 1
- findings:
  - `[medium]` `[patch]` A completed Run plays the game-over jingle over the level-cleared one — `cueOf` now returns null for `runEnded` with cause `completed`; test added
  - `[low]` `[patch]` `lifeLost` and `runEnded` cues start together — game-over cue delayed 0.45 s (data only)
  - `[low]` `[reject]` Scheduled cues not cancelled on pause, Retry or Menu — a tail of about 1 s; needs a new effects gain lifecycle
  - `[low]` `[reject]` Menu tune under the device notice when the pointer media query changes without a resize — rare; needs another listener
  - `[low]` `[reject]` Context may be created on a non-activating key (Escape, shortcuts) — it is resumed by the next gesture; only a console warning
  - `[low]` `[reject]` A half-built context is not closed if `createGain` throws — no realistic way to reach it; needs new failure state
  - `[false]` `[reject]` A Web Audio error could stop the frame loop — every value passed to Web Audio is a fixed positive constant of `sounds.ts`/`engine.ts`, so no reachable call throws
  - `[medium]` `[patch]` No test that the Run plays the chosen holiday tune — unit test now pauses, resumes and checks the Defender note
  - `[medium]` `[patch]` Nothing checks sound in a real browser — e2e now expects the page AudioContext to be `running` after the first key press
  - `[low]` `[reject]` Audio state changes are not announced to screen readers — a live region adds surface; state is visible
  - `[low]` `[reject]` The HUD button mutes all from a partial state — that is what the spec requires, and S and N restore a channel
  - `[low]` `[reject]` Noise buffers are rebuilt per burst — at most about 19,000 samples, well under a frame
  - `[low]` `[reject]` (edge case) Same as the media-query finding above
  - `[low]` `[patch]` (edge case) `runEnded` overlaps `levelCleared`/`lifeLost` — covered by the two cue patches
  - `[maybe-false]` `[defer]` A WebKit `interrupted` context is not resumed — needs a Safari/WebKit run that interrupts audio
  - `[medium]` `[patch]` (verification gap) The tune loop is never checked past its first window — test advances time over two rounds
  - `[medium]` `[patch]` (verification gap) Source-to-channel routing not asserted — the fake records sources and the test follows each to its channel
  - `[medium]` `[patch]` (verification gap) Cue per event checked only for `fire` — test table pins all seven
  - `[low]` `[patch]` (verification gap) Sound keys with a holiday radio focused not asserted — e2e asserts both switches flip
  - `[low]` `[patch]` (verification gap) Cutting scheduled notes not asserted — test expects the old tune gain to be disconnected
  - `[low]` `[reject]` (intent audit) Holiday art in a Run is not pixel-tested — canvas art is checked by the skin draw tests and by screenshots
  - `[medium]` `[patch]` (intent audit) Run tune not asserted — same patch as above
  - `[false]` `[reject]` (intent audit) Same rules and points asserted only at the start — `rules.ts` is not changed by the diff
  - `[medium]` `[patch]` (intent audit) Audibility only checked against a fake — same e2e patch as above
  - `[low]` `[patch]` (intent audit) First key press unlock not asserted — same e2e patch (Enter unlocks, state is `running`)
  - `[low]` `[reject]` (intent audit) "Moderate" volume level not asserted — a taste constant, needs a listening check
  - `[low]` `[defer]` (design) `K2.5` "muted text size" names no token; code uses 14px — Design stage update needed
  - `[medium]` `[defer]` (design) `EXPERIENCE.md` has no S and N switches or their states — Design stage update needed
  - `[low]` `[reject]` (design) Pause has no volume sliders — out of this story: ADR7 and the decomposition give them to the Pause story (FF-22)

## Design Notes

Engine keeps the wanted track and reconciles it with settings and context on every call, so `music()` is safe to call each frame and a first gesture starts the tune already wanted. The `AudioContext` is created only inside a gesture handler.

## Implementation Notes

- Design Auditor checked: K1, K4, K5 — forge-first-project/apps/game/src/play/AudioControls.tsx@d3a260002027a19e26d4d7a9ecc6c72b67493e83, forge-first-project/apps/game/src/play/PlayPage.test.tsx@ebb0ba341cfcdc82c7697cd08f42eeec56a2c6d5, forge-first-project/apps/game/src/play/PlayPage.tsx@96f8b1952aa3420007f9f6e4f8f88ddc0ff9ac54, forge-first-project/apps/game/src/play/RunScreen.tsx@89981e9ce1135e8fe3254a56bd9a7435e345fb42, forge-first-project/apps/game/src/play/audio/engine.test.ts@27f4541607e2bf226ba2067e7cfd82489a17a6b0, forge-first-project/apps/game/src/play/audio/engine.ts@ffdaed852693acf912a82a4922b56a1ac47d9776, forge-first-project/apps/game/src/play/audio/fakeAudio.ts@b3a132d71f4e964d41495e7c3f5764ee65730fb8, forge-first-project/apps/game/src/play/audio/settings.test.ts@61dae8ef0bcf58e04096e97d886d5ce4f7f11ce9, forge-first-project/apps/game/src/play/audio/settings.ts@18224b3b67f9ef0838409dd4d3fd2f0780990c61, forge-first-project/apps/game/src/play/audio/sounds.ts@a32db9058c8c334ca62612cc2e0e636d5fdb5288, forge-first-project/apps/game/src/play/play.css@dfb6b402f2a0843f8602d80a4256bb8958a4dde0, forge-first-project/apps/game/src/play/render.test.ts@b7b0b522f87bc319e2f7a539aebe8deb1045292b, forge-first-project/apps/game/src/play/skins/christmas.ts@da10e2e7a0f74081ff88b3f1e3c4a5b55f77b880, forge-first-project/apps/game/src/play/skins/defender.ts@d947cdac85e5644b2c866738d6ed5fe23d374a2e, forge-first-project/apps/game/src/play/skins/index.ts@90fcb7bfe0212277358322cb437041f7b7094d52, forge-first-project/apps/game/src/play/skins/shapes.ts@0e98218312ec0e9b72ea2c0a2f82e848d5151ef5, forge-first-project/apps/game/src/play/skins/skins.test.ts@b03c5e84126fcef302954cc35f05e54d2b449898, forge-first-project/apps/game/src/play/skins/types.ts@ac9c961d3b282b864b0aaa51338f743ea301e4e2, forge-first-project/apps/game/src/play/skins/valentine.ts@2a3b27ac22013b3ff4392e67046c510d72dd6e28, forge-first-project/apps/game/src/play/useGameAudio.ts@c81bba0511bbc9ed5ee07765be4baf49f7d3076c, forge-first-project/apps/game/src/strings.ts@6197458461abb0f610467a17396fd1e50e9ae5e1, forge-first-project/e2e/play.spec.ts@349317e9e7b22458bb17b08e286a23b972503ee1, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@f0baab3c445cbe2a5bbac5986131806ba3dd3b3d (bmad-build-auto, run 2026-12-28T10:40)

## Verification

Run in `sources/forge-first-project`:

**Commands:**
- `npm test` -- expected: all pass
- `npm run build` -- expected: typecheck and build succeed
- `npm run test:e2e` -- expected: all pass

## Auto Run Result

Status: done

Three holidays can be picked in the temporary menu; synthesized effects and a tune per holiday play on separate channels, with M, S and N and a visible mute state. Rules are unchanged.

Files changed (in `sources/forge-first-project`):
- `apps/game/src/play/AudioControls.tsx` -- switch row and HUD audio button
- `apps/game/src/play/PlayPage.test.tsx` -- entry, menu and sound tests
- `apps/game/src/play/PlayPage.tsx` -- holiday choice, switches, menu tune
- `apps/game/src/play/RunScreen.tsx` -- cues, music while playing, HUD audio state
- `apps/game/src/play/audio/engine.test.ts` -- engine and cue tests
- `apps/game/src/play/audio/engine.ts` -- Web Audio engine with two channels
- `apps/game/src/play/audio/fakeAudio.ts` -- test stand-in for AudioContext
- `apps/game/src/play/audio/settings.test.ts` -- settings tests
- `apps/game/src/play/audio/settings.ts` -- session-kept audio settings
- `apps/game/src/play/audio/sounds.ts` -- tunes, cues and event-to-cue map
- `apps/game/src/play/play.css` -- radio rows, switches, HUD button
- `apps/game/src/play/render.test.ts` -- fake skin gains new members
- `apps/game/src/play/skins/christmas.ts` -- adds id and sound
- `apps/game/src/play/skins/defender.ts` -- Defender skin
- `apps/game/src/play/skins/index.ts` -- the three skins
- `apps/game/src/play/skins/shapes.ts` -- new canvas helpers
- `apps/game/src/play/skins/skins.test.ts` -- skin tests
- `apps/game/src/play/skins/types.ts` -- Skin gains id and sound
- `apps/game/src/play/skins/valentine.ts` -- Valentine skin
- `apps/game/src/play/useGameAudio.ts` -- audio settings, engine, unlock and M/S/N keys
- `apps/game/src/strings.ts` -- holiday and audio texts
- `e2e/play.spec.ts` -- holiday, mute and nickname e2e

Review: 29 findings. Patched entries: 6 medium, 3 low (see the triage log). Deferred: 3 (two design-file updates below, and the WebKit interrupted context, unverified).
Design stage update needed (deferred): the `K2.5` text size; the S and N switches in `EXPERIENCE.md`.
Rejected findings and their reasons are the `[reject]` rows of the triage log.

Follow-up review recommended: true. Six medium patches were applied; the specific unverified risk is that nobody has listened to the tunes and cues (balance and loudness), and only Chrome was tried.

Verification:
- `npm test`: 417 passed, 19 files.
- `npm run build`: typecheck and build succeed.
- `npm run test:e2e`: 5 passed.
- Built-in browser, temporary database, port 3557: nickname "msn" typed with sound switches unchanged; menu fits 1280×720; Valentine and Defender Runs show their art and names; M shows "Muted" and M again "Sound on" (on the pause screen). The pane was hidden, so no frames advanced there; movement and game over are covered by e2e.

Residual risks: sound not judged by ear; Firefox, Safari and Edge untested; the holiday choice resets to Christmas on reload.
