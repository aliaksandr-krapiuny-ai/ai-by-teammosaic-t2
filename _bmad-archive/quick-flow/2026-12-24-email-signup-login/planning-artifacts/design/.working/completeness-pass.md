Run start: 2026-12-24T12:20:38Z

- K1 Login page — default: compared: ticket, EXPERIENCE.md; no design address
- K2 Login page — error: compared: ticket, EXPERIENCE.md; no design address
- K3 Login page — unsupported browser banner: compared: ticket, EXPERIENCE.md; no design address
- K4 Registration form — default: compared: ticket, EXPERIENCE.md; no design address
- K5 Registration form — field errors: compared: ticket, EXPERIENCE.md; no design address
- K6 Mode Select — placeholder: compared: ticket, EXPERIENCE.md; no design address

## Findings

- F1 (high) K1 Login page: no busy-on-submit state for `K1.5` Log in. EXPERIENCE.md § State Patterns (Login page) and § Component Patterns (Forms) require busy state and double-submit block; only Register `K4.5` has it. Fix: add to `K1.5` the same busy wording as `K4.5`.
- F2 (medium) K5 Registration form: the duplicate-email message (ticket AC 2, "An account with this email already exists — log in or reset your password.") has no stated place. `K5.1` covers a field error only by implication. Fix: say it shows under the Email field (or as a form error like `K2.1`).
- F3 (medium, rubric category 2) K3 `K3.1`: carries a code path `apps/game/src/browser/BrowserBanner.tsx` while there is no inventory; by the letter of category 2 a code path is high without one. Rated medium here: the path is real (checked in the local clone, ref not fetched) and reuses the FF-9 banner. Fix: keep with a decision, or mark as category 2 asks.
- F4 (low) K1, K4, K5, K6: several text parts name no typography or color (field labels and input text color, button text, `K4.6`, `K5.1`). Buttons and inputs do not inherit the body font by default. Fix: state `{typography.body}` for all controls.
- F5 (low) K4 `K4.5`: busy/disabled has no visual cue beyond being disabled (no label, spinner or style). Fix: name one.
- F6 (low) K1 Login page: EXPERIENCE.md Forms says "Password: show/hide toggle + policy hint" without naming the form; the ticket puts both on Registration only. `K1.4` has no toggle. Read as intended; confirm.

## Contrast (WCAG 2.1 AA)

Text needs 4.5:1, control borders and focus ring 3:1. All used pairs pass; no finding. Panel against page (1.2:1) is decorative.

- text-primary #F5F7FF: 16.77 on #0F1530, 13.97 on #1C2547
- text-muted #C3CAE0: 10.98 on #0F1530, 9.14 on #1C2547
- border-control #8B96BF: 6.16 on #0F1530, 5.13 on #1C2547
- error #FF9B94: 8.86 on #0F1530, 7.38 on #1C2547
- accent #FFD166: 12.45 on #0F1530, 10.37 on #1C2547
- on-accent #0F1530 on accent #FFD166: 12.45

## Out of scope, not findings

Google button, Forgot password, 16+/terms and legal links, verify banner, rate limits, idle logout.

## Settled

F1 fixed: busy state on K1.5
F2 fixed: duplicate email under Email field (K5.1)
F3 kept: K3.1 reuses the existing banner file at origin/main
F4 fixed: typography and colors named
F5 fixed: busy state shows an ellipsis
F6 kept: ticket asks show/hide on registration only
