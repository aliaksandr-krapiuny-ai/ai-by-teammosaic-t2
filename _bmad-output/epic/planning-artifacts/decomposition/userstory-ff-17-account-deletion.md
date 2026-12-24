---
id: "ff-17-account-deletion"
title: "Delete my Account"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-17"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-17"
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

# PBI ff-17-account-deletion: Delete my Account

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- "Delete account" in the Account menu with the confirmation "Delete your account? Your scores leave the Leaderboard now and your data is erased within 30 days. This can't be undone."
- Delete is enabled only after typing the Display Name or "DELETE" (any case, surrounding spaces ignored); Cancel is the default.
- The confirmation dialog is fully keyboard-operable (Esc cancels) and meets WCAG 2.1 AA contrast.
- The Account and everything it owns (sessions, tokens, provider links, acceptance records, rate-limit rows) are erased at once in one transaction.
- A documented rule for later modules: their Account data is deleted with the Account; Admin audit entries keep only the internal Account ID.
- Messages "Your account has been deleted." on success and "Couldn't delete your account — try again." on failure.

## Acceptance criteria

- Given a confirmed deletion, when it succeeds, then the Login page is shown, no personal data of the Account remains and the email can be registered again.
- Given other open sessions of the Account, when they make a request, then they go to the Login page.
- Given a failure during deletion, when it happens, then nothing is deleted.

## Depends on

- [FF-13](https://forge-first-project.youtrack.cloud/issue/FF-13)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
