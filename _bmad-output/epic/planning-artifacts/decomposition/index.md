---
parent_kind: epic
parent_prd: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md"
parent_tracker_id: "FF-3"
parent_tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-3"
status: complete
approved: true
steps_completed:
  - step-01-gather-context-and-route
  - step-02-gate-and-plan
  - step-03-carve-children
  - step-04-validate-and-finalize
  - step-01-sync
last_updated: "2026-12-24T11:10:00Z"
completed_at: "2026-12-24T10:50:00Z"
source_documents:
  - path: "_bmad-output/initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md"
    kind: "epic-prd"
  - path: "_bmad-output/epic/planning-artifacts/architecture/player-accounts-login-and-privacy-architecture.md"
    kind: "epic-architecture"
  - path: "_bmad-output/initiative/planning-artifacts/architecture/initiative-architecture.md"
    kind: "initiative-architecture"
  - path: "_bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md"
    kind: "design"
created_at: "2026-12-24T10:38:13Z"

# STATUS DEFINITIONS (child_status[*].status) — this is the full set; never write a value outside it:
#   - pending: planned child, no child file carved yet
#   - in-progress: child file is being carved (step-03/step-04)
#   - approved: child file carved and self-checks passed, not yet synced to the tracker
#   - failed: carving or validation failed for this child
#   - published: child synced to the issue tracker by vention-decomposition-sync
# Transitions: pending -> in-progress -> approved | failed ; approved -> published
# (re-syncing an already-published child leaves it published).
child_status:
  "ff-9-local-run-skeleton":
    kind: pbi
    type: "User Story"
    order: 1
    output_file: "userstory-ff-9-local-run-skeleton.md"
    tracker_id: "FF-9"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-9"
    status: published
    covers: "NFR-COMP-1, NFR-COMP-2, NFR-REL-2"
  "ff-10-email-signup-and-login":
    kind: pbi
    type: "User Story"
    order: 2
    output_file: "userstory-ff-10-email-signup-and-login.md"
    tracker_id: "FF-10"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-10"
    status: published
    covers: "FR-1, FR-2, FR-5, NFR-PERF-3, NFR-SEC-1, NFR-SEC-2, NFR-PRIV-1, NFR-A11Y-1, NFR-EVO-2, NFR-EVO-3"
  "ff-11-email-verification":
    kind: pbi
    type: "User Story"
    order: 3
    output_file: "userstory-ff-11-email-verification.md"
    tracker_id: "FF-11"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-11"
    status: published
    covers: "FR-1"
  "ff-12-password-reset":
    kind: pbi
    type: "User Story"
    order: 4
    output_file: "userstory-ff-12-password-reset.md"
    tracker_id: "FF-12"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-12"
    status: published
    covers: "FR-4, NFR-SEC-2"
  "ff-13-legal-pages-and-consent":
    kind: pbi
    type: "User Story"
    order: 5
    output_file: "userstory-ff-13-legal-pages-and-consent.md"
    tracker_id: "FF-13"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-13"
    status: published
    covers: "FR-23, NFR-PRIV-3"
  "ff-14-google-sign-in":
    kind: pbi
    type: "User Story"
    order: 6
    output_file: "userstory-ff-14-google-sign-in.md"
    tracker_id: "FF-14"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-14"
    status: published
    covers: "FR-3, NFR-EVO-1"
  "ff-15-shared-machine-protections":
    kind: pbi
    type: "User Story"
    order: 7
    output_file: "userstory-ff-15-shared-machine-protections.md"
    tracker_id: "FF-15"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-15"
    status: published
    covers: "FR-2"
  "ff-16-abuse-controls":
    kind: pbi
    type: "User Story"
    order: 8
    output_file: "userstory-ff-16-abuse-controls.md"
    tracker_id: "FF-16"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-16"
    status: published
    covers: "FR-26, NFR-SEC-3"
  "ff-17-account-deletion":
    kind: pbi
    type: "User Story"
    order: 9
    output_file: "userstory-ff-17-account-deletion.md"
    tracker_id: "FF-17"
    tracker_url: "https://forge-first-project.youtrack.cloud/issue/FF-17"
    status: published
    covers: "FR-23, NFR-PRIV-2"
---

# Epic FF-3 — Player accounts, login and privacy

## Parent Reference

[Player accounts, login and privacy (FF-3)](../../../initiative/planning-artifacts/decomposition/epic-ff-3-player-accounts.md)

Delivery order: the first two stories give a running product; FF-4 (gameplay) can start after `ff-10-email-signup-and-login`.

## ff-9-local-run-skeleton — Run the game on one machine with one command (FF-9)

**Type:** User Story
**Depends on:** —

[pbi file](./userstory-ff-9-local-run-skeleton.md)

## ff-10-email-signup-and-login — Register with email, log in, log out, protected pages (FF-10)

**Type:** User Story
**Depends on:** ff-9-local-run-skeleton

[pbi file](./userstory-ff-10-email-signup-and-login.md)

## ff-11-email-verification — Verify the email address (FF-11)

**Type:** User Story
**Depends on:** ff-10-email-signup-and-login

[pbi file](./userstory-ff-11-email-verification.md)

## ff-12-password-reset — Reset a forgotten password (FF-12)

**Type:** User Story
**Depends on:** ff-11-email-verification

[pbi file](./userstory-ff-12-password-reset.md)

## ff-13-legal-pages-and-consent — Privacy Notice, Terms, age confirmation and Account menu (FF-13)

**Type:** User Story
**Depends on:** ff-10-email-signup-and-login

[pbi file](./userstory-ff-13-legal-pages-and-consent.md)

## ff-14-google-sign-in — Sign in with Google (FF-14)

**Type:** User Story
**Depends on:** ff-13-legal-pages-and-consent

[pbi file](./userstory-ff-14-google-sign-in.md)

## ff-15-shared-machine-protections — Log out idle Players on a shared computer (FF-15)

**Type:** User Story
**Depends on:** ff-10-email-signup-and-login

[pbi file](./userstory-ff-15-shared-machine-protections.md)

## ff-16-abuse-controls — Rate limits and Display Name filter (FF-16)

**Type:** User Story
**Depends on:** ff-11-email-verification, ff-12-password-reset

[pbi file](./userstory-ff-16-abuse-controls.md)

## ff-17-account-deletion — Delete my Account (FF-17)

**Type:** User Story
**Depends on:** ff-13-legal-pages-and-consent

[pbi file](./userstory-ff-17-account-deletion.md)

## Coverage

| Parent requirement | Covered by |
|---|---|
| FR-1 | ff-10-email-signup-and-login, ff-11-email-verification |
| FR-2 | ff-10-email-signup-and-login, ff-15-shared-machine-protections |
| FR-3 | ff-14-google-sign-in |
| FR-4 | ff-12-password-reset |
| FR-5 | ff-10-email-signup-and-login |
| FR-23 | ff-13-legal-pages-and-consent, ff-17-account-deletion |
| FR-26 | ff-16-abuse-controls |
| NFR-PERF-3 | ff-10-email-signup-and-login |
| NFR-SEC-1 | ff-10-email-signup-and-login |
| NFR-SEC-2 | ff-10-email-signup-and-login, ff-12-password-reset |
| NFR-SEC-3 | ff-16-abuse-controls |
| NFR-PRIV-1 | ff-10-email-signup-and-login |
| NFR-PRIV-2 | ff-17-account-deletion |
| NFR-PRIV-3 | ff-13-legal-pages-and-consent |
| NFR-COMP-1 | ff-9-local-run-skeleton |
| NFR-COMP-2 | ff-9-local-run-skeleton |
| NFR-REL-2 | ff-9-local-run-skeleton |
| NFR-A11Y-1 | ff-10-email-signup-and-login |
| NFR-EVO-1 | ff-14-google-sign-in |
| NFR-EVO-2 | ff-10-email-signup-and-login |
| NFR-EVO-3 | ff-10-email-signup-and-login |

## Open risks

- NFR-REL-2 (availability) applies only to the Public Release; it is listed under `ff-9-local-run-skeleton` for coverage only.
- The PRD leaves rate-limit values to architecture, which did not set them; `ff-16-abuse-controls` uses 5 per hour as a changeable starting value.
- Automatic removal of Accounts inactive for 24 months is not built: all Release 1 data is deleted when the MVP ends.
- Until `ff-13-legal-pages-and-consent` is done, registration asks for no age or Terms confirmation; development use only.
- Real Google sign-in needs a Google Cloud OAuth client before `ff-14-google-sign-in` can be checked by hand.

## Validation

- Parent-requirement coverage: 100% covered
- Ordering: passed
- Full details: [validation-report.md](validation-report.md)

## Next Steps

Published to the issue tracker as FF-9…FF-17 under FF-3.
