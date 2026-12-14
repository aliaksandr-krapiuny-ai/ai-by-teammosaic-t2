# Quick Flow route recommendation

Decides which route a Quick Flow recommends: `bmad-spec` first and then `bmad-build` once per
story, or `bmad-build` alone. A Quick Flow states it at its start when the work has no Design
stage, and when the Design stage ends. It only recommends. Either route stays open whatever it
says, and the user picks the one to run.

## Input

Only the ticket summary and the ticket description, including any acceptance criteria the
description carries. Read no code, no other ticket, no other tracker field and no planning
artifact, and ask nothing.

## The unit: one build task

One build task is one `bmad-build` session: it writes one spec and ships one reviewable change.
Count how many build tasks the ticket needs to reach its outcome.

## The criterion

Count with BMad's own scope criterion, quoted word for word from the *SCOPE STANDARD* of
`bmad-build` (bmad-method 6.12.0, `bmad-build/workflow.md`). `bmad-spec` offers its story breakdown
on the same test — when the input "reads as multiple independently shippable slices" — so the
recommendation agrees with both skills:

> - **Single goal**: One cohesive feature, even if it spans multiple layers/files. Multi-goal means >=2 **top-level independent shippable deliverables** — each could be reviewed, tested, and merged as a separate PR without breaking the others. Never count surface verbs, "and" conjunctions, or noun phrases. Never split cross-layer implementation details inside one user goal.
>   - Split: "add dark mode toggle AND refactor auth to JWT AND build admin dashboard"
>   - Don't split: "add validation and display errors" / "support drag-and-drop AND paste AND retry"

Apply it to the ticket:

- **Several build tasks** — the ticket is multi-goal by that criterion. A ticket that names phases
  or parts to be delivered one after another meets it.
- **One build task** — otherwise, and whenever the ticket is too thin to tell.

## The recommendation

- Several build tasks: recommend `bmad-spec`. It plans the work as one spec and, when asked, breaks
  it into stories; each story is then built with `bmad-build`.
- One build task: recommend `bmad-build`.

State the outcome with a short plain reason taken from the ticket, in the format the calling step
shows. Name no other route: `vention-help` names the other skill as the alternative. Do not name
the criterion above.

## What this does not replace

`bmad-build` still runs its own multi-goal check on either route. When it finds two or more goals
that could each ship on their own, it offers to split them. This recommendation uses the same
criterion but neither skips nor replaces that check, and it records nothing and stops nothing. It
is also not the story-size rubric, which sizes a change after it shipped.
