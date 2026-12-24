---
title: 'FF-9: Run the game on one machine with one command'
type: 'feature'
created: '2026-12-24'
status: 'done'
baseline_commit: '4a66104874b41d7135e998c8ce71720a3a4444da'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/userstory-ff-9-local-run-skeleton.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md'
  - '{project-root}/_bmad-output/epic/planning-artifacts/decomposition/index.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md'
  - '{project-root}/_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md'
  - '{project-root}/_bmad-output/userstory/planning-artifacts/design/DESIGN.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `sources/forge-first-project` holds only a README, so there is nothing to run and no base for the other FF-3 stories or FF-4…FF-8.

**Approach:** Create the monorepo skeleton: Fastify API with embedded PostgreSQL (PGlite) and Drizzle migrations, a web shell it serves, one-command setup and start, an isolated test setup, and the unsupported device and browser notices.

## Boundaries & Constraints

**Always:**
- Node.js is the only tool installed by hand, pinned to exactly 24.19.0.
- npm workspaces: `apps/game`, `apps/admin` (empty placeholder), `apps/api`, `packages/shared`, `packages/game-data`.
- Every address and secret comes from environment variables; no secret is committed; setup never overwrites an existing `.env`.
- API and web app share one origin (static files in start mode, Vite proxy in dev mode).
- API scripts run on Windows and macOS.
- Tests use a temporary PGlite (in memory, or in a temporary folder) and never open the game database folder.

**Never:** Accounts, login, email, Google sign-in, gameplay, Playwright, Docker, a database or mail server, a UI component library.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Setup | Node 24.19.0 | database folder and `.env` exist, migrations applied | rerun is safe |
| Wrong Node | other version | setup stops | message names 24.19.0, non-zero exit |
| Small screen | width < 1280 or height < 720 | only the device notice | page returns when resized |
| Phone/tablet | coarse pointer and no hover | only the device notice | N/A |
| Touch laptop | fine pointer, large viewport | normal page | N/A |
| Old or other browser | outside supported matrix | page plus dismissible banner | stays dismissed for the session |

</frozen-after-approval>

## Code Map

All paths are under `sources/forge-first-project/` (separate git repo, branch `main`, one commit, only `README.md`). Greenfield: nothing to reuse. Work on branch `userstory/ff-9-run-game-one-command`, never on `main`.

## Tasks & Acceptance

**Execution:**
- [x] `package.json`, `.nvmrc`, `tsconfig.base.json`, `.gitignore`, `.env.example` -- workspaces and scripts `setup`, `start` (builds the game first), `dev`, `test`, `build` -- one-command run
- [x] `scripts/check-node.mjs`, `scripts/setup.mjs` -- version check before anything else, database folder, migrations, `.env` from `.env.example` -- setup
- [x] `apps/api/src/{config,app,server}.ts`, `apps/api/src/db/*`, `apps/api/drizzle/*` -- Fastify, `/api/health`, static game build, PGlite client, first migration (one `app_meta` table) -- API base
- [x] `packages/shared`, `packages/game-data`, `apps/admin` -- minimal placeholder packages -- layout for later stories
- [x] `apps/game/src/{main.tsx,App.tsx,theme.css}` -- Vite + React shell with a game title placeholder; define tokens `TK1` `TK2` `TK3` `TK4` `TK5` `TK6` `TK7` `TK8` `TK9` `TK10` from DESIGN.md -- shell
- [x] `apps/game/src/device/*` -- device notice `K1.1` `K1.2`, reacting to resize -- viewport rule
- [x] `apps/game/src/browser/*` -- support check with minimum versions in one table, banner `K2.1` `K2.2` `K2.3`, dismissal kept in `sessionStorage` -- browser rule
- [x] `vitest.config.ts`, `**/*.test.ts(x)` -- cover every matrix row and database isolation -- test base
- [x] `README.md` -- install Node 24.19.0, `npm install`, `npm run setup`, `npm start` -- written steps

**Acceptance Criteria:**
- Given the pinned Node.js, when the written steps are followed, then the game page opens at a localhost address.
- Given a fresh clone, when tests run, then the game database folder is neither created nor changed.

## Design Coverage

| Row | Execution step |
|-----|----------------|
| `K1.1` | T6 |
| `K1.2` | T6 |
| `K2.1` | T7 |
| `K2.2` | T7 |
| `K2.3` | T7 |
| `TK1` | T5 |
| `TK2` | T5 |
| `TK3` | T5 |
| `TK4` | T5 |
| `TK5` | T5 |
| `TK6` | T5 |
| `TK7` | T5 |
| `TK8` | T5 |
| `TK9` | T5 |
| `TK10` | T5 |

## Implementation Notes

- Do not commit or push in any repository; the user approves commits. `baseline_commit` belongs to `sources/forge-first-project`.
- Design deviation: Login page and Mode Select, unsupported-browser banner (EXPERIENCE.md, Responsive & Platform) — neither page exists yet, so the banner sits on the shell page; FF-10 moves it.
- Design deviation: `K2.3` — the dismissal is kept in `sessionStorage`, which is per tab, while EXPERIENCE.md says dismissed for the rest of the browser session.
- Added beyond the plan: `apps/api/src/db/lock.ts` refuses a second process on one database folder, because PGlite allows it and the data can be damaged.
- Setup, server and lock tests use temporary on-disk PGlite folders; other tests are in memory. The game database folder is never opened.
- Verified after review patches: `npm test` 47 passed, `npm run build`, `npm run setup`, `npm start` with `/` and `/api/health` answering.
- Design Auditor checked: K1, K2, TK1, TK2, TK3, TK4, TK5, TK6, TK7, TK8, TK9, TK10 — forge-first-project/.env.example@e231aa2eeda9130280283a8e44491b9bf70adc8e, forge-first-project/.gitignore@c5de651066c8b178890e542b009cc298f76bed8d, forge-first-project/.nvmrc@60ade1ae01e833a5c291c47883bf26fb031f7727, forge-first-project/README.md@86eaad4f1c5dad35b4dc9ade83670f6064496bef, forge-first-project/apps/admin/README.md@9ef652b3bd8c6e193bd60421b80cb068f7222c0b, forge-first-project/apps/admin/package.json@fd2455ff46c015966c2ea450c5ac31d05cf9531b, forge-first-project/apps/api/drizzle.config.ts@3c6eab9399ba16092b0348e497824c3e8d62c05f, forge-first-project/apps/api/drizzle/0000_init.sql@33d93e74e3fbbdbea5a09d7924cfd30ca58c8da9, forge-first-project/apps/api/drizzle/meta/0000_snapshot.json@d577b984ebf9c47e89f1cc6a0227f32b5b263b54, forge-first-project/apps/api/drizzle/meta/_journal.json@091820266995e56f5351db3e63b05c2f2c16fe60, forge-first-project/apps/api/package.json@8fd89aa0aa284b64f182f31ea27533aa2beb2d38, forge-first-project/apps/api/src/app.test.ts@d18572b0207a0bbfa606ee8491ac7d87ed5d6159, forge-first-project/apps/api/src/app.ts@505102dfa9a0292ae227b3e1a1b988c7678073f3, forge-first-project/apps/api/src/config.ts@9d4f98fb0199a49bce5c75567e028bc6d2386d3e, forge-first-project/apps/api/src/db/client.ts@aa2701d6b180813f0b1fa29abfbf88d4e691317d, forge-first-project/apps/api/src/db/lock.ts@17488f36f2f76a4cd18f6aec1090567252c276b9, forge-first-project/apps/api/src/db/schema.ts@d3a6586fd2d9275bc58c22cacf5117fb285ab3c2, forge-first-project/apps/api/src/server.test.ts@38302ab2eb1d6809e2cd76e409ae3492c1db3607, forge-first-project/apps/api/src/server.ts@446d7d7e4bcdedf0da2ad078b14fe46e49f9d084, forge-first-project/apps/api/tsconfig.json@cd304853910f2a6f31d44d528513499b0c23e4c6, forge-first-project/apps/game/index.html@42b5513936d5d4258b1f9c15f7ad80b829ffb74e, forge-first-project/apps/game/package.json@98cb3960cace5bdefb4d770f840104e99d13651e, forge-first-project/apps/game/src/App.test.tsx@6e9b40aaab44a2871a92cf511547f2c17242a688, forge-first-project/apps/game/src/App.tsx@617beaa6d1664a87dc9bba5671b32b60404dc296, forge-first-project/apps/game/src/browser/BrowserBanner.tsx@859722aa3c286e236e1c2fd2e3e74f1e722fe7d0, forge-first-project/apps/game/src/browser/browserSupport.test.ts@50c62ce8e35fe4fabd1d82fc4782c03c3999923d, forge-first-project/apps/game/src/browser/browserSupport.ts@1f895e0110396822747ce4cca8da65ebdb83727a, forge-first-project/apps/game/src/device/DeviceGate.tsx@313f838cc7f43a4ff1aa51e719fcdf5cfc829fbf, forge-first-project/apps/game/src/device/deviceSupport.ts@dd55792298d96975f1d1cc03aba6c32709f92ec1, forge-first-project/apps/game/src/main.tsx@bc1ef643d8fa8853adf34fdea2e8fb23c25732d0, forge-first-project/apps/game/src/strings.ts@1f3568647802f4bf697d53a8539ff2928785bc18, forge-first-project/apps/game/src/theme.css@974b68e347a14a20e0c99ed0acd269646068c62c, forge-first-project/apps/game/tsconfig.json@8e442b0c8c79416edad7cdfe785d854d69c868e7, forge-first-project/apps/game/vite.config.ts@371545bb8523b242e8e00b26369ed9832c779096, forge-first-project/package-lock.json@292ab6589fc5b26ed8614daf11fa81bcfca1c7bf, forge-first-project/package.json@31da125c73339002948cf99b15740df141d51a83, forge-first-project/packages/game-data/package.json@b412206372b766c9490b3cb36a1a324ac3d03808, forge-first-project/packages/game-data/src/index.ts@02bf64a482c3c12e3f95a775e646d3bba78c6ce2, forge-first-project/packages/shared/package.json@8bd134f5a86e1fb94734851888dd54efa6cbc2b4, forge-first-project/packages/shared/src/index.ts@bec1e25fecb58d24b190d916e21f74627796ddb0, forge-first-project/scripts/check-node.mjs@7cea8fed4e0101318618e8615a14010604a5ac27, forge-first-project/scripts/dev.mjs@c88ad145f3a961935b39f8a1f30b0fdb19d52228, forge-first-project/scripts/run-setup.mjs@3bf8192395034d9ac685c8d21a01086d31555ae0, forge-first-project/scripts/setup.mjs@e07d910aeea2372fc40431d0386b4bfecd5df6e0, forge-first-project/scripts/setup.test.ts@f563734ffb37468df2e5ec47d674afbd9fb16557, forge-first-project/tsconfig.base.json@9eca7f362338df15a04aa172c4a760bb81f95a29, forge-first-project/tsconfig.json@a40cb837759d0f2ff110d250280e19df68b72099, forge-first-project/vitest.config.ts@d560c7e799608d579206b481a20db6f0aba62cfd, _bmad-output/userstory/planning-artifacts/design/DESIGN.md@e2d980a46c9b6474c094fa00b38aea1d274688c2 (bmad-build, run 2026-12-24T11:35)

## Spec Change Log

## Review Triage Log

| Source | Finding | Verdict | Route / evidence |
|---|---|---|---|
| design | Shell page with game title has no DESIGN.md row | low | design-file: Design stage update (bmad-ux) of FF-9 DESIGN.md, add the placeholder shell page under Components |
| design | Banner on shell page, not Login / Mode Select | low | open design deviation recorded; those pages do not exist yet |
| design | Dismissed banner returns in a new tab | low | open design deviation recorded; spec names sessionStorage |
| gap | Handheld media query not pinned by tests | low | patch |
| gap | Page staying mounted under the notice untested | low | patch |
| gap | matchMedia change subscription untested | low | patch |
| gap | No test runs server.ts | medium | patch |
| gap | Direct run of check-node.mjs untested | medium | patch |
| gap | Environment over .env untested | low | patch |
| gap | Non-GET 404 untested | low | patch |
| gap | Health check database failure untested | low | patch |
| gap | Most excluded browsers untested | low | patch |
| gap | Dev proxy and launcher unchecked | low | defer: developer tooling |
| gap | Stale-lock recovery not atomic | low | reject: needs two starts within microseconds, fix adds complexity |
| blind | Server starts on an unmigrated database | medium | patch: server.ts opened and served without migrating |
| blind | Missing-setting advice can loop | low | patch |
| blind | Generic variable names override .env | low | reject: unlikely; fix changes the config names |
| blind | Wildcard or IPv6 HOST breaks proxy and printed address | low | reject: default is localhost; fix adds branching |
| blind | DEV_PORT not validated | low | reject: developer only, Vite prints the port |
| blind | npm run dev stays up when the API fails | low | reject: the error is printed; fix adds a pre-check |
| blind | Processes killed without cleanup | low | reject: stale lock of a dead process is ignored |
| blind | Lock race on a stale lock | low | reject: same as the gap finding on the lock |
| blind | Reused PID blocks startup | low | reject: the message names the file to delete |
| blind | Unanchored data/ in .gitignore | low | patch |
| blind | Exact Node version not enforced at npm install | low | reject: setup, start and dev stop on a wrong version |
| blind | Touch-laptop test sets an unread property | low | patch |
| blind | Startup code untested | medium | patch: same as the server.ts and check-node findings |
| blind | Startup errors show as stack traces | low | reject: the message is in the output |
| edge | Lock read before PID written or reclaimed twice | low | reject: same as the lock findings |
| edge | Unmigrated database at start | medium | patch: same as the blind finding |
| edge | Listen failure leaves database open and lock file | low | reject: the lock of a dead process is ignored |
| edge | SIGHUP or double signal | low | reject: unlikely |
| edge | dev.mjs starts Vite with a dead API | low | reject: same as above |
| edge | Child killed by signal reports success | low | reject: unlikely, developer only |
| edge | Signals not forwarded to dev children | low | reject: unlikely |
| edge | Wildcard or IPv6 HOST | low | reject: same as above |
| edge | DEV_PORT invalid or taken | low | reject: same as above |
| edge | Version check skipped through a junction | low | patch: one call |
| edge | Unlisted Chromium browsers get no banner | low | reject: rare, a list cannot be complete |
| edge | Very old Safari gets a blank page | low | reject: Safari below 14 cannot run the build at all |
| edge | Some tests use on-disk PGlite, not in memory | low | reject: temporary folders only; the folder check needs disk. Game database untouched |

## Design Notes

Login and Mode Select do not exist yet, so the banner sits on the shell page; FF-10 moves it to those pages. "Latest two major versions" cannot be computed offline: look up the current versions while implementing and keep them in one table. Default address: `http://localhost:3000`, from `.env`.

## Verification

**Commands (in `sources/forge-first-project`):**
- `npm install && npm run setup` -- expected: success, database folder and `.env` created
- `npm test` -- expected: all pass
- `npm run build` -- expected: no type errors
- `npm start` -- expected: `/` and `/api/health` answer on localhost

**Manual checks:**
- In a browser: shell at 1280×720 and above, device notice below it.
