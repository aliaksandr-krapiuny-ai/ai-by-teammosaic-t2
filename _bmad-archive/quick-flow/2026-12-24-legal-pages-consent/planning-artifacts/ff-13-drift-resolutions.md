## 2026-12-24 — FF-13 drift resolutions

Unattended archive run: code wins, documents in the workspace edited, tracker not written. Surfaces compared:
ticket FF-13, its decomposition document, the spec, DESIGN.md and the code. The ticket and the decomposition
document carry the same Deliverables and acceptance criteria. All three acceptance criteria are implemented.

- Are test accounts from before this Story removed? — medium — risk accepted (ticket not written).
  Confirmed: not by code, and this run did not reset anyone's database; `README.md` "Accounts from before the
  confirmations" says how. Until then such Accounts can log in and have no acceptance record.
  Write-back: written — spec "Spec Change Log".
- What is recorded for the age confirmation? — low — risk accepted.
  Confirmed: the acceptance row (version, time), which exists only when both confirmations were true
  (`apps/api/src/auth/routes.ts`, `apps/api/src/db/schema.ts` acceptances). No field of its own.
  Write-back: written — spec "Spec Change Log".
- How does a Player contact the Admin? — medium — risk accepted.
  Confirmed: a placeholder address, `privacy-admin@example.com` (`packages/shared/src/index.ts` ADMIN_CONTACT).
  Write-back: written — spec "Spec Change Log".
- Does the Account menu offer Delete account, and the Onboarding step the legal links? — low — risk accepted.
  Confirmed: neither; FF-17 and FF-14 deliver them. Stated in: Epic FF-3 §7, EXPERIENCE.md Account menu.
  Write-back: none.

Not checked: screen-reader use, browsers other than Chrome, the legal wording itself.
