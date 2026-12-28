---
id: "ff-12-password-reset"
title: "Reset a forgotten password"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-12"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-12"
created_at: "2026-12-24T10:38:13Z"
last_updated: "2026-12-24"
last_synced: "2026-12-24T11:00:00Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md"
    kind: "epic-prd"
  - path: "_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md"
    kind: "epic-architecture"
  - path: "_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md"
    kind: "initiative-architecture"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
---

# PBI ff-12-password-reset: Reset a forgotten password

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- "Forgot password?" page that always answers "If an account exists for this email, we've sent a reset link."
- The confirmation page also says "Email sent to the test inbox on this computer.", identically whether or not the Account exists.
- For an existing Account, an email with a single-use link valid for 60 minutes; only a hash of the token is stored.
- Set new password page with show/hide, the password hint and the same password rules as registration (at least 8 characters, not a common password).
- A successful reset logs the Player in, marks the Account Verified and ends every other session of the Account. It also works for an Account that has no password yet.
- Link expired page with "Send a new link", which opens Forgot password with the email filled in.

## Acceptance criteria

- Given an email with no Account, when a reset is requested, then the same confirmation is shown and nothing is sent.
- Given a valid link, when a new password is saved, then the Player is on Mode Select, the old password no longer works and other sessions are logged out.
- Given a used link or one older than 60 minutes, when it is opened, then the Link expired page is shown.

## Depends on

- [FF-11](https://forge-first-project.youtrack.cloud/issue/FF-11)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
