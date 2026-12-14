# Design level check

Decides whether the work of a delivery flow (a Full, Quick or OpenSpec Flow) has a Design stage, and
which design layer it needs. Every step that decides on a Design stage applies this rule.

## Input

What the calling step gives: the ticket (its summary and description, acceptance criteria included),
the flow's PRD or spec when there is one, and what the user said in this conversation. Read no code.

## The levels

Judge what the work changes on the screens a user sees:

- **Behavior:** what a screen shows, its states and its flows, for example a new screen, state,
  message or step, or a change in what happens when the user acts. A change of copy or wording
  (voice) or of accessibility is at this level too. The work needs `EXPERIENCE.md`, then
  `DESIGN.md`. Work that changes behavior and components is at this level.
- **Components or tokens only:** which design-system components, variants, props or tokens build a
  screen, while what it shows and how it behaves stay the same, for example a component variant
  swapped, a color or spacing token changed, or a new shared component with no screen of its own.
  The work needs `DESIGN.md` alone.
- **Neither:** as in most small fixes and bugs, for example logic, an API, data, a build or config
  change, or a fix that makes a screen work as it is already meant to. The work has no Design stage.

## The order of the layers

Behavior needs `EXPERIENCE.md` first, then `DESIGN.md`, unless an `EXPERIENCE.md` in the work's own
`design/` folder (the PBI's or the OpenSpec change's) or a parent's already describes the changed
behavior, so that `DESIGN.md` comes alone; the design skill that the Design stage runs (`bmad-ux`
or `vention-ux-ui-spec`) keeps that order.

## Deciding the level

Decide alone when the ticket and its context settle the level. Ask only when the level is really
unclear, for example for a thin ticket such as "Improve the report". Then ask this one question with
its three options in the user's language, the language the user writes in this conversation: as
written below, or as a faithful translation of the question and its three options into that
language, adding and dropping nothing. Ask nothing else about the Design stage:

- Question: `"Does this change how a screen behaves, or which components and tokens it uses?"`
- Options (choice only, no freeform):
  - `It changes how a screen behaves`
  - `It changes only components or tokens`
  - `Neither`

The answer is the level: behavior, components or tokens only, or neither.

In a headless, auto-confirm or other unattended run, ask nothing. When the level is unclear there,
start no design skill, go no further on the route, and say in one line that the level needs the
user's answer to the question above.

## The stage is required

When the work needs a layer, the Design stage is required. No step offers to skip it, calls it
optional or names another skill to run it some other way.

When the work needs no layer, no design skill starts, and nothing is asked about Design.

## Nothing is recorded

No field of the flow record (`flow.json` or a sibling record) records the level. Each skill that
needs it decides it again from the context, with this rule.

This rule sets nothing about who writes either layer. A team customization can add its own process.
