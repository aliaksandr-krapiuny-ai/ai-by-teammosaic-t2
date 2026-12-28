---
id: "ff-11-email-verification"
title: "Verify the email address"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-11"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-11"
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

# PBI ff-11-email-verification: Verify the email address

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- On registration a verification email is saved to the mail folder (the test inbox) and its link is printed to the server console, with a single-use link valid for 24 hours; only a hash of the token is stored. After sending, the page says "Email sent to the test inbox on this computer."
- Verification landing page that marks the Account Verified and shows "Email verified — play a mode to join the Leaderboard." (or "Email verified — you're on the Leaderboard." once the Player has a score above 0, or "Email verified." when hidden by moderation), then leads to Mode Select, or to the Login page without a session. Until scores and moderation exist, the Player counts as having no score and as not hidden; the other two messages are selected once those modules supply that data.
- Link expired page: "This link has expired or was already used." A logged-out visitor gets "Log in to resend", leading to Login and then Mode Select with the banner; a logged-in Player is led to Mode Select to resend from the banner.
- A banner on Mode Select for unverified Players, "Verify your email to join the Leaderboard.", with "Resend email", a 60-second cooldown ("You can resend in 60s.") and the confirmation "Email sent."
- The mail folder and the delivery method come from configuration; end-to-end tests (Playwright) read the emails from the folder.

## Acceptance criteria

- Given a new registration, when the Player opens the link from the test inbox, then the Account is Verified and the banner disappears.
- Given a used link or one older than 24 hours, when it is opened, then the Link expired page is shown.
- Given a resend just made, when the Player looks at the banner, then resending is blocked for 60 seconds.

## Depends on

- [FF-10](https://forge-first-project.youtrack.cloud/issue/FF-10)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
