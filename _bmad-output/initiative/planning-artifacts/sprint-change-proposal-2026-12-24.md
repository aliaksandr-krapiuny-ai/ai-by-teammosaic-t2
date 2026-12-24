---
approved: true
---

# Sprint Change Proposal — run without Docker, free hosting as a second step (FF-1)

Date: 2026-12-24. Status: approved 2026-12-24. Mode: batch.

## 1. Issue Summary

**Trigger:** new stakeholder requirement, raised before any code or story exists. The team wants a simpler local setup than Docker Compose (a plain local installation), and later the game on free hosting.

**Decisions given for this change (2026-12-24):**

- Release 1 stays local; it runs without Docker.
- Free hosting is a second step, after the first playable version.
- The hosted game is open to anyone.
- The product owner agrees with the change.

**Evidence:** ADR3, ADR10, ADR12, ADR13 and ADR14 name Docker Compose. `sources/forge-first-project` holds only a README, so no code is affected.

## 2. Impact Analysis

| Area | Impact |
|---|---|
| Epics FF-3…FF-8 | No scope change, no new or removed Epic, same order. "Run with one command" (FF-3) stays true. No tracker update needed. |
| Stories | None exist yet. |
| PRD | Release 1 scope unchanged. New decisions D-35, D-36; new open question OQ-18; gate of the Public Release (§9.1) adjusted. |
| Architecture | ADR1, ADR3, ADR8, ADR10, ADR12, ADR13, ADR14 reworded. Stack unchanged: Node.js, TypeScript, PostgreSQL, Mailpit. |
| UX (`EXPERIENCE.md`) | No change: the test inbox stays in Release 1. The hosted step needs a Design stage update later (bot check, real email). |
| Decomposition index | One sentence mentions Docker Compose. |
| CI, infrastructure | None exist yet. |

**Checklist:** 1.1 N/A (no story), 1.2–1.3 done; 2.1–2.5 done, no Epic change; 3.1–3.4 done; 4.1 viable, 4.2 not viable (nothing to roll back), 4.3 viable for the hosting step only; 5.1–5.5 done; 6.3 approved; 6.4 N/A (no sprint-status.yaml).

## 3. Recommended Approach

**Direct adjustment.** Remove Docker now; record hosting as the Public Release, which the PRD already defines, and plan its work when the first playable version exists.

- Effort: low (documents only). Risk: low for the local setup.
- Trade-off: without Docker each machine installs Node.js, PostgreSQL and Mailpit itself, so setups can differ. Mitigation: pinned versions and written setup steps.
- Hosting risk: medium to high. "Open to anyone" means the whole Public Release package applies before opening: bot check, per-IP limits, real email delivery, HTTPS, legal review, asset-originality and cultural-sensitivity reviews.
- Timeline: no change to Release 1. The hosting step adds work that is not yet estimated.

## 4. Detailed Change Proposals

### PRD (`prd-FF-1/prd.md`)

**P1. §11.1, add after D-34:**

> | D-35 | Release 1 runs without Docker: Node.js, PostgreSQL and the mail catcher are installed directly on the machine. | 2026-12-24 | Change proposal 2026-12-24 |
> | D-36 | The Public Release runs on free-tier hosting, is open to anyone, and may follow the first playable version without waiting for all of Release 1. All its launch gates still apply before it opens. | 2026-12-24 | Change proposal 2026-12-24 |

**P2. §9.1, "Release 1 goal and exit criteria", Public Release bullet:**

- OLD: `Its gates are the Release 1 exit criteria (§9.1), OQ-15b and OQ-16.`
- NEW: `Its gates are its launch gates (D-26), OQ-15b, OQ-16 and OQ-18, and QA of the features it contains with no open critical or high bugs; it does not wait for the whole of Release 1 (D-36).`
- Why: hosting was requested after the first playable version.

**P3. §11.2, add:**

> - **OQ-18 (free hosting):** Free tiers sleep when idle and stop at their limits. Which values replace NFR-REL-2 (99.5%) and the response-time targets while hosting is free? Does Vention allow personal data of players on a free third-party service, in an EU region? *Blocks the Public Release, not Release 1.*

### Architecture (`architecture/initiative-architecture.md`)

**A1. Summary**, add a paragraph: `**Change (2026-12-24):** Release 1 runs without Docker (PRD D-35). The hosted Public Release uses free-tier hosting (D-36).`

**A2. ADR1 rationale:** `it runs as a few containers on one machine (ADR3)` → `it runs as a few processes on one machine (ADR3)`.

**A3. ADR3 decision:**

- OLD: `Node.js + TypeScript API, PostgreSQL and the static game and Admin apps run with Docker Compose on one machine and are reached at localhost. Cloud hosting is out of scope for Release 1.`
- NEW: `Node.js + TypeScript API, PostgreSQL and the static game and Admin apps run directly on one machine, without Docker, and are reached at localhost. PostgreSQL and Node.js are installed natively in pinned versions; the API serves the built game and Admin apps; one script starts the app and the mail catcher. All addresses and secrets come from configuration (environment variables), so a free-tier host can be used for the Public Release. Cloud hosting is out of scope for Release 1.`
- Rationale, OLD: `Docker Compose gives a one-command, reproducible setup on a laptop or demo machine with the same stack a later hosted release would use.` NEW: `A plain local installation is simpler for the team (2026-12-24). Pinned versions and written setup steps keep machines alike, and PostgreSQL stays the same when hosted.`

**A4. ADR8 decision:** `served locally by the game app's container` → `served locally by the API process`. Rationale: `served by the game app itself` → `served by the application itself`.

**A5. ADR10 decision:** `that runs in the Docker Compose setup` → `installed on the same machine (a single executable)`.

**A6. ADR12 decision:** `plus the Docker Compose setup at its root` → `plus the setup and start scripts and an example configuration file at its root`.

**A7. ADR13 decision:** `delivered as a local Docker Compose setup (ADR3)` → `delivered as a local installation (ADR3)`. Add: `The Public Release follows as a second step on free-tier hosting (PRD D-36); the provider is chosen then, after checking current limits.`

**A8. ADR14 decision:** `through the local configuration of the Docker Compose setup` → `through local configuration`.

### Decomposition (`decomposition/index.md`)

**E1.** `The local Release 1 setup (Docker Compose, repository)` → `The local Release 1 setup (native installation scripts, repository)`.

## 5. Implementation Handoff

**Scope: moderate.** No replan of Release 1; the backlog gets a later hosting step.

| Who | What |
|---|---|
| This session, after approval | Apply P1–P3, A1–A8, E1. |
| Dev team, first story of FF-3 | Setup and start scripts, pinned versions, example configuration, setup instructions. |
| Product owner | Answer OQ-18, OQ-15b, OQ-16 before the hosted game opens. |
| PM / architect, when the first playable version exists | Plan the Public Release work (provider, bot check, per-IP limits, email delivery, HTTPS, Design stage update). |

**Success criteria:** the planning documents no longer require Docker for Release 1; a new machine can start the game from written steps; no address or secret is hard-coded.
