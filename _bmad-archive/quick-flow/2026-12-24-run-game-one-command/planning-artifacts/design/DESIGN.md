---
name: "FF-9 — Run the game on one machine with one command"
description: "Look of the unsupported device notice and the unsupported browser banner, with the base style they rest on."
colors:
  surface-base: '#0F1530'
  surface-raised: '#1C2547'
  text-primary: '#F5F7FF'
  accent: '#FFD166'
typography:
  title:
    fontFamily: 'system-ui, sans-serif'
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.3
  body:
    fontFamily: 'system-ui, sans-serif'
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
rounded:
  md: 8px
spacing:
  '1': 8px
  '2': 16px
  '3': 32px
components:
  notice-screen:
    backgroundColor: '{colors.surface-base}'
    padding: '{spacing.3}'
  notice-message:
    textColor: '{colors.text-primary}'
    typography: '{typography.title}'
  browser-banner:
    backgroundColor: '{colors.surface-raised}'
    borderColor: '{colors.accent}'
    padding: '{spacing.2}'
    rounded: '{rounded.md}'
  banner-message:
    textColor: '{colors.text-primary}'
    typography: '{typography.body}'
  banner-dismiss:
    textColor: '{colors.text-primary}'
    typography: '{typography.body}'
    padding: '{spacing.1}'
    focusColor: '{colors.accent}'
status: final
updated: 2026-12-24
completeness_pass: "2026-12-24T11:11:47Z"
sources:
  - path: _bmad-output/initiative/planning-artifacts/design/EXPERIENCE.md
    hash: 5748e21eecec95858189a5aa2974f309f7a4812c
---

## Components

Mock: [ff-9-states.html](mockups/ff-9-states.html). This file wins on conflict.

### K1 Unsupported device notice — shown

- `K1.1` **Screen** — plain full-viewport container, background `{colors.surface-base}`, padding `{spacing.3}`, content centered — (new)
- `K1.2` **Message** — plain heading, `{typography.title}`, `{colors.text-primary}`, centered — (new)

### K2 Login page and Mode Select — unsupported browser banner

- `K2.1` **Banner** — plain bar across the top of the page, background `{colors.surface-raised}`, `{colors.accent}` border, `{rounded.md}`, padding `{spacing.2}`; pushes content down and covers nothing — (new)
- `K2.2` **Message** — plain text, `{typography.body}`, `{colors.text-primary}` — (new)
- `K2.3` **Dismiss** — plain button with a cross, accessible name "Dismiss", `{typography.body}`, `{colors.text-primary}`, padding `{spacing.1}`, `{colors.accent}` focus ring — (new)

## Brand & Style

Calm and readable: a dark night-sky base with one warm accent, suitable for a general audience of 16+. It stays neutral between the three holiday modes; their skins are decided later.

## Colors

- `TK1` **Page background** — new token `surface-base` → `#0F1530`
- `TK2` **Banner background** — new token `surface-raised` → `#1C2547`
- `TK3` **Text** — new token `text-primary` → `#F5F7FF`
- `TK4` **Accent for the banner border and focus ring** — new token `accent` → `#FFD166`

## Typography

- `TK5` **Notice message** — new token `title` → `system-ui, sans-serif` 28px / 600 / 1.3
- `TK6` **Banner text** — new token `body` → `system-ui, sans-serif` 16px / 400 / 1.5

## Layout & Spacing

- `TK7` **Small gap** — new token `spacing.1` → 8px
- `TK8` **Banner padding** — new token `spacing.2` → 16px
- `TK9` **Screen padding** — new token `spacing.3` → 32px

## Shapes

- `TK10` **Banner corners** — new token `rounded.md` → 8px
