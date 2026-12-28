---
id: "ff-13-legal-pages-and-consent"
title: "Privacy Notice, Terms, age confirmation and Account menu"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-13"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-13"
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

# PBI ff-13-legal-pages-and-consent: Privacy Notice, Terms, age confirmation and Account menu

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- Public Privacy Notice and Terms of Use pages with draft texts that state all Release 1 data is deleted when the MVP ends. The Privacy Notice says what is collected (email, Display Name, Google account identifier, password hash, age and Terms acceptance records, Checkpoints, scores, Run records, rejected-submission logs, moderation flags, Admin audit entries naming the Player, IP addresses used for rate limits, first-party usage events), why, how long it is kept, the legal basis and how to contact the Admin.
- Links to both pages, opening in a new tab, from the Login page, Registration form and Account menu.
- Registration requires confirming age 16 or older and accepting the Terms of Use and Privacy Notice; the accepted version and time are stored.
- Account menu on Mode Select with Display Name, "Request a copy of your data" contact, both legal links and Log out.
- The Account menu is fully keyboard-operable (Esc closes it) and meets WCAG 2.1 AA contrast.
- Only the session cookie is used; no third-party analytics or trackers, so no cookie banner. Test accounts created before this Story are removed by resetting the database.

## Acceptance criteria

- Given the registration form without both confirmations, when it is submitted, then no Account is created and the missing fields are marked.
- Given a new Account, when its records are checked, then the accepted version and timestamp are stored.
- Given a visitor without a session, when a legal link is opened, then the page is shown in a new tab and the form keeps its input.

## Depends on

- [FF-10](https://forge-first-project.youtrack.cloud/issue/FF-10)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
