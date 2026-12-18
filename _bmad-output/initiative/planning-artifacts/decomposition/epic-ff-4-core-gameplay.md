---
id: "ff-4-core-gameplay"
title: "Fixed-shooter gameplay"
kind: epic
type: "Epic"
status: published
parent_kind: "initiative"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
tracker_id: "FF-4"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-4"
created_at: "2026-12-18T10:05:07Z"
last_updated: "2026-12-18T10:29:09Z"
last_synced: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "initiative-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
---

# Fixed-shooter gameplay

## Executive Summary

This Epic PRD delivers the classic fixed-shooter game loop of Vention Holiday Invaders, the same in every Holiday Mode: the Player controls the Hero with the keyboard, fires upward at a descending Formation, hides behind Cover Shields, shoots Bonus Targets, collects Power-ups, and earns a Run Score until the Run ends. It owns the Game screen with its HUD and Pause overlay, the end screens, and the unsupported device / viewport notice. It carves parent PRD §4.3 Core Gameplay (FR-8 … FR-12) and §4.5 Scoring, Lives & Power-ups (FR-17 … FR-19) of the Initiative FF-1. Release 1 is a local-only MVP played on one demo machine (D-24).

## Scope

### In Scope

1. Game screen, HUD and keyboard control (FR-8; HUD shows Holiday Mode, Level, Run Score, Lives, active Power-ups) — [EXPERIENCE.md § Game screen HUD](../design/EXPERIENCE.md#game-screen-hud), [§ Controls map (gameplay)](../design/EXPERIENCE.md#controls-map-gameplay), [§ Component Patterns (HUD, Playfield, "How to play" overlay)](../design/EXPERIENCE.md#component-patterns), [PRD FR-8](../prd-FF-1/prd.md#fr-8-hero-control)

- Game screen with the playfield and the HUD; the HUD always shows Mode, Level, Run Score and Lives, shows active timed Power-ups with their countdown, shows an "Offline" indicator while offline and the mute state, updates in the same frame as the event, and never covers the Hero line.
- Keyboard control: Left/A and Right/D move the Hero, Space fires (hold = auto-fire at the capped rate, 1–2 Hero Projectiles in flight), P or Esc pauses and resumes, M mutes and unmutes; no rebinding, mouse or gamepad.
- The Hero is clamped to the playfield horizontally; a key press is applied on the next rendered frame.
- "How to play" overlay on the first Run of each Holiday Mode per browser session (controls, Power-ups, Checkpoint rule), dismissed with Enter/Space/Esc; the gameplay canvas is labelled "game area" for screen readers.
- Life-loss feedback: Hero hit animation and SFX, Lives counter decrements with emphasis, the Hero blinks during about 2 s of invulnerability, with no screen-wide flash.

2. Formation, Cover Shields and Bonus Targets (FR-9, FR-10, FR-11) — [EXPERIENCE.md § Component Patterns (Playfield, Floating label)](../design/EXPERIENCE.md#component-patterns), [§ Gameplay moments](../design/EXPERIENCE.md#gameplay-moments), [PRD §4.3](../prd-FF-1/prd.md#43-core-gameplay)

- Formation moves horizontally as a unit, steps down one row at each playfield edge, and fires Projectiles downward at intervals; an Enemy Projectile hitting the Hero costs one Life.
- An Enemy reaching the Hero's line ends the Run immediately (Game Over, cause "The invaders landed"), regardless of remaining Lives; a Level is cleared when all Enemies in its Formation are destroyed.
- 4 fresh Cover Shields at the start of every Level, eroded progressively by Projectiles from either side and by Enemies that touch them.
- Bonus Target crosses the top of the screen once at random intervals in non-Boss Levels; destroying it awards bonus points shown as a floating label at its position.

3. Pause, Quit and abandoned Runs (FR-12) — [EXPERIENCE.md § Pause, tab-away, countdown](../design/EXPERIENCE.md#pause-tab-away-countdown), [§ Component Patterns (Pause overlay, Confirm dialog)](../design/EXPERIENCE.md#component-patterns), [§ State Patterns (Game screen, End screen)](../design/EXPERIENCE.md#state-patterns), [PRD FR-12](../prd-FF-1/prd.md#fr-12-pause-quit-and-abandoned-runs)

- Pause overlay (P/Esc) freezes gameplay, timers, Power-up countdowns and invulnerability, and offers Resume (initial focus), Quit, mute, music and SFX volume, and the controls legend.
- Auto-pause on tab blur or on a viewport below the minimum mid-Run, with the hint "Paused while you were away — press P or Esc to resume."; only P, Esc, or Enter/Space on Resume resume; every resume runs a 3-2-1 countdown.
- Quit asks "Quit and submit your Run Score?", then ends the Run on the "Game Over" end screen with cause "You quit" and submits the Run Score; Checkpoint and Banked Score keep their values.
- A failed final submission is retried by the client while the game stays open and the Run ID is valid, with no local storage of the pending submission; leaving the page with a pending save triggers the browser leave warning.
- A Run interrupted mid-play (tab closed, page reloaded, connection lost, or a failed submission whose Run ID expires) is closed as abandoned silently, with no end screen; its later points are not counted. While offline mid-Run, play continues.

4. Scoring, Lives and end screens (FR-17, FR-18; end screens include Retry, Mode Select, Leaderboard and, in Release 1, Log out) — [EXPERIENCE.md § End screen summary](../design/EXPERIENCE.md#end-screen-summary), [§ Gameplay moments](../design/EXPERIENCE.md#gameplay-moments), [§ Component Patterns (End screen)](../design/EXPERIENCE.md#component-patterns), [PRD §4.5](../prd-FF-1/prd.md#45-scoring-lives--power-ups)

- Run Score accumulates from a data-defined point table that is the same across Holiday Modes: fixed points per Enemy type (tougher types worth more) and bonuses for Bonus Targets, Boss defeats and Level clears.
- Each Run starts with 3 Lives; a hit by an Enemy Projectile or a Boss attack costs one Life; an extra Life every 10,000 points ("+1 Life", or "Lives full" at the cap of 5), with no Life for milestones already passed by the starting Run Score of a Continued Run.
- Game Over on losing the last Life (cause "Out of Lives") or when an Enemy reaches the Hero's line; at Run end (Game Over, Quit, or clearing the Last Available Level) the Run Score is submitted.
- End screens (Game Over, "More levels coming soon", "Mode complete") show the title, cause, Run Score, Best Score (with "New Best!" flag) and Level reached, and the save state: "Saving score…", "Saved", retrying, rejected ("Score could not be verified…"), or "Lost" when the Run ID expired.
- End-screen actions: Retry (initial focus; Continue when Continue is available, Start from Level 1 otherwise; busy while requesting a Run ID), Mode Select, Leaderboard (this mode preselected), and Log out in Release 1. Actions stay usable while saving.
- Each end screen shows "Rank in <mode>", the Player's per-mode rank after the save; an unverified Player sees "Verify your email to get ranked", and the field is hidden when the rank has not loaded. The rank value comes from `ff-7-leaderboard`.


5. Power-ups (FR-19) — [EXPERIENCE.md § Game screen HUD](../design/EXPERIENCE.md#game-screen-hud), [§ Component Patterns (Playfield, Floating label)](../design/EXPERIENCE.md#component-patterns), [PRD FR-19](../prd-FF-1/prd.md#fr-19-power-ups)

- Release 1 set: three timed Power-ups (rapid fire, spread shot, temporary shield) and one instant Power-up (extra Life, subject to the Lives cap).
- Destroyed Enemies drop Power-ups with a data-defined probability; they drift down, are collected by touching them with the Hero, and are lost when they leave the screen.
- Spread shot needs no new key: Space fires the active mode's spread-shot weapon while it is active; the HUD shows each active timed Power-up with its time remaining; a floating label names the collected Power-up.

6. Unsupported device and viewport notice (NFR-COMP-2) — [EXPERIENCE.md § Responsive & Platform](../design/EXPERIENCE.md#responsive--platform), [§ Surfaces (15)](../design/EXPERIENCE.md#surfaces), [PRD NFR-COMP-2](../prd-FF-1/prd.md#54-compatibility--platform)

- Notice "Desktop browser required (min 1280×720)" at any URL on a phone or tablet (primary input coarse with no hover), with no login and no gameplay; touch capability alone never triggers it.
- On a desktop viewport below 1280×720 the same notice replaces the screen; resizing above the minimum restores it without reload; mid-Run the game auto-pauses under the notice.
- At or above 1280×720 the playfield scales to fit with its aspect ratio kept, leaving the remaining space empty. The notice is a public route that needs no session.

### User Value

- Players get a quick, familiar arcade session in the desktop browser during a break, with keyboard-only controls that respond on the next frame.
- Players feel progress within a Run as Formations clear, Power-ups help and extra Lives arrive, and they see their Run Score, Best Score and Level reached when the Run ends.
- Players can pause, step away and quit safely, knowing their Run Score is submitted and retried while the tab stays open.
- Players on unsupported devices or small windows are told clearly what the game needs instead of getting a broken screen.

## Dependencies

- Depends on [FF-3](https://forge-first-project.youtrack.cloud/issue/FF-3): the authenticated session (FR-5) — only authenticated Players can reach gameplay, and the end screens' Release 1 Log out uses its logout.
- Produces for [FF-5](https://forge-first-project.youtrack.cloud/issue/FF-5): Run events (Level clear, Boss defeat, Run end) and the Run Score.
- Produces for [FF-6](https://forge-first-project.youtrack.cloud/issue/FF-6): the playfield into which each Holiday Mode's Skin is drawn.

## Out Of Scope

- Per-mode art, audio and Boss designs — owned by `ff-6-holiday-skins`.
- Level content, difficulty data, Boss Levels, Checkpoints, Banked Score, Mode Select and server-side Run validation — owned by `ff-5-campaign-progress`.
- The Leaderboard — owned by `ff-7-leaderboard`; the end screens only link to it.
- Mouse, gamepad and touch input — Release 1 gameplay is keyboard-only (FR-8, §7).

## User Journeys

**UJ-1. Olga signs up with Google and starts her first Christmas Run.**
At the demo machine, Olga arrives at the **Mode Select** screen. She picks Christmas / New Year and plays Level 1 as Santa in his sleigh, shooting party poppers at devils.
- **Climax:** the first Formation clears and "Level 2" appears with her score.
- **Resolution:** she loses all three Lives on Level 4. The Game Over screen shows her Run Score and her new Best Score.

*Applicability note:* Applies to the first Run from its start through the Game Over end screen (gameplay, Lives, Run Score and the end screen). Sign-up, Google login and onboarding belong to `ff-3-player-accounts`; Mode Select belongs to `ff-5-campaign-progress`; the Leaderboard listing belongs to `ff-7-leaderboard`.

## Rule Blocks

- None.

## Functional Requirements

### Parent PRD FRs

#### FR-8: Hero control
A Player controls the Hero with the keyboard.

**Acceptance criteria:**
- Left/Right arrows and A/D move the Hero. Space fires. P or Esc pauses. [ASSUMPTION: key map, with no mouse or gamepad in Release 1.]
- The Hero cannot leave the playfield horizontally.
- The fire rate is capped. Hero Projectiles already on screen limit further shots unless a Power-up changes this. [ASSUMPTION: one or two Hero Projectiles in flight.]

#### FR-9: Formation behavior
The Enemy Formation follows genre-standard movement and attack rules.

**Acceptance criteria:**
- The Formation moves horizontally as a unit, and steps down one row each time it touches a playfield edge.
- Enemies fire Projectiles downward at intervals. An Enemy Projectile that hits the Hero costs one Life.
- If any Enemy reaches the Hero's line, the Run ends immediately (Game Over), regardless of remaining Lives.
- A Level is cleared when all Enemies in its Formation are destroyed.

#### FR-10: Cover Shields
Destructible Cover Shields stand between the Hero and the Formation or Boss, in every Level including Boss Levels (D-21).

**Acceptance criteria:**
- Each Level starts with fresh Cover Shields. [ASSUMPTION: 4 shields; reset every Level.]
- Projectiles from either side, and Enemies that touch a Cover Shield, erode Cover Shields progressively until they are gone.

#### FR-11: Bonus Targets
A Bonus Target occasionally crosses the top of the screen in non-Boss Levels.

**Acceptance criteria:**
- A Bonus Target appears at random intervals in non-Boss Levels and crosses the screen once. Boss Levels have no Bonus Targets (D-21).
- Destroying it awards bonus points (FR-17), shown at its position.

#### FR-12: Pause, Quit and abandoned Runs
A Player can pause and leave a Run. A Run left without Quit is closed safely.

**Acceptance criteria:**
- Pause freezes all gameplay and timers, and offers Resume and Quit.
- The game pauses automatically when the browser tab loses focus. [ASSUMPTION.]
- Quit ends the Run and submits its Run Score (FR-17). The Checkpoint and Banked Score keep their values.
- A Run that reached an end state (Game Over, Quit, or clearing the Last Available Level) but whose final submission failed is retried by the client while the game stays open and the Run ID is valid (NFR-REL-1). The pending submission is not stored across a page reload. [ASSUMPTION: no local storage, which keeps the strictly-necessary storage rule.]
- A Run interrupted mid-play (tab closed, connection lost, or a failed submission whose Run ID expires) is closed as abandoned. Checkpoint and Banked Score changes already saved at Boss defeats stand, but the Run's later points are not counted.

#### FR-17: Scoring
The Run Score accumulates according to a defined point table.

**Acceptance criteria:**
- Each Enemy type has a fixed point value, and tougher types are worth more.
- Bonus Targets, Boss defeats and Level clears award bonuses. A Boss bonus exceeds any single Level-clear bonus.
- Point values are defined in data and are the same across Holiday Modes, so per-mode Leaderboards are comparable. [ASSUMPTION.]
- At the end of a Run (Game Over, Quit, or clearing the Last Available Level), the Run Score is submitted and validated. If it exceeds the Player's Best Score for that mode, the Best Score is updated.

#### FR-18: Lives and end screens
Each Run starts with 3 Lives.

**Acceptance criteria:**
- Being hit by an Enemy Projectile or a Boss attack costs one Life. The Hero respawns after a short invulnerability period. [ASSUMPTION: about 2 s.]
- An extra Life is awarded each time the Run Score crosses a milestone. [ASSUMPTION: every 10,000 points.] Milestones already passed by the Banked Score at Continue don't award Lives. Lives are capped. [ASSUMPTION: max 5.]
- Losing the last Life, or an Enemy reaching the Hero's line (FR-9), triggers Game Over.
- Every end screen (Game Over, "More levels coming soon", "Mode complete") shows the Run Score, the Best Score and the Level reached. It offers **Retry**, Mode Select and Leaderboard. Retry is Continue when Continue is available, and Start from Level 1 otherwise.

#### FR-19: Power-ups
Destroyed Enemies occasionally drop Power-ups that the Hero collects by touching them.

**Acceptance criteria:**
- The Release 1 set is three timed Power-ups (rapid fire, spread shot, temporary shield) and one instant Power-up (extra Life, subject to the cap).
- Each Power-up is drawn in the active mode's Skin. Spread shot fires the mode's spread-shot weapon (§4.2). The HUD shows active timed Power-ups with time remaining.
- A Power-up not collected before it leaves the screen is lost.
- Drop probability is defined in data. [ASSUMPTION: low single-digit percent per Enemy.]

### Epic-specific FRs

- None.

## Non-Functional Requirements

Canonical NFR definitions live in the parent PRD § Non-Functional Requirements. This epic applies the following NFRs:

| NFR | Epic-specific applicability |
|---|---|
| NFR-PERF-1 | The Game screen renders gameplay at a steady 60 FPS on the reference mid-range laptop; the target includes Boss Levels with heavy effects drawn into this playfield. |
| NFR-PERF-2 | Every Hero movement and shot key press is applied on the next rendered frame, measured with the in-game input-to-frame timestamp log. |
| NFR-REL-1 | The client retries a failed final Run submission while the game stays open and the Run ID is valid (FR-12); the saves that the retried submission produces belong to `ff-5-campaign-progress`. |
| NFR-PRIV-3 | Any gameplay events this Epic emits go only to the product's own servers as first-party events, with no third-party analytics SDKs or trackers on the Game screen. |
| NFR-COMP-1 | The Game screen, end screens and notice work on the supported browser matrix; the unsupported-browser banner on the Login page and Mode Select is not part of this Epic. |
| NFR-COMP-2 | This Epic owns the 1280×720 minimum viewport, the aspect-ratio-kept playfield scaling, and the mobile/tablet notice. |
| NFR-A11Y-1 | Applies to the Pause overlay and end screens (keyboard-operable, WCAG 2.1 AA contrast) and to gameplay's mute control and separate music and SFX volume controls; Login page and other menus belong to their own Epics. |
| NFR-A11Y-2 | Gameplay moments owned here (life loss with no screen flash, Power-up and Bonus Target feedback) never flash full-screen faster than 3 times per second; the Skins' fireworks and laser effects fall under the same rule in `ff-6-holiday-skins`. |
| NFR-EVO-3 | All HUD, Pause overlay, "How to play", end-screen and notice text is English in Release 1 and externalized for later localization. |
