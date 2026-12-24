---
id: "ff-15-shared-machine-protections"
title: "Log out idle Players on a shared computer"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-15"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-15"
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

# PBI ff-15-shared-machine-protections: Log out idle Players on a shared computer

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- The server session expires 10 minutes after the last activity. The web app reports activity (input, or a Run in progress including Pause) about once a minute.
- After an idle logout the Login page shows "You were logged out after 10 minutes without activity."
- A documented way for the gameplay module to report that a Run is in progress.
- The login form asks the browser not to save passwords.
- Any page whose session has ended, whatever ended it, goes to the Login page and returns to the requested page after login.

## Acceptance criteria

- Given no input for 10 minutes outside a Run, when the Player returns, then they are on the Login page with the idle message.
- Given the web app reports a Run in progress or paused for more than 10 minutes, when play continues, then the session is still valid.
- Given a browser that restores its session cookie after a restart more than 10 minutes later, when a protected page is opened, then the Login page is shown.

## Depends on

- [FF-10](https://forge-first-project.youtrack.cloud/issue/FF-10)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
