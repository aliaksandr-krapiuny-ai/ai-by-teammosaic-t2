---
id: "ff-9-local-run-skeleton"
title: "Run the game on one machine with one command"
kind: pbi
type: "User Story"
status: "published"
parent_kind: "epic"
parent_tracker_id: ""
parent_tracker_url: ""
tracker_id: "FF-9"
tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-9"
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

# PBI ff-9-local-run-skeleton: Run the game on one machine with one command

## Parent

[Player accounts, login and privacy (FF-3)](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

## Deliverables

- One monorepo with workspaces for the game web app, the Admin web app (empty placeholder), the API, shared types and game data.
- A Node.js + TypeScript API (Fastify) with an embedded PostgreSQL database (PGlite, data in a local folder) accessed through Drizzle with SQL migrations. The API serves the built web app; the development server proxies the API so both share one origin.
- Written setup steps with a pinned version of Node.js, the only tool installed by hand. No Docker, no database server, no mail server.
- `npm run setup` checks the version, creates the database folder, applies migrations and writes an example configuration file. `npm start` starts the API.
- Every address and secret comes from configuration (environment variables); no secret is committed.
- A web app shell that shows "Desktop browser required (min 1280×720)" on phones, tablets and smaller viewports, and a dismissible, non-blocking banner in unsupported browsers (supported: latest two major versions of Chrome, Edge, Firefox on Windows and macOS, Safari on macOS).
- An automated test setup (Vitest) that runs against a separate temporary test database (in memory, or in a temporary folder), never the game database.

## Acceptance criteria

- Given a machine with the pinned Node.js version installed, when a developer follows the written steps and runs `npm run setup` and `npm start`, then the game page opens at a localhost address.
- Given a wrong Node.js version, when `npm run setup` runs, then it stops with a message naming the expected version.
- Given a viewport smaller than 1280×720, when any page is opened, then the unsupported-device notice replaces it.
- Given a fresh clone, when the tests run, then they use the test database and leave the game database untouched.

## Depends on

- None.

## References

- epic-prd: [epic-ff-3-player-accounts.md](/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)
- epic-architecture: [player-accounts-login-and-privacy-architecture.md](/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md)
- initiative-architecture: [initiative-architecture.md](/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md)
- design: [EXPERIENCE.md](/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md)
