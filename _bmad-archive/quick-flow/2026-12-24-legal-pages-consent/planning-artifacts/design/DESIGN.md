---
name: "FF-13 — Privacy Notice, Terms, age confirmation and Account menu"
description: "Look of the consent checkboxes, legal links, Account menu and the two legal pages."
colors: {}
spacing:
  legal-width: 720px
status: final
updated: 2026-12-24
completeness_pass: "2026-12-24T17:00:00Z"
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
  - path: _bmad-archive/quick-flow/2026-12-24-email-signup-login/planning-artifacts/design/DESIGN.md
    hash: 41520927cd52a6d0d6029f6fd2b9f4d4f17bedfd
  - path: _bmad-archive/quick-flow/2026-12-24-reset-forgotten-password/planning-artifacts/design/DESIGN.md
    hash: f7fbe8f2ffcd720395abeb8051d82647b01bd3a0
  - path: _bmad-archive/quick-flow/2026-12-24-run-game-one-command/planning-artifacts/design/DESIGN.md
    hash: e2d980a46c9b6474c094fa00b38aea1d274688c2
  - path: _bmad-archive/quick-flow/2026-12-24-verify-email-address/planning-artifacts/design/DESIGN.md
    hash: 525936437befba3805be33ea929e5e357080eae8
---

## Components

No component library. Colors, type, spacing and corners are the tokens already in `theme.css`; one width token is new. Every control and link shows the FF-10 focus ring.

### Registration form — consent

- `K1.1` **Age confirmation** — native checkbox with its label to the right, "I am 16 or older.", `{typography.body}`, `{colors.text-primary}`, checked mark `{colors.accent}`; below Display Name, unchecked at first — (new)
- `K1.2` **Terms and Privacy acceptance** — as `K1.1`, "I accept the Terms of Use and Privacy Notice.", unchecked at first — (new)
- `K1.3` **Legal links** — `K3.1` between `K1.2` and the Register button — (new)

### Registration form — consent errors

- `K2.1` **Field error** — as FF-10 `K5.1`, directly under its checkbox and linked to it: "Confirm that you are 16 or older." and "Accept the Terms of Use and Privacy Notice to register." — `apps/game/src/pages/parts.tsx`

### Login page, Registration form, Account menu — legal links

- `K3.1` **Privacy Notice and Terms of Use** — two `link`s in one centred row, `{colors.accent}`, `{spacing.2}` apart, each opening a new tab; on the Login page at the foot of the panel — (new)

### Mode Select — Account menu closed

- `K4.1` **Account** — `button-secondary` "Account", where Log out was; it shows open or closed to assistive technology — (new)

### Mode Select — Account menu open

- `K5.1` **Menu** — a block under `K4.1` inside the panel, 1px `{colors.border-control}` border, `{rounded.md}`, `{spacing.2}` padding and gaps; it pushes the panel longer and covers nothing — (new)
- `K5.2` **Display Name** — plain text, centred, `{colors.text-primary}`, wraps — (new)
- `K5.3` **Data copy contact** — "Request a copy of your data" in `{colors.text-muted}`, the Admin address as a mail `link` under it — (new)
- `K5.4` **Legal links** — `K3.1` — (new)
- `K5.5` **Log out** — `button-secondary`, full menu width; disabled while the request runs — (new)

### Mode Select — log out failed

- `K6.1` **Retry notice** — the FF-10 retry notice, inside the menu above Log out — `apps/game/src/pages/parts.tsx`

### Privacy Notice and Terms of Use — page

- `K7.1` **Screen and title** — the game title above one `panel`, width `{spacing.legal-width}`, the page scrolls; no session needed and no difference with one — `apps/game/src/pages/parts.tsx`
- `K7.2` **Page heading** — "Privacy Notice" or "Terms of Use", `{typography.title}` — (new)
- `K7.3` **Draft note** — version and "Draft, not yet reviewed by legal", with the sentence that all Release 1 data is deleted when the MVP ends, `{colors.text-muted}` — (new)
- `K7.4` **Sections** — left-aligned subheadings (`{typography.body}`, semibold) with paragraphs and lists, `{colors.text-primary}` — (new)

## Layout & Spacing

- `TK1` **Legal page width** — new token `spacing.legal-width` → 720px
