---
id: "ff-16-abuse-controls"
title: "Rate limits and Display Name filter"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-16"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-16"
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

# PBI ff-16-abuse-controls: Rate limits and Display Name filter

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- After 5 failed login attempts in a row for an email, further attempts are blocked for 15 minutes with "Too many attempts. Try again in 15 minutes or reset your password."
- Registration, verification resend and reset requests are limited per email and per Account, answering "Too many requests. Try again later." Starting values, changeable in configuration: 5 per hour each.
- Counters are stored in the database with expiry and old rows are cleaned up. There are no per-IP limits and no bot check.
- A profanity filter in the shared Display Name check, so it applies at registration and at Google onboarding, with "Please choose a different name."

## Acceptance criteria

- Given 5 wrong passwords, when a sixth attempt is made within 15 minutes, even with the right password, then it is blocked.
- Given a blocked email, when the server restarts, then the block still applies.
- Given more requests than the limit, when another is made, then "Too many requests. Try again later." is shown and no email is sent.
- Given a profane Display Name, when it is submitted, then it is rejected.

## Depends on

- [FF-11](https://forge-first-project.youtrack.cloud/issue/FF-11)
- [FF-12](https://forge-first-project.youtrack.cloud/issue/FF-12)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
