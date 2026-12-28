## 2026-12-24 — FF-12 drift resolutions

Unattended archive run: code wins, documents in the workspace edited, tracker not written. Surfaces compared:
ticket FF-12, its decomposition document, the spec, DESIGN.md and the code. All three acceptance criteria and
every Deliverable are implemented as written.

- What does a successful reset do to other email links? — low — risk accepted (ticket not written).
  Confirmed: it voids the Account's other reset links and its verify links
  (`apps/api/src/auth/password-reset.ts` resetPassword). The ticket does not say.
  Write-back: written — spec "Spec Change Log". Ticket left unchanged.
- What does a dead link show when the new password is also weak? — low — risk accepted.
  Confirmed: the password error first; Link expired follows on the next save with a valid password
  (`apps/api/src/auth/routes.ts` reset-password, `apps/game/src/pages/ResetPasswordPage.tsx`).
  Write-back: written — spec "Spec Change Log".
- Are reset requests rate-limited? — low — risk accepted (ticket not written).
  Confirmed: no; rate limits are FF-16. Also stated in: Epic FF-3 §8, EXPERIENCE.md State Patterns, Forgot password.
  Write-back: none — FF-16 delivers it.

Not checked: keyboard-only and screen-reader use, WCAG contrast, browsers other than Chrome.
