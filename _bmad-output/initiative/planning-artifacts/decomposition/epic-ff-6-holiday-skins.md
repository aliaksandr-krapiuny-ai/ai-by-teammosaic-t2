---
id: "ff-6-holiday-skins"
title: "Three Holiday Mode Skins and content"
kind: epic
type: "Epic"
status: published
parent_kind: "initiative"
parent_tracker_id: "FF-1"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-1"
tracker_id: "FF-6"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-6"
created_at: "2026-12-18T10:05:07Z"
last_updated: "2026-12-18T10:29:09Z"
last_synced: "2026-12-18T10:29:09Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/prd-FF-1/prd.md"
    kind: "initiative-prd"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
---

# Three Holiday Mode Skins and content

## Executive Summary

Each Holiday Mode of Vention Holiday Invaders is fully presented in its own Skin, with a festive, light-hearted, classic-arcade feel (parent PRD §1, §4.2). This Epic PRD owns FR-7: the complete Skins of the three Holiday Modes — Christmas / New Year, Saint Valentine's Day and Defender of the Fatherland Day — for the Available Levels of Release 1 (Levels 1–30), the on-demand loading of each mode's assets (the "Skin loading" surface), and the provenance record every asset needs (NFR-LEG-1). The outcome is three visually and audibly distinct modes that the product owner signs off before they ship (D-22) and that Release 1 players at the demo machine can play.

## Scope

### In Scope

1. Christmas / New Year Skin — evidence: [PRD §4.2 table and FR-7](../prd-FF-1/prd.md); [EXPERIENCE.md § Component Patterns (Playfield)](../design/EXPERIENCE.md)

- Hero: Santa Claus in his sleigh.
- Base shot: party poppers; spread-shot weapon: fireworks (fired by the spread-shot Power-up).
- Enemies: devils (cartoon-style, NFR-LEG-2), in at least 4 Enemy types.
- 1 Bonus Target.
- 4 Power-up sprites (rapid fire, spread shot, temporary shield, extra Life).
- 3 visually distinct Bosses, one for each Boss Level among Levels 1–30.
- 3 backgrounds, one per block of 10 Levels.
- 2 music tracks (gameplay and Boss) and a full SFX set.
- Cover Shields and HUD accents drawn in this mode's Skin.

2. Saint Valentine's Day Skin — evidence: [PRD §4.2 table and FR-7](../prd-FF-1/prd.md); [EXPERIENCE.md § Component Patterns (Playfield)](../design/EXPERIENCE.md)

- Hero: Saint Valentine.
- Base shot: hearts; spread-shot weapon: heart volley [ASSUMPTION in the parent PRD: FF-1 names one weapon].
- Enemies: bonfires (cartoon-style, NFR-LEG-2), in at least 4 Enemy types.
- 1 Bonus Target.
- 4 Power-up sprites (rapid fire, spread shot, temporary shield, extra Life).
- 3 visually distinct Bosses, one for each Boss Level among Levels 1–30.
- 3 backgrounds, one per block of 10 Levels.
- 2 music tracks (gameplay and Boss) and a full SFX set.
- Cover Shields and HUD accents drawn in this mode's Skin.

3. Defender of the Fatherland Day Skin — evidence: [PRD §4.2 table and FR-7](../prd-FF-1/prd.md); [EXPERIENCE.md § Component Patterns (Playfield)](../design/EXPERIENCE.md)

- Hero: a starship with a red star on its hull.
- Base shot: missiles; spread-shot weapon: lasers.
- Enemies: enemy starships, in at least 4 Enemy types.
- 1 Bonus Target.
- 4 Power-up sprites (rapid fire, spread shot, temporary shield, extra Life).
- 3 visually distinct Bosses, one for each Boss Level among Levels 1–30.
- 3 backgrounds, one per block of 10 Levels.
- 2 music tracks (gameplay and Boss) and a full SFX set.
- Cover Shields and HUD accents drawn in this mode's Skin.

4. Skin loading and per-mode asset packs — evidence: [EXPERIENCE.md § Information Architecture (surface 18 "Skin loading"), § Component Patterns (Skin loading), § State Patterns](../design/EXPERIENCE.md); [PRD NFR-PERF-3](../prd-FF-1/prd.md)

- Each Holiday Mode's Skin assets form a separate per-mode pack, loaded on demand when the mode is first chosen, so no asset from another mode appears in a Run (FR-7).
- Full-screen Skin loading surface: mode name plus a progress indicator, reached from a choice in the Mode-entry chooser or from end-screen Retry.
- Shown only on the first choice of a mode per browser session; the Skin is cached for the rest of the browser session.
- Loads within 5 s (NFR-PERF-3).
- Error state: "Couldn't load assets." with "Retry" and "Back to Mode Select".

5. Asset provenance records — evidence: [PRD NFR-LEG-1, FR-7, D-13, D-22, D-26](../prd-FF-1/prd.md)

- Every Release 1 asset (art and audio, all three Skins) has a provenance record: generating tool and model, prompt or source, the tool's license and commercial-use terms, any human edits, and the reviewer's approval.
- All characters, art, music and SFX are original to this project: no third-party IP and no copied sprites, sounds or names from existing games.
- The product owner signs off each mode's Skin against the look-and-feel direction (festive, light-hearted, recognizably classic fixed-shooter) before the mode ships (D-22); this sign-off is also a Release 1 exit criterion (§9.1).
- The dev team performs the licensing and cultural-sensitivity reviews and approves each provenance record (PRD D-33).

### User Value

- Players experience each Holiday Mode as its own festive campaign, with a recognizable Hero, Weapons, Enemies and Bosses, which gives a reason to play and master all three modes.
- Players see a clear loading indicator, and a way to retry or go back, when a mode's Skin loads for the first time in a browser session.
- The product owner can review and sign off each mode's look-and-feel, and can trace the origin and license terms of every asset.

## Dependencies

- Depends on [FF-4](https://forge-first-project.youtrack.cloud/issue/FF-4): the playfield and HUD that each Skin is drawn into (Hero, Projectiles, Formation, Cover Shields, Bonus Target, Power-ups, HUD).
- Consumes from [FF-5](https://forge-first-project.youtrack.cloud/issue/FF-5): which Levels are Boss Levels, so that each mode has 3 Bosses for Levels 1–30 and one background per block of 10 Levels.

## Out Of Scope

- Gameplay mechanics (Hero control, Formation behavior, Cover Shield erosion, Bonus Target and Power-up behavior) — owned by `ff-4-core-gameplay`.
- Level data, difficulty curve and Boss parameters (health, attack patterns as data) — owned by `ff-5-campaign-progress`.
- Legal confirmation that AI-assisted assets meet "original to this project" and the cultural-sensitivity review of the three Skins — Public Release gates (NFR-LEG-3, D-26, OQ-16).
- Content for Levels 31–100 (7 further Bosses per mode and their backgrounds) — later Release Phases (§9.2, §9.3).
- An item-level visual direction document (optional `DESIGN.md` for look-and-feel, palette, audio mood and final asset inventory) — not written; EXPERIENCE.md leaves visual identity to it.

## Open Questions

### Q1: Which AI tools are approved for commercial-use assets?

**Status:** open
**Resolver:** product owner
**Deadline:** before the Public Release

Parent OQ-16 now asks only which AI tools are approved for commercial-use assets; the dev team performs the licensing and cultural-sensitivity reviews (PRD D-33). It blocks the Public Release, not Release 1 or decomposition. Provenance records are still required for every asset in Release 1 (NFR-LEG-1, D-26), so each record captures the tool, its license and commercial-use terms, and the dev team's approval.

#### Options

- **Option A: Approve the tools before asset production** - every Release 1 asset is made with an approved tool from the start.
- **Option B: Approve them before the Public Release** - Release 1 assets are re-checked against the approved list before the Public Release.

## User Journeys

- None. Skins appear in UJ-1 (Olga plays Level 1 as Santa in his sleigh, shooting party poppers at devils) and UJ-3 (the Level 20 Boss, a large devil), but those journeys are owned by other Epics.

## Rule Blocks

- None.

## Functional Requirements

### Parent PRD FRs

#### FR-7: Per-mode Skin and look-and-feel
Each Holiday Mode is fully presented in its own Skin, with a festive, classic-arcade feel.

**Acceptance criteria:**
- Hero, Weapons, Enemies, Bosses, Power-ups, Cover Shields, background, HUD accents, music and SFX all come from the active mode's Skin. No asset from another mode appears.
- Each mode's Hero, Weapons and Enemies match the table above. The spread-shot Power-up fires that mode's spread-shot weapon.
- Each mode has a visually distinct Boss for every Boss Level among its Available Levels (3 per mode in Release 1, 10 at Level 100).
- The product owner signs off each mode's Skin against the look-and-feel direction (festive, light-hearted, recognizably classic fixed-shooter) before the mode ships (D-22). The direction itself — references, palette, audio mood — is defined in the UX stage (`bmad-ux` DESIGN.md).
- All art and audio are original to this project, and every asset has a provenance record. From the Public Release, each asset passes the licensing review (NFR-LEG-1, D-13, D-26).
- Release 1 content per mode, at minimum: 4 Enemy types, 1 Bonus Target, 4 Power-up sprites, 3 Bosses, 3 backgrounds (one per block of 10 Levels), 2 music tracks (gameplay and Boss), and a full SFX set. [ASSUMPTION: the final inventory is set in the UX stage (`bmad-ux` DESIGN.md) and sizes the Skin Epics.]

*Note:* "the table above" is the §4.2 table in the parent PRD, reproduced per mode in In Scope features 1–3.

### Epic-specific FRs

- None.

## Non-Functional Requirements

Canonical NFR definitions live in the parent PRD § Non-Functional Requirements. This epic applies the following NFRs:

| NFR | Epic-specific applicability |
|---|---|
| NFR-PERF-3 | Only the Skin loading part applies here: each mode's Skin assets load on demand with a loading indicator in no more than 5 s; the Login page first-load target belongs elsewhere. |
| NFR-A11Y-2 | Skin visual effects (fireworks, lasers, Boss effects) must not produce full-screen flashing faster than 3 times per second; gameplay-moment behavior is owned by `ff-4-core-gameplay`. |
| NFR-LEG-1 | Every art and audio asset of the three Skins is original and has a provenance record in Release 1. |
| NFR-LEG-2 | Skin themes and characters (for example cartoon-style devils and bonfires) stay light-hearted and suitable for a 16+ general audience. |
| NFR-LEG-3 | Applies only as a Public Release gate: legal originality confirmation and cultural-sensitivity review of the three Skins, in particular the red-star imagery; not a Release 1 requirement. |
| NFR-MNT-2 | Each Skin is a self-contained per-mode asset pack, so a new Holiday Mode can be added by supplying a new Skin and data set; the core-gameplay side belongs to `ff-4-core-gameplay`. |
| NFR-EVO-2 | The Skin model must not rule out later entitlements such as premium Skins; no monetization in Release 1. |
| NFR-EVO-3 | Any user-facing text in the Skin loading surface (for example "Couldn't load assets.") is externalized for later localization. |
