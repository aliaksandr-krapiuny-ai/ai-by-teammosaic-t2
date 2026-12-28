## 2026-12-24 — FF-10 drift resolutions

Unattended archive run: code wins, documents in the workspace edited, tracker not written.

- What is shown when a request fails, and when the session cannot be checked? — medium — kept Code.
  Confirmed: Retry notice "Something went wrong. Try again." on Login, Registration and Mode Select, and a
  session-check failure screen (`apps/game/src/pages/parts.tsx` RetryNotice, `apps/game/src/App.tsx`, `session.ts`).
  Also stated in: the spec matrix "Server unreachable" row. DESIGN.md had no part for it.
  Write-back: written — DESIGN.md `K7.1`, `K7.2`.
- Does Login show field errors? — low — kept Code.
  Confirmed: field errors on submit, and on leaving a filled Email field (`apps/game/src/pages/LoginPage.tsx`);
  rejected credentials still give the generic message only. DESIGN.md `K2.1` read "the generic message only".
  Write-back: written — DESIGN.md `K2.1`, `K2.2`.
- Is Log out disabled while it runs? — low — kept Code.
  Confirmed: yes (`apps/game/src/pages/ModeSelectPage.tsx`). Write-back: written — DESIGN.md `K6.3`.
- Which input and request limits apply beyond the stated rules? — low — risk accepted (ticket not written).
  Confirmed: NFC for password and Display Name, repeated spaces collapsed, a visible character required,
  login caps 254 / 1024, 15 s request timeout (`packages/shared/src/index.ts`, `apps/game/src/api.ts`).
  The ticket FF-10 and its decomposition document do not say so.
  Write-back: written — spec "Spec Change Log". Tracker and decomposition document left unchanged.

Not reached (read from code only, not run): Login page interactive within 3 seconds at 20 Mbps; keyboard-only
use and WCAG 2.1 AA contrast in real browsers or with a screen reader; the test suite was not re-run.
