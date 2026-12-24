---
name: "FF-12 — Reset a forgotten password"
description: "Look of the Forgot password page, Set new password page and the reset variant of Link expired."
colors: {}
status: final
updated: 2026-12-24
completeness_pass: "2026-12-24T13:26:50Z"
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
  - path: _bmad-archive/quick-flow/2026-12-24-email-signup-login/planning-artifacts/design/DESIGN.md
    hash: 41520927cd52a6d0d6029f6fd2b9f4d4f17bedfd
  - path: _bmad-archive/quick-flow/2026-12-24-verify-email-address/planning-artifacts/design/DESIGN.md
    hash: 525936437befba3805be33ea929e5e357080eae8
---

## Components

No new tokens: every part uses the tokens FF-9 and FF-10 put into `theme.css`. Every control shows the FF-10 focus ring. Page headings are `{typography.title}`-family plain headings inside the panel.

### Login page — forgot link

- `K1.1` **Forgot password?** — `link`, under the Log in button, beside Register — (new)

### Forgot password — form

- `K2.1` **Screen, title and panel** — as FF-10 `K1.1`–`K1.3` — `apps/game/src/pages/parts.tsx`
- `K2.2` **Heading** — "Forgot password", plain heading, `{colors.text-primary}` — (new)
- `K2.3` **Email field** — `text-field` with a visible label, field error as FF-10 `K5.1`, filled in when coming from Link expired — `apps/game/src/pages/parts.tsx`
- `K2.4` **Send reset link** — `button-primary`, full panel width, busy state as FF-10 `K1.5` — (new)
- `K2.5` **Back link** — `link` "Log in" (with a session: "Continue") — (new)

### Forgot password — confirmation

- `K3.1` **Confirmation** — plain heading-size text, takes focus: "If an account exists for this email, we've sent a reset link." — (new)
- `K3.2` **Inbox note** — plain text "Email sent to the test inbox on this computer.", `{colors.text-muted}`, always shown with `K3.1` — (new)
- `K3.3` **Back link** — as `K2.5` — (new)

### Set new password — form

- `K4.1` **Heading** — "Set new password", as `K2.2` — (new)
- `K4.2` **New password field** — `text-field`, label "Password", with the FF-10 Show/Hide `button-secondary` and the password hint — `apps/game/src/pages/parts.tsx`
- `K4.3` **Save new password** — `button-primary`, full panel width, busy state — (new)
- `K4.4` **Checking line** — plain text "Checking your link…" while the link is checked on load, `{colors.text-muted}` — (new)

### Set new password — policy errors

- `K5.1` **Field error** — as FF-10 `K5.1`, same messages as registration — `apps/game/src/pages/parts.tsx`

### Link expired — reset link

- `K6.1` **Message** — as FF-11 `K6.1` — `apps/game/src/pages/LinkExpiredPage.tsx`
- `K6.2` **Send a new link** — `button-primary` look on a link, full panel width — (new)

### Any reset page — request failed

- `K7.1` **Retry notice** — the FF-10 retry notice — `apps/game/src/pages/parts.tsx`
