---
name: "FF-10 — Register with email, log in, log out, protected pages"
description: "Look of the Login page, Registration form and placeholder Mode Select, with the form parts they add."
colors:
  text-muted: '#C3CAE0'
  border-control: '#8B96BF'
  error: '#FF9B94'
  on-accent: '#0F1530'
spacing:
  form-width: 360px
components:
  panel:
    backgroundColor: '{colors.surface-raised}'
    rounded: '{rounded.md}'
    padding: '{spacing.3}'
    width: '{spacing.form-width}'
  text-field:
    backgroundColor: '{colors.surface-base}'
    textColor: '{colors.text-primary}'
    borderColor: '{colors.border-control}'
    rounded: '{rounded.md}'
    padding: '{spacing.1}'
  button-primary:
    backgroundColor: '{colors.accent}'
    textColor: '{colors.on-accent}'
    rounded: '{rounded.md}'
    padding: '{spacing.1}'
  button-secondary:
    textColor: '{colors.text-primary}'
    borderColor: '{colors.border-control}'
    rounded: '{rounded.md}'
    padding: '{spacing.1}'
  link:
    textColor: '{colors.accent}'
  error-text:
    textColor: '{colors.error}'
status: final
updated: 2026-12-24
completeness_pass: "2026-12-24T12:20:38Z"
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
  - path: _bmad-archive/quick-flow/2026-12-24-run-game-one-command/planning-artifacts/design/DESIGN.md
    hash: e2d980a46c9b6474c094fa00b38aea1d274688c2
---

## Components

Base tokens not listed here (`surface-base`, `surface-raised`, `text-primary`, `accent`, `title`, `body`, `rounded.md`, `spacing.1`–`3`) are the ones FF-9 put into `theme.css`. Every control shows a 2px `{colors.accent}` focus ring with 2px offset.

### Login page — default

- `K1.1` **Screen** — plain full-viewport page, `{colors.surface-base}`, content centered — (new)
- `K1.2` **Game title** — plain heading, `{typography.title}`, `{colors.text-primary}` — (new)
- `K1.3` **Panel** — `panel`, `{colors.surface-raised}`, `{rounded.md}`, `{spacing.3}`, width `{spacing.form-width}` — (new)
- `K1.4` **Email field and Password field** — `text-field` with a visible label above; label and input text `{typography.body}`, `{colors.text-primary}` — (new)
- `K1.5` **Log in** — `button-primary`, full panel width, text `{typography.body}`, `{colors.on-accent}`; busy state keeps its size, is disabled (no double submit) and shows "…" after the label — (new)
- `K1.6` **Register** — `link`, `{typography.body}`, `{colors.accent}`, under the button — (new)

### Login page — error

- `K2.1` **Form error** — `error-text` above the fields, `{typography.body}`, announced; for rejected credentials the generic message only — (new)
- `K2.2` **Field error** — as `K5.1`, under Email or Password, for an empty or badly formed value: on submit, and for a filled Email field also on leaving it — (new)

### Login page — unsupported browser banner

- `K3.1` **Banner** — the FF-9 banner unchanged (bar across the top, message, dismiss), now on Login page and Mode Select — `apps/game/src/browser/BrowserBanner.tsx`

### Registration form — default

- `K4.1` **Screen, title and panel** — as `K1.1`–`K1.3` — (new)
- `K4.2` **Email, Password and Display Name fields** — `text-field` with a visible label above — (new)
- `K4.3` **Show or hide password** — `button-secondary` beside the Password field, `{typography.body}`, `{colors.text-primary}`, text "Show" or "Hide" — (new)
- `K4.4` **Password hint** — plain text under the field, `{typography.body}`, `{colors.text-muted}` — (new)
- `K4.5` **Register** — `button-primary`, full panel width; busy state as `K1.5` — (new)
- `K4.6` **Log in** — `link`, `{typography.body}`, `{colors.accent}`, back to the Login page — (new)

### Registration form — field errors

- `K5.1` **Field error** — `error-text` directly under its field, linked to it; `{typography.body}`, the field border becomes `{colors.error}`; the duplicate-email message is a field error under Email — (new)

### Mode Select — placeholder

- `K6.1` **Screen** — as `K1.1`, content in one `panel` — (new)
- `K6.2` **Display Name** — plain heading, `{typography.title}` — (new)
- `K6.3` **Log out** — `button-secondary`, `{typography.body}`, `{colors.text-primary}`; disabled while the request runs — (new)

### Failed request — Login, Registration, Mode Select, session check

- `K7.1` **Retry notice** — announced `error-text` "Something went wrong. Try again." with a `button-secondary` "Retry"; above the fields on Login and Registration (form input kept), above Log out on Mode Select — (new)
- `K7.2` **Session-check failure screen** — as `K1.1`, one `panel` holding only `K7.1`, shown when a protected page cannot check the session on load — (new)

## Colors

- `TK1` **Hint text** — new token `text-muted` → `#C3CAE0`
- `TK2` **Input and secondary button border** — new token `border-control` → `#8B96BF`
- `TK3` **Error text and invalid border** — new token `error` → `#FF9B94`
- `TK4` **Text on the primary button** — new token `on-accent` → `#0F1530`

## Layout & Spacing

- `TK5` **Form panel width** — new token `spacing.form-width` → 360px
