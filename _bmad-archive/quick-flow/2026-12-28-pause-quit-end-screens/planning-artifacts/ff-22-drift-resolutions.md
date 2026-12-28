## 2026-12-28 — FF-22 drift resolutions

- New Best with an earlier save pending — low — risk accepted.
  Spec (implementation-artifacts/spec-ff-22-pause-quit-and-end-screens.md, I/O matrix "New Best") says: saved score > Best at Run start.
  Code (sources/forge-first-project/apps/game/src/play/saves.ts, createSaveQueue) also counts earlier pending Runs of the same nickname and holiday, and requires score >= the saved Best.
  The code wins (unattended run, approved for this gate). Ticket AC4 holds. Write-back: none; no tracker writes.

Checked: the 6 deliverables and 5 acceptance criteria of FF-22 (ticket and decomposition document agree) against the code: all implemented.
Not reached: slider loudness by ear and screen-reader output (need a person).
