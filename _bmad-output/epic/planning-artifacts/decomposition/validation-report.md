---
status: resolved
iteration: 1
validated_at: "2026-12-24T10:50:00Z"
parent_kind: "epic"
exit_conditions_met: true
---

# Validation Report - ai-by-teammosaic-t2 Decomposition (epic)

## Summary
- Parent-requirement coverage (Epic scope): 0 uncovered of 21 (7 FR checked by `vsdlc decomposition validate`, 14 NFR checked by review)
- Design slices (PBI children): 0 gaps (the design lists no slices)
- Extra IDs: 0
- Narrative: 6 gaps, all fixed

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

## Gaps
### G1 - Link expired had no next step for a logged-in visitor
- **Source:** narrative
- **Location:** ff-11-email-verification
- **Status:** fixed-iteration-1

### G2 - Landing messages depended on scores and moderation not yet built
- **Source:** narrative
- **Location:** ff-11-email-verification
- **Status:** fixed-iteration-1

### G3 - Test-inbox message missing on password reset
- **Source:** narrative
- **Location:** ff-12-password-reset
- **Status:** fixed-iteration-1

### G4 - Onboarding lacked legal links and recorded acceptance
- **Source:** narrative
- **Location:** ff-14-google-sign-in
- **Status:** fixed-iteration-1

### G5 - Keyboard and contrast rule missing for Account menu and dialog
- **Source:** narrative
- **Location:** ff-13-legal-pages-and-consent, ff-17-account-deletion
- **Status:** fixed-iteration-1

### G6 - Idle-logout story referred to work it does not depend on
- **Source:** narrative
- **Location:** ff-15-shared-machine-protections
- **Status:** fixed-iteration-1

## Observations
### O1 - Rate-limit values (5 per hour) are a proposed starting value; neither PRD nor architecture sets them.

## Iteration history
- Iteration 1 (2026-12-24T10:50:00Z): 6 gaps, all fixed
