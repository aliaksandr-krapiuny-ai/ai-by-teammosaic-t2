> **Superseded snapshot (2026-12-15).** This reconciliation describes an earlier draft (internal release, D-1…D-17). Its open items were resolved afterwards: G13 difficulty → D-19; weapons T1/T3 → D-20; Boss Level rules G8/G11 → D-21; festive feel Q1 → D-22; public-release items → D-14 (revised) and D-23. The final PRD is `prd.md` (status: final), which covers FR-1…FR-26.

# Reconciliation: FF-1 (Initiative description) vs PRD

- **Input:** YouTrack Initiative FF-1 "Vention Holiday Invaders" (description)
- **PRD:** `prd-FF-1/prd.md` (status: draft, updated 2026-12-15)
- **Also checked:** FF-2 coverage list
- **Rule applied:** a narrowing recorded in PRD §11.1 (D-1 … D-17) counts as *narrowed-by-decision*, not a gap.

## 1. Coverage table — FF-1

| # | FF-1 statement | PRD location | Status | Note |
|---|---|---|---|---|
| V1 | Web-based fixed-shooter arcade game | §1, §7, FR-8 | covered | Hero moves horizontally only (FR-8). |
| V2 | "Classic invaders-style shooter genre" | §1 ("classic 'invaders' genre"), §4.3 description, FR-9 | partial | Mechanics are classic. The *feel* (arcade pacing, hit and explosion feedback) has no requirement. NFR-LEG-1 correctly bans copied names and sprites. |
| V3 | Hero at bottom fires upward at descending waves | §1, Glossary Hero/Formation, FR-8, FR-9 | covered | |
| V4 | Each holiday = separate mode with own skin, characters, projectiles, enemies | §1, Glossary Holiday Mode/Skin, FR-7 | covered | PRD extends Skin to Bosses, Power-ups, Shields and audio. |
| S1.1 | Player can create an account | FR-1, FR-3 | covered | |
| S1.2 | Player can log in to enter the game | FR-2, FR-5 | covered | |
| S1.3 | Password reset | FR-4, UJ-2 | covered | |
| S1.4 | Social login (register and log in with a social account) | FR-3, §8, §9.3 | narrowed-by-decision | Google only (D-1). Other providers revisited before public release. |
| S2.1 | Leaderboard displays players' scores | FR-20, FR-21, FR-22 | covered / narrowed-by-decision | Top 100 plus own row (D-11). All-time only (D-4). |
| S2.2 | Filters: per holiday mode and overall | FR-20, D-4 | covered | Overall = sum of per-mode Best Scores (D-4). |
| S3.1 | Each mode has 100 levels | FR-13, Glossary Level/Release Phase | narrowed-by-decision | Release 1 ships 1–30 (D-9). The 100-level design is kept. |
| S3.2 | Every 10th level is a boss level, 10 bosses per mode | FR-15, FR-7, Glossary Boss Level | covered / narrowed-by-decision | 3 Bosses per mode in Release 1 (D-9). |
| S3.3 | Each mode has its own skin | FR-7 | covered | |
| T1.Mode | Christmas / New Year | §4.2 table, FR-6 | covered | |
| T1.Hero | Santa Claus in his sleigh | §4.2 table, FR-7, UJ-1 | covered | |
| T1.Weap | Party poppers **and** fireworks | §4.2 table, FR-7 | partial | Copied verbatim. No FR says whether these are two distinct weapons (behaviour, switching) or one visual. The Glossary example lists only "fireworks". |
| T1.Enem | Devils | §4.2 table, NFR-LEG-2 | covered | Cartoon-style tone added (NFR-LEG-2). |
| T2.Mode | Saint Valentine's Day | §4.2 table, FR-6 | covered | |
| T2.Hero | Saint Valentine | §4.2 table | covered | |
| T2.Weap | Hearts | §4.2 table | covered | |
| T2.Enem | Bonfires | §4.2 table, NFR-LEG-2 | covered | |
| T3.Mode | Defender of the Fatherland Day | §4.2 table, FR-6 | covered | |
| T3.Hero | Starship with a red star on its hull | §4.2 table | covered | |
| T3.Weap | Missiles **and** lasers | §4.2 table, FR-7 | partial | Same as T1.Weap: two weapon types, no behaviour defined. |
| T3.Enem | Enemy starships | §4.2 table | covered | |
| G1 | Start with 3 lives | FR-18, FR-16, Glossary Run/Life | covered | Continued Runs also start with 3 (D-3). |
| G2 | Extra life at score milestones | FR-18 | covered | Every 10,000 pts and a cap of 5 are tagged `[ASSUMPTION]`. The cap is an addition FF-1 doesn't state. It is acceptable because it's tagged. |
| G3 | Game ends when all lives are lost | FR-18 | covered | |
| G4 | Game ends when the enemy wave reaches the player's line | FR-9, FR-18 | covered | |
| G5 | Points per destroyed enemy, more for tougher types | FR-17 | covered | |
| G6 | Bonus for defeating a boss | FR-15, FR-17 | covered | |
| G7 | Bonus for clearing a level | FR-17 | covered | |
| G8 | Occasional bonus targets crossing the top of the screen | FR-11, Glossary Bonus Target | partial | FR-11 limits Bonus Targets to non-Boss Levels. This narrowing is not tagged `[ASSUMPTION]` and not in §11.3. |
| G9 | Formation moves side to side, steps down at edge | FR-9 | covered | |
| G10 | Formation fires back at the player | FR-9 | covered | |
| G11 | Destructible cover shields protect the player | FR-10 | covered / partial | 4 Shields reset per Level (tagged). Boss Levels don't say whether Shields are present. |
| G12 | Enemy speed and fire rate increase as the wave thins out | FR-14 AC1 | covered | |
| G13 | Enemy speed and fire rate increase from level to level | FR-14 AC2 | contradicted (weakened) | The PRD requires only "at least one of starting speed, fire rate, Enemy toughness or Enemy-type mix" to increase. FF-1 requires speed **and** fire rate. A Level could pass with neither rising. No §11.1 decision covers this. |
| G14 | Bosses get stronger every 10 levels | FR-14 AC3 | covered | "More health and/or more complex attack patterns". |
| G15 | Power-ups dropped occasionally by destroyed enemies | FR-19 | covered | Drop rate is data-driven (tagged). |
| G16 | Examples: rapid fire, spread shot, temporary shield, extra life | FR-19 AC1 | covered | Made the fixed Release 1 set. That is fine. |
| G17 | Power-ups themed to each holiday's skin | FR-19 AC2, FR-7 | covered | |
| P1 | Target platform: desktop browser | §7, NFR-COMP-1/2, §8 | covered | |
| N1 | All characters, art and audio are original to this project | FR-7 AC4, NFR-LEG-1, D-13, OQ-16 | covered / narrowed-by-decision | AI-assisted creation with provenance and licensing review (D-13). Originality is still required. Residual risk: who owns AI-generated output. OQ-16 is open. |
| Q1 | Festive, holiday theme (qualitative intent) | §2.1 Emotional JTBD, NFR-LEG-2 | partial | Only "light-hearted, non-offensive" is stated. No requirement or AC makes "festive / recognisably holiday" checkable, and no hand-off to UX says so. |

## 2. Coverage — FF-2 list

| FF-2 item | PRD location | Status |
|---|---|---|
| Functional requirements | §4, FR-1…FR-25 | covered |
| Non-functional requirements | §5 | covered |
| Acceptance criteria | Every FR has ACs | covered |
| Open questions | §11.2 (OQ-13…OQ-16), resolved OQs in §11.1 | covered |
| Accounts and login | FR-1, FR-2, FR-5 | covered |
| Password reset | FR-4 | covered |
| Social login | FR-3 | narrowed-by-decision (D-1) |
| Leaderboard with per-mode and overall filters | FR-20 | covered |
| 3 holiday modes | §4.2, FR-6 | covered |
| 100 levels each | FR-13 | narrowed-by-decision (D-9, 1–30 in Release 1) |
| Boss every 10th level | FR-15 | covered |
| Per-mode skins | FR-7 | covered |

## 3. Gaps and suggested fixes

1. **FR-14 AC2 weakens the level-to-level difficulty rule (G13). Status: contradicted, no decision.**
   Fix: change AC2 to "Across Levels, Formation starting speed and Enemy fire rate do not decrease and increase overall with the Level number. Enemy toughness and type mix may also increase." Alternatively, record a §11.1 decision that allows the looser rule.

2. **Two weapons per mode are undefined (T1.Weap, T3.Weap). Status: partial.**
   "Party poppers and fireworks" and "missiles and lasers" are copied only as visuals. Fix: add an AC to FR-7 or FR-8 (or an OQ) that says whether each mode has one primary Weapon with a second visual variant, two Weapons, or a Weapon tied to a Power-up (for example, spread shot = party popper). Also align the Glossary "Weapon" example.

3. **The festive and classic-arcade feel is not testable (Q1, V2). Status: partial.**
   Fix: add an NFR (for example NFR-UX-1) or a §4.2 note. Each Skin uses that holiday's recognisable motifs (palette, music, backgrounds) and gives clear hit, explosion and score feedback in the classic invaders style. It is checked by product-owner sign-off on a per-mode Skin review, or explicitly handed to the UX flow (`bmad-ux`).

4. **Untagged narrowing of Bonus Targets, and Boss Level shields unspecified (G8, G11). Status: partial.**
   Fix: tag "no Bonus Targets in Boss Levels" as `[ASSUMPTION]` in FR-11 and list it in §11.3. Add to FR-15 whether Cover Shields appear in Boss Levels (and tag it).

5. **Low priority: originality of AI-assisted assets (N1).** This is a recorded decision (D-13), so it is not a gap. Make sure OQ-16 also asks whether Vention can claim AI-generated assets as "original to this project" for the later public release. Optionally add a sensitivity review of the Defender of the Fatherland Day theme (red-star iconography) to the public-release checklist in §9.3.

## 4. Confidence

High for the cell-by-cell mapping. Gap 3 is judgement-based: "festive" is qualitative, so whether it needs an FR/NFR or a UX hand-off is a product-owner call.
