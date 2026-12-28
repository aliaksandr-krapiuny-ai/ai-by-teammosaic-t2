## 2026-12-28 — FF-4 drift resolutions

Decided by the user on 2026-12-28 (Epic architecture, "Product decisions" and "Requirement changes to sync"); recommendations on open flags approved with the decomposition plan under the user's standing instruction. The FF-4 ticket was not re-read in this run and nothing was written to YouTrack.

"Epic PRD" below is `_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-4-core-gameplay.md`.

- How does a player get into the game — critical — typed correction.
  Confirmed: "By nickname only for now; no login is needed to play; results are kept for the open browser tab; end screens have no Log out."
  Also stated in: the parent PRD (FR-5, FR-18), FF-4 (ticket) Dependencies, the experience spec (Information Architecture, End screen).
  Write-back: written — Epic PRD. Pending — FF-4 (ticket), parent PRD, experience spec.

- Which prototype extras are part of the game — medium — typed correction.
  Confirmed: "Strong timed weapon, holiday shouts, screen shake (toned down for prefers-reduced-motion), zig-zag and diving Enemies (a diver that hits the Hero costs a Life)."
  Also stated in: the parent PRD (FR-9, FR-19), FF-4 (ticket).
  Write-back: written — Epic PRD. Pending — FF-4 (ticket), parent PRD.

- Bonus Levels and Cover Shield layouts — medium — typed correction.
  Confirmed: "Levels 5, 15 and 25 are bonus Levels (timed, no enemy fire, no Cover Shields); Cover Shield layouts and their number (3–5) vary instead of always 4."
  Also stated in: the parent PRD (FR-10, FR-13), the FF-5 Epic PRD (standard Level count), the experience spec (Playfield).
  Write-back: written — Epic PRD. Pending — FF-4 (ticket), parent PRD, FF-5 Epic PRD and ticket, experience spec.

- Audio keys and volume sliders — low — typed correction.
  Confirmed: "M mutes all, S toggles effects, N toggles music; on by default. Music and SFX volume sliders are in the Pause overlay, delivered by the last story of FF-4."
  Also stated in: the experience spec (Controls map), the Epic architecture (ADR7: sliders come later).
  Write-back: written — Epic PRD. Pending — FF-4 (ticket), experience spec.

- Mode and Level choice before FF-5 — low — typed correction.
  Confirmed: "FF-4 has a temporary menu to pick the Holiday Mode and start Level, replaced by FF-5's Mode Select."
  Write-back: written — Epic PRD. Pending — FF-4 (ticket), FF-5 Epic PRD.

- Are Bosses played in FF-4 — medium — typed correction.
  Confirmed: "Simple Bosses on Levels 10, 20 and 30 in FF-4; FF-5 owns the final Boss Level content and Checkpoints."
  Also stated in: the FF-5 Epic PRD (Boss Levels).
  Write-back: written — Epic PRD. Pending — FF-4 (ticket), FF-5 Epic PRD and ticket.

- Leaderboard action and rank on end screens before FF-7 — low — typed correction.
  Confirmed: "End screens hide the Leaderboard action and the rank until FF-7."
  Write-back: written — Epic PRD. Pending — FF-4 (ticket).

- Rendering technology — low — typed correction.
  Confirmed: "Plain Canvas 2D instead of Phaser 3."
  Also stated in: the initiative architecture (ADR2, ADR8).
  Write-back: pending — initiative architecture.

## 2026-12-28 — FF-4 sync gate (vention-decomposition-sync)

- FF-4 ticket re-read before publishing the user stories: the description still carries the old requirements listed above (login required, 4 Cover Shields, M as the only audio key). No Surface was written.
- The headless safeguard returns Block on a pending write-back. Publication proceeded on the user's request to create the stories ("да, заведи story в YouTrack и отправь ветку"); editing the FF-4 ticket was not authorized. The user was not asked to accept this risk separately.
  Write-back: pending — FF-4 (ticket).

## 2026-12-28 — FF-4 ticket update

- The user approved fixing the FF-4 ticket. Its description now matches the decisions above (written through `update_ticket`, read back identical). This resolves every "Pending — FF-4 (ticket)" write-back above.
  Write-back: written — FF-4 (ticket).
- Write-backs to other Surfaces (parent PRD, experience spec, FF-5 Epic PRD and ticket, initiative architecture) stay pending.
