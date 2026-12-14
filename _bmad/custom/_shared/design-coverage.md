# Design coverage

How `bmad-build` and `bmad-build-auto` turn the PBI's `DESIGN.md` into planned work: every row in
the story's scope, a part or token bullet named only by its row id (§ Row ids of
`{project-root}/_bmad/custom/_shared/design-contract.md`), gets a step of the spec's Execution list,
and the `## Design Coverage` table shows which. A step names a row only by the whole id in
backticks: `` `S4.21` `` or `` `pay/S4.2` `` does not name `S4.2`. The Design Auditor checks the
same rows against the code (§ The four checks of
`{project-root}/_bmad/custom/_shared/design-review.md`).

## When it applies

Only when the story passed the start check of implementation
(`{project-root}/_bmad/custom/_shared/design-start-check.md`) with the PBI's own `DESIGN.md`
present, the one that rule names, and the spec takes the plan route (`route: 'dispatch'`) in
`bmad-build`, or is any spec of `bmad-build-auto`, which has no route field and no one-shot.
Otherwise, as for the level "neither" or a direct build with no flow, the spec has no table and this
rule adds nothing. A `bmad-build` one-shot spec (`route: 'oneshot'`) stays allowed and carries no
table; when it escalates to the plan route, the table is written then.

## The story's scope

- **A story record of a spec folder:** the states or `### <component>` headings it names, with every
  row under them.
- **The whole-PBI scope:** a build on the PBI's own ticket whose spec has no story record and no
  `stories/` folder beside it (a Quick Flow direct build): every built state and `### <component>`
  heading of `DESIGN.md`, with every row under them.
- **A story that names no heading:** map it to headings by its acceptance criteria and description.
- **Token bullets:** in scope when a part in scope names the token, or the story names it; in the
  whole-PBI case, every token bullet.
- An empty scope for a story that needs a design layer fails the READY review.

## The table

The spec gets a `## Design Coverage` section right after `## Tasks & Acceptance`, outside the
`<frozen-after-approval>` and `<intent-contract>` blocks:

```markdown
## Design Coverage

| Row | Execution step |
|-----|----------------|
| `S4.2` | T3 |
| `S5.1` | left out — story 3 |
```

- **Row:** one row id in backticks and nothing else; one row per id in scope, in `DESIGN.md` order.
- **Execution step:** `T<n>` for the n-th step under **Execution:**, counted from 1, or a left-out
  reason of § Left out. The step's own text names the row id; one step may name several ids. A step
  that does not name the id does not build the row, however close its topic.
- A row cell with more than one id, a range (`S4.1–S4.5`), a count, `every` or `all` is collapsed:
  each id it stands for gets a row of its own.
- The `## Design Coverage` section is left out of the token count of `bmad-build`'s split gate and
  of `bmad-build-auto`'s `oversized` warning.

### Left out

Only two reasons are allowed, with `—`, `-` or `:` after `left out`:

- `left out — story <id>`: another story of the same spec folder builds the row;
- `left out — not in this story's scope: <why>`.

In the whole-PBI scope (§ The story's scope), no row in scope, token bullets included, is left out,
by either reason: a part the code already builds still gets a step that names it.

`bmad-build` lists the left-out rows, with their reasons, in its CHECKPOINT 1 summary.

## Coverage in a review

The design coverage a review layer reads is a list of specs, `none` when empty:

- **A split spec:** when `{spec_file}` is the `SPEC.md` of a spec folder with a `stories/` folder
  beside it, `SPEC.md` itself when it has a `## Design Coverage` heading, then every story spec in
  `stories/` that has one, in story order: the order of the folder's `stories.yaml`, else file name
  order;
- **otherwise:** `{spec_file}` itself when it has that heading.

The tables of the list are read as one table: a row is in scope when any table of the list maps it
to a step, and left out only when every table holding it leaves it out with a reason. The deviation
lines of § Design deviations are read from the `## Implementation Notes` of `{spec_file}` and, for
a split spec, of every story spec in `stories/`, with a table or without.

## Design deviations

Neither build ever edits a design file: a `DESIGN.md`, an `EXPERIENCE.md`, a design index, a
`design-system-inventory.md` or an old-format UX document. Not in its plan, its code, a spec
amendment or a loopback, and not to apply a review finding: only the Design stage changes one,
`bmad-ux`, and `vention-design-index` for a design index. When the code departs from a design file
on purpose, or a design file would have to change to match the code, the build writes one deviation
line with its reason instead, in the spec's `## Implementation Notes`:

- **Approved:** ``- Design deviation: `<row>` — <reason>``, written only with the developer's yes.
- **Open:** ``- Open design deviation: `<row>` — <reason>``. An unattended run (`bmad-build-auto`, a
  headless run) writes this form, and an interactive run writes it until the developer says yes.
  Before its close, `bmad-build` asks the developer one question that lists its open lines; a yes
  turns each line it names into the approved form.

`<row>` is the `DESIGN.md` row id, table or none; a departure from an `EXPERIENCE.md` names its
screen and state, or its flow step, as that file writes them. A spec with no `## Implementation
Notes` gets the section first: right before `## Verification`, else before `## Auto Run Result`,
else at the end. A review patch that makes the code follow the row or state of an open line removes
that line, and the run's result lists it as reverted to the design by the review, with its row and
its reason, so the developer sees the departure that was undone.

The run's result lists every deviation line of the spec, one line each: `bmad-build` at its close,
`bmad-build-auto` under `## Auto Run Result`, on a line of its own apart from the deferred items.
The Design Auditor reads them as **Recorded deviations first** of § The four checks of
`{project-root}/_bmad/custom/_shared/design-review.md` says.

## Before code

When § When it applies holds, right before the first code edit of a run, `bmad-build` and
`bmad-build-auto` check the spec, also one that arrived `ready-for-dev` or `in-progress` and so
skipped the READY review: each row id in the story's scope, read from the current `DESIGN.md`,
needs a step under **Execution:** whose text names it, or a reason § Left out allows. When an id
has neither, edit no code and stop with one line naming each: `Design coverage: no Execution step
for <ids>.` `bmad-build` goes back to planning (step 2) to add the steps and the table rows, then
runs the READY review again; `bmad-build-auto` HALTs `blocked`, blocking condition
`design rows with no Execution step: <ids>`.

## The READY review

The table is part of the READY FOR DEVELOPMENT standard: the self-review of `bmad-build` (step 2,
item 5) and the READY-FOR-DEVELOPMENT GATE of `bmad-build-auto`. The spec fails it when:

- a row id in scope is missing from the table, or the section is missing;
- a row names no id of the current `DESIGN.md`, as stale;
- a row is `left out` with no reason, or a reason that § Left out does not allow, such as either
  reason in the whole-PBI scope;
- a row is collapsed (§ The table), reported once as collapsed, not also as stale;
- a row names a `T<n>` the spec does not have, or one whose text does not name the row id: read each
  mapped step, never only its number;
- the scope is empty.

The rows come from the current `DESIGN.md`, also when it changed after the table was written. Run it
again whenever `## Tasks & Acceptance` changes: a `bad_spec` amendment before step 3 re-derives the
code, a one-shot escalation to the plan route before step 2 item 6, and any renumbering of `T<n>`.

The run repairs the spec: it adds the missing rows, the steps that build them, or the reasons,
writes one row per id in place of a collapsed row, removes a stale row, maps each row left out in
the whole-PBI scope to a step, and remaps a row on a step that does not name it, or leaves it out
with a reason. `bmad-build` asks the user only when the reason is an intent gap, as an `## Open
Questions` entry. `bmad-build-auto` repairs once, as its gate says; when the spec still fails, it
HALTs `blocked`, blocking condition `spec failed ready-for-development standard`, naming each
failing row.
