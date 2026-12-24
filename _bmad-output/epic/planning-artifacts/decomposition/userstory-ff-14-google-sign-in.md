---
id: "ff-14-google-sign-in"
title: "Sign in with Google"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-14"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-14"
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

# PBI ff-14-google-sign-in: Sign in with Google

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- "Continue with Google" over OpenID Connect, always showing Google's account picker. Client ID, secret and issuer address come from configuration; the dev team creates the Google Cloud project and OAuth client with a localhost redirect address.
- Each sign-in provider link is stored as its own record (provider, subject), so a new provider needs no change to the Account.
- A first Google login creates a Verified Account and shows an onboarding step: 16+ confirmation, Terms and Privacy acceptance, Display Name (same rules as registration) and Log out. It is shown again at each login until completed.
- The onboarding step links to the Privacy Notice and Terms of Use in new tabs and keeps its input; the accepted version and time are stored.
- A Google email matching a Verified Account links to it and keeps its password. A match with an unverified Account links it, removes its password, ends its other sessions and marks it Verified. Data is kept in both cases.
- Messages: "Google sign-in was cancelled. You can try again or register with email." and "Your Google email isn't verified. Please register with email instead."
- A local fake Google provider for automated tests; overriding the issuer address is impossible in a hosted release. Real Google is checked by hand.

## Acceptance criteria

- Given a new Google user, when onboarding is completed, then Mode Select opens; before that no protected page is reachable.
- Given an unverified email Account with the same address, when its owner signs in with Google, then the old password stops working and other sessions are logged out.
- Given a cancelled consent or an unverified Google email, when the user returns, then the matching message is shown and no Account is created.
- Given an existing Google link, when the same Google identity logs in again, then the same Account opens.

## Depends on

- [FF-13](https://forge-first-project.youtrack.cloud/issue/FF-13)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
