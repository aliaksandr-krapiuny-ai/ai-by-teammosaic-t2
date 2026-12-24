---
id: "ff-10-email-signup-and-login"
title: "Register with email, log in, log out, protected pages"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-10"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-10"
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

# PBI ff-10-email-signup-and-login: Register with email, log in, log out, protected pages

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- Data model: an Account with email, optional password hash, Verified flag and Display Name, open to later additions such as purchases; server-side sessions in the database referenced by an HttpOnly, SameSite session cookie that ends when the browser closes.
- Registration form with email, password (show/hide and the hint "At least 8 characters. Avoid common passwords.") and Display Name (3–20 characters, unique ignoring case, availability checked when the field loses focus).
- Passwords are stored only as Argon2id hashes and are checked against a common-password list.
- Login page with email and password, one generic error "Email or password is incorrect.", and a Log out action.
- A placeholder Mode Select page showing the Display Name and Log out.
- Every API route requires a session by default; public routes are listed explicitly; requests from another origin are rejected. Request and response schemas are shared by web app and API, and other modules get the current Player only from the auth module.
- All user-facing text is kept in one place for later translation (English only now). Email is never shown to other Players.
- Forms are fully usable by keyboard and meet WCAG 2.1 AA contrast; the Login page is interactive within 3 seconds on a 20 Mbps connection.

## Acceptance criteria

- Given valid data, when a visitor registers, then they are logged in and see Mode Select.
- Given an email that already has an Account, when it is registered again, then the form shows "An account with this email already exists — log in or reset your password."
- Given a taken or too short or too long Display Name, or a weak password, when the form is submitted, then a field error is shown ("That name is taken." or "Use 3–20 characters." for names) and no Account is created.
- Given no session, when a protected page is opened, then the Login page is shown, and after login the requested page opens.
- Given a logged-in Player, when they log out, then protected pages redirect to the Login page.

## Depends on

- [FF-9](https://forge-first-project.youtrack.cloud/issue/FF-9)

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
