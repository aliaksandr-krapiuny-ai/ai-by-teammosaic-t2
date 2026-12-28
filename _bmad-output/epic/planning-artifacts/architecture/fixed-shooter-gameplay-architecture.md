---
date: 2026-12-28
author: Kiryl.Hlazkou
status: completed
# draft     — one or more ADRs are still open
# completed — all ADRs are decided and the document is finalized
inputDocuments:
  - _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md
  - _bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md
  - _bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md
  - _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
  - _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-5-campaign-progress.md
  - _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-6-holiday-skins.md
  - _bmad-output/initiative/planning-artifacts/decomposition/epic-ff-7-leaderboard.md
  - "_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md (FF-3; branch epic/ff-3-player-accounts-login-privacy)"
  - sources/forge-first-project (main; Accounts and login built)
  - "sources/forge-first-project-prototype/apps/game/src/play/ (branch prototype/game; throwaway prototype, model for game feel)"
---

# Epic Architecture: Fixed-shooter gameplay

## Summary

FF-4 builds the game loop that is the same in every Holiday Mode: Hero control, Formation, Cover Shields, Bonus Targets, Power-ups, scoring, Lives, HUD, Pause, end screens and the unsupported-device notice. It also sets the seams that FF-5 (Levels, Bosses, Mode Select, Run validation), FF-6 (Skins, art and audio) and FF-7 (Leaderboard) plug into.

The initiative architecture already fixes TypeScript, React for menus and overlays, game data in `packages/game-data` and one monorepo. FF-3 fixes the API, sessions, access control and test tools. The unsupported-device notice already exists in the game app (`device/DeviceGate`).

A throwaway prototype of the game exists and its game feel is liked. It draws on a plain 2D canvas, not on Phaser 3 as initiative ADR2 says.

---

## ADR1: Rendering technology for gameplay

Initiative ADR2 chose Phaser 3 for gameplay. The prototype, which is the model for game feel, uses the browser's Canvas 2D with shapes drawn in code, and no game library. The choice shapes all FF-4 and FF-6 work. Dropping Phaser 3 changes an initiative decision.

**Status:** decided

### Decision

Plain Canvas 2D: the team's own small frame loop and drawing code, no game library. This replaces Phaser 3 of initiative ADR2 for gameplay; React for menus and overlays stays.

### Rationale

The prototype proves the liked game feel on Canvas 2D, it is the fastest path to a working game and adds no dependency. Initiative ADR2 and ADR8 need an update, and 60 FPS with real art is checked early in FF-6 (NFR-PERF-1).

## ADR2: What happens to the prototype code

The prototype holds about 2,700 changed lines: rules in one 640-line file, a page component, skins, audio and tests. Its branch is older than `main` (it predates the legal pages and Account menu), opens without login and keeps a nickname and results in the browser.

**Status:** decided

### Decision

The prototype is ported into new modules on `main`, one at a time with tests, keeping its rules, numbers and drawing where they fit. The prototype branch stays a reference and is never merged.

### Rationale

Keeps the game feel without bringing in the older branch state, and gives FF-5 to FF-7 clean seams.

## ADR3: Boundary between game rules, drawing and React

Where the game state lives, how time advances, and how the HUD, Pause overlay and end screens (which must be accessible HTML, NFR-A11Y-1) learn what happens. FF-5 and FF-6 attach here.

**Status:** decided

### Decision

A pure rules core advances in fixed steps of 1/60 s from an input snapshot, has no DOM, timers or network, takes its random source as a parameter and reports events. The renderer only reads the state; React shows the HUD and overlays from a snapshot that changes only when a value changes.

### Rationale

Testable without a browser, the same at any refresh rate, and FF-5 and FF-6 attach without editing the rules.

## ADR4: Shape of the gameplay data

Levels, difficulty, scoring, Power-up and Boss parameters must be data that both client and API read (NFR-MNT-1, initiative ADR7). FF-5 computes the maximum points and minimum time of each Level from it (FR-24). The prototype computes formations, Enemy types and Bosses with code rules. FF-4 owns the point table and mechanics; FF-5 owns Level content and the difficulty curve.

**Status:** decided

### Decision

JSON catalogs (formations, shield layouts, Enemy types, Power-ups including the strong weapon, scoring) plus one explicit entry for each of Levels 1–30, checked by schemas, in `packages/game-data`. Bonus Levels are a Level type in that data.

### Rationale

A Level changes without code, and the maximum points per Level for FR-24 follow directly from the data.

## ADR5: Run contract with FF-5, FF-7 and FF-3

FF-4 comes before FF-5, but Runs need a start (Run ID, start Level, starting score), Boss-defeat and final submissions, a save state with retry on the end screen, Best Score and rank. FF-3 ADR4 also expects FF-4 to report an active Run so that the idle logout does not end it; that reporting does not exist in the code yet.

**Status:** decided

### Decision

The game talks to one Run service interface (start Run, report events, submit result, read Best Score), with its types in `packages/shared`. FF-4 delivers a stand-in keyed by the nickname that keeps results for the open browser tab; FF-5 replaces it with the server one. Rank stays hidden until FF-7. The active-Run activity report of FF-3 ADR4 is added when Accounts are connected to the game.

### Rationale

FF-4 is playable alone and no server work is done twice. With entry by nickname there is no session to keep alive.

## ADR6: Skin seam between FF-4 and FF-6

FF-4 draws the playfield; FF-6 delivers per-mode art and audio packs, loading screen and provenance records. A new Holiday Mode must need no core change (NFR-MNT-2). The question is what a Skin is in code and what FF-4 ships before FF-6.

**Status:** decided

### Decision

A Skin interface supplies the look of each game object, its sounds and music, and its names and texts, and allows asynchronous asset loading. FF-4 ships simple code-drawn Skins for all three modes, taken from the prototype; FF-6 implements the same interface with real assets.

### Rationale

All three modes are visible early, and FF-6 changes no rules (NFR-MNT-2).

## ADR7: Ownership of audio and its settings

FF-4 needs sound cues, mute and volume controls (FR-12, NFR-A11Y-1); music and SFX assets belong to FF-6. The prototype synthesizes everything with Web Audio and remembers its two switches in `localStorage`. EXPERIENCE.md keeps audio settings for the browser session only (FR-23).

**Status:** decided

### Decision

FF-4 builds a small audio engine with cue names and separate music and SFX channels; sounds are synthesized as in the prototype and come from the Skin. Sound and music are on by default. Keys: M mutes and unmutes all, S toggles effects, N toggles music; none of them act while a text field has the focus. Volume sliders in Pause come later. Settings are kept in `sessionStorage`. After a Run, M no longer returns to the menu: the end screen's Menu action does (focusable button, or Esc).

### Rationale

Sound works already in FF-4, one key has one meaning everywhere, and the settings follow the session-only rule on a shared machine.

## ADR8: Testing the game

FF-3 set Vitest and Playwright. A canvas game has no page elements to assert on, and NFR-PERF-1 and NFR-PERF-2 need measurements.

**Status:** decided

### Decision

Vitest covers the rules core with a seeded random source; a few Playwright tests cover start, pause, quit and Game Over through a hook that exists only in test and development builds. A flag switches on an in-game frame and input timing log for the performance checks.

### Rationale

Fast and stable, covers most rules and does not break when a Skin changes.

---

## Product decisions

Given by the user on 2026-12-28.

1. **Entry:** by nickname only for now; no login is needed to play, and Accounts are connected to the game later. This deviates from the PRD and the FF-4 ticket, which depend on the FF-3 authenticated session (FR-5). Until then the game is a public route, the nickname stands in for the Display Name, results are kept for the open browser tab, and the end screens have no Log out.
2. **Prototype extras:** all are kept (strong timed weapon, holiday shouts, screen shake, zig-zag and diving Enemies, bonus Levels 5, 15 and 25, varied Cover Shield layouts) and must be added to the requirements.
3. **Audio keys:** as in ADR7.
4. **Mode and Level choice:** FF-4 has a temporary menu to pick the Holiday Mode and start Level, replaced by FF-5's Mode Select.

The FF-4 Epic PRD items that the prototype lacks (3-2-1 countdown, Quit confirmation, "How to play" overlay) are still built as written.

## Requirement changes to sync

- FR-5 and the FF-4 dependency on FF-3: play by nickname without login until Accounts are connected; no Log out on end screens until then.
- FR-19: add the strong timed weapon; add holiday shouts and screen shake (screen shake is toned down for `prefers-reduced-motion`).
- FR-9: add zig-zag and diving Enemies; a diver that hits the Hero costs a Life.
- FR-10 and FR-13: add bonus Levels 5, 15 and 25 (timed, no enemy fire, no Cover Shields), which changes the count of standard Levels; Cover Shield layouts and their number (3–5) vary instead of always 4.
- FR-12, NFR-A11Y-1 and EXPERIENCE.md controls: add keys S and N beside M; volume sliders in Pause come later.
- Epic PRD and FF-5: temporary mode and Level menu in FF-4.
- Initiative architecture ADR2 and ADR8: Canvas 2D instead of Phaser 3.
