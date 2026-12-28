## 2026-12-28 — FF-18 drift resolutions

- Login page link to the game — low — kept code; risk accepted for FF-18 (ticket), which is not updated.
  Confirmed: "The Login page links to it with "Play now"." Code: apps/game/src/pages/LoginPage.tsx:111.
  Write-back: decomposition story doc written; ticket not written (risk accepted).
- Pause on tab blur or hidden tab — low — kept code; risk accepted for FF-18 (ticket), which is not updated.
  Confirmed: "the Run also pauses when the tab loses the focus or is hidden." Code: apps/game/src/play/RunScreen.tsx:189-190.
  Write-back: decomposition story doc written; ticket not written (risk accepted).

Decided by the unattended run under the launching task: the code wins, no further tracker writes.

Not reached: acceptance criterion 5 (60 FPS and key timing on the reference laptop) and the Edge, Firefox and Safari part of criterion 1 — they need hardware and browsers this run did not have.
