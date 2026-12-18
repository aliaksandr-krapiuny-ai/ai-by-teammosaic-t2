---
status: resolved
iteration: 2
validated_at: "2026-12-18T10:11:19Z"
parent_kind: "initiative"
exit_conditions_met: true
---

# Validation Report - FF-1 Vention Holiday Invaders Decomposition (initiative)

## Summary
- FR ownership (Initiative scope): 0 missing, 0 duplicated
- RB / NFR coverage (Initiative scope): 0 / 0 missing (parent has no Rule Blocks; 26/26 NFRs applied, checked against the Epic NFR tables because the validator does not parse the PRD's NFR bullets)
- Design slices: not applicable (the design lists no slices)
- Extra IDs: 0
- FR references: 0 gaps, 0 observations, 0 warnings
- Narrative: 0 open (6 fixed in iteration 2)
- Ordering: 0 gaps

## Coverage
| Parent requirement | Covered by |
|---|---|
| FR-1, FR-2, FR-3, FR-4, FR-5, FR-23, FR-26 | player-accounts |
| FR-8, FR-9, FR-10, FR-11, FR-12, FR-17, FR-18, FR-19 | core-gameplay |
| FR-6, FR-13, FR-14, FR-15, FR-16, FR-24 | campaign-progress |
| FR-7 | holiday-skins |
| FR-20, FR-21, FR-22 | leaderboard |
| FR-25 | admin-moderation |

## Gaps
### G1 - Duplicate FR mentions inside carved FR text
- **Source:** fr-ownership
- **Location:** core-gameplay, campaign-progress, player-accounts, leaderboard, admin-moderation — § Parent PRD FRs
- **Finding:** Verbatim parent text cited other Epics' FRs in parentheses (e.g. "(FR-24)" in FR-17), so FR-6, FR-17, FR-23, FR-24 and FR-25 counted as owned twice.
- **Suggested fix:** Drop the parenthetical cross-Epic FR citations; requirement wording unchanged.
- **Status:** fixed-iteration-2

### G2 - Release 1 setup evidence missing its source
- **Source:** narrative
- **Location:** player-accounts § In Scope 1
- **Finding:** "run with one command" and the test inbox come from the architecture, which the item did not cite.
- **Suggested fix:** Add ADR3 and ADR10 to the evidence line.
- **Status:** fixed-iteration-2

### G3 - FR-1 spans other Epics without a note
- **Source:** narrative
- **Location:** player-accounts § FR-1
- **Finding:** Banner placement on Mode Select, saving for unverified Players and Leaderboard visibility belong to other Epics.
- **Suggested fix:** Add an applicability note.
- **Status:** fixed-iteration-2

### G4 - FR-23 erasure effects land in other Epics
- **Source:** narrative
- **Location:** player-accounts § FR-23
- **Finding:** Leaderboard removal, Run-record deletion and audit pseudonymisation happen in data owned by other Epics.
- **Suggested fix:** Add an applicability note.
- **Status:** fixed-iteration-2

### G5 - UJ-1 edge case mentions Leaderboard visibility
- **Source:** narrative
- **Location:** player-accounts § User Journeys
- **Finding:** The note did not name the owner of the post-verification Leaderboard outcome.
- **Suggested fix:** Extend the applicability note.
- **Status:** fixed-iteration-2

### G6 - End-screen "Rank in <mode>" unowned
- **Source:** narrative
- **Location:** core-gameplay § In Scope 4
- **Finding:** EXPERIENCE.md End screen summary shows a per-mode rank; no Epic claimed it.
- **Suggested fix:** Add it to the end-screen feature, with the value consumed from leaderboard.
- **Status:** fixed-iteration-2

## Observations
### O1 - Level interstitial
- Reported as missing by the core-gameplay review; it is owned by campaign-progress (§ In Scope 2), so no change.

### O2 - NFR-REL-1 applies to two Epics
- Added NFR-REL-1 to core-gameplay (client retry of the final submission, FR-12) in the index and the Epic NFR table.

### O3 - Open Questions resolved after validation
- OQ-15a, OQ-17 and the reviewer part of OQ-16 were answered by the product owner on 2026-12-18 (PRD D-32, D-33, D-34): the dev team. The resolved questions were moved into Scope in player-accounts, admin-moderation and holiday-skins; holiday-skins keeps only the approved-AI-tools question.

### O4 - Index Scope cell wording
- campaign-progress § In Scope 6 heading trimmed to match the index cell.

## Iteration history
- Iteration 1 (2026-12-18): 5 mechanical gaps (G1)
- Iteration 2 (2026-12-18T10:11:19Z): 0 gaps after fixing G1–G6
