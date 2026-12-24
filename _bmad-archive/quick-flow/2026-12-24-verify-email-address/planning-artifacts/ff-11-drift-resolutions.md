## 2026-12-24 — FF-11 drift resolutions

Unattended archive run: code wins, documents in the workspace edited, tracker not written.

- What does the banner show during a cooldown after a reload? — medium — risk accepted (ticket not written).
  Confirmed: resending is blocked by the server for 60 seconds; after a reload the button looks enabled and the
  countdown appears on the next press (`apps/api/src/auth/verification.ts` resendVerificationEmail,
  `apps/game/src/pages/VerifyEmailBanner.tsx`).
  Also stated in: ticket FF-11 Deliverables and third acceptance criterion, EXPERIENCE.md Banner, DESIGN.md K2.2.
  Write-back: written — DESIGN.md `K2.2`. Ticket, decomposition document and EXPERIENCE.md left unchanged.
- Who sees the resend hint on Link expired? — low — kept Code.
  Confirmed: a logged-in unverified Player only (`apps/game/src/App.tsx`, `LinkExpiredPage.tsx`); a verified Player
  has no banner. Also stated in: ticket FF-11 Deliverables, DESIGN.md K6.3.
  Write-back: written — DESIGN.md `K6.3`. Ticket left unchanged (risk accepted).
- Does the registration email start the cooldown, and do older links stay valid? — low — risk accepted (ticket not written).
  Confirmed: the cooldown applies to resends only; several links can be live, and using one voids the others
  (`apps/api/src/auth/verification.ts`). The ticket says neither.
  Write-back: written — spec "Spec Change Log".
- Which settings and failure states exist beyond the stated ones? — low — risk accepted (ticket not written).
  Confirmed: optional `MAIL_DELIVERY`, `MAIL_DIR`, `APP_URL` with defaults (`apps/api/src/config.ts`); registration
  succeeds when the email cannot be written; "Something went wrong. Try again." on a failed resend or check.
  Write-back: written — spec "Spec Change Log". DESIGN.md already has K3.1 and K7.1.

Not reached (not run or not checked): keyboard-only and screen-reader use, WCAG contrast, browsers other than Chrome.
(`npm run dev` link address was re-checked after the review patches.)
