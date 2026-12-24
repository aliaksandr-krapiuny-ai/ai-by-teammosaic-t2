---
name: "FF-11 — Verify the email address"
description: "Look of the verify-email banner on Mode Select, the verification landing page and the Link expired page."
colors: {}
status: final
updated: 2026-12-24
completeness_pass: "2026-12-24T12:57:06Z"
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
  - path: _bmad-archive/quick-flow/2026-12-24-email-signup-login/planning-artifacts/design/DESIGN.md
    hash: 41520927cd52a6d0d6029f6fd2b9f4d4f17bedfd
---

## Components

No new tokens: every part uses the tokens FF-9 and FF-10 put into `theme.css`. Every control shows the FF-10 focus ring.

### Mode Select — unverified

- `K1.1` **Verify-email banner** — plain region inside the panel, under the Display Name, 1px `{colors.accent}` border, `{rounded.md}`, `{spacing.2}`; not dismissible — (new)
- `K1.2` **Banner message** — plain text "Verify your email to join the Leaderboard.", `{typography.body}`, `{colors.text-primary}` — (new)
- `K1.3` **Resend email** — `button-secondary`, `{typography.body}`; disabled while sending and during the cooldown — (new)

### Mode Select — email sent, cooldown

- `K2.1` **Status line** — plain text in the banner, announced politely, `{typography.body}`, `{colors.text-muted}`: "Email sent to the test inbox on this computer." after registration, "Email sent." after a resend — (new)
- `K2.2` **Cooldown note** — plain text "You can resend in Ns." counting down from 60, `{colors.text-muted}`; not announced on every tick; after a reload it appears on the next press of Resend, which the server refuses — (new)

### Mode Select — resend failed

- `K3.1` **Failure text** — `error-text`, announced; the button stays usable — (new)

### Verification landing — checking

- `K4.1` **Screen, title and panel** — as FF-10 `K1.1`–`K1.3` — `apps/game/src/pages/parts.tsx`
- `K4.2` **Checking line** — plain text "Checking your link…", `{colors.text-muted}` — (new)

### Verification landing — verified

- `K5.1` **Result message** — plain heading-size text, `{typography.title}`, `{colors.text-primary}`, takes focus — (new)
- `K5.2` **Onward link** — `button-primary` look on a link, full panel width: "Continue" (to Mode Select) with a session, "Log in" without — (new)

### Link expired

- `K6.1` **Message** — as `K5.1`, "This link has expired or was already used." — (new)
- `K6.2` **Onward link** — as `K5.2`: "Log in to resend" without a session, "Continue" with one — (new)
- `K6.3` **Resend hint** — for a logged-in unverified Player only, plain text "Resend the email from the banner on Mode Select.", `{colors.text-muted}` — (new)

### Verification landing — request failed

- `K7.1` **Retry notice** — the FF-10 retry notice — `apps/game/src/pages/parts.tsx`
