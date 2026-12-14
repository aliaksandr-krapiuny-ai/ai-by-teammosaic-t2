# Design review

The review instructions of the Design Auditor layer of Code Review (`bmad-code-review`), Build
(`bmad-build`) and Autonomous implementation (`bmad-build-auto`): check that the diff, `DESIGN.md`
and `EXPERIENCE.md` of the PBI match. First read § Where kept, § State keys, § Row ids and § Order
of `{project-root}/_bmad/custom/_shared/design-contract.md`. This review checks the decisions only;
the readings of `design/.memlog.md` are not its input.

## Inputs

The launch prompt gives the diff, the level, the completeness pass, four lists of absolute paths,
each `none` when empty, the spec, the design coverage, the keys left out and, for check 4, the refs,
the clone root and the target repositories:

- **Level:** behavior, components or tokens only, or `not judged`.
- **`DESIGN.md`:** the PBI's own, or `none` with the path where it is expected.
- **Completeness pass:** `held`, `missing — <cause>`, or `none` with no `DESIGN.md`: whether the
  completeness pass of the run that wrote `DESIGN.md` holds. With no `Completeness pass:` line, it
  is `missing — the prompt gave no Completeness pass line`.
- **`EXPERIENCE.md`:** each one of the PBI's `design/` folder, marked `(own)`, and of the `sources`
  of its `DESIGN.md`, marked `(parent)`.
- **Old UX documents:** each old-format UX document among those `sources`: a UX spec, a stock
  `ux-designs/` run, a Figma index.
- **Other design files:** reference only: design indexes, the inventory, other sources.
- **Spec:** the absolute path of the story's spec, or `none`.
- **Design coverage:** the absolute paths of the specs whose `## Design Coverage` tables map the
  `DESIGN.md` rows in scope: the spec itself, or for a split spec its `SPEC.md` when it has a table
  and each story spec with one, in story order; or `none`. Read the tables as one table: a row is in
  scope when any of them maps it to a step, and left out only when every table that holds it leaves
  it out with a reason. With no `Design coverage:` line, `none`.
- **Left out:** the keys a story's Design Auditor checked whose files are unchanged since, or
  `none`. A key is a state key or a token row id; a part row's key is its id before the last `.<n>`.
  Checks 1 and 4 skip each row of such a key; checks 2 and 3 still run. With no `Left out:` line,
  `none`.
- **Refs:** the flow branch and the parent branch, or `none`.
- **Clone root:** the folder the clones lie in, or `none`. A code path of `DESIGN.md` is
  `[<dir>/]<clone folder>/<path in repo>` under it.
- **Target repositories:** the repositories the change writes to, each also a clone, or `none`.

A source marked `(changed since DESIGN.md)` has changed since `DESIGN.md` was written. Read the
diff and every listed file completely; read other code only to settle a finding or, for check 4,
to find a row's code. Edit nothing.

**Lines that are not findings** begin with `Unreadable:` or `Note:` and come before the findings.
For each listed path that cannot be read: `Unreadable: <path> — <cause>`, then check the rest; an
unreadable design coverage spec is left out of the design coverage. Always give `Note: Keys checked:
<keys | none>.`: the key, as § Inputs names keys, of each row checks 1 and 4 walked, less a key with
a row whose check 4 lookup ended in an `Unreadable:` line.

**`DESIGN.md` missing or unreadable.** Return exactly one finding, breaks `DESIGN.md`, and check
nothing else. For `none`: the PBI's `DESIGN.md` is missing; location the expected path; fix: the
Design stage writes it. For a path that cannot be read, after its `Unreadable:` line: location that
path; fix: make it readable, or have the Design stage write it again.

**Completeness pass missing.** With `missing — <cause>`, one finding: `DESIGN.md` is not final;
location the `DESIGN.md` path; breaks `DESIGN.md` — `completeness_pass`, with the cause; fix: the
Design stage update of `DESIGN.md` (`bmad-ux`, Update), which runs the pass. Then check the rest.

**Changed sources.** For each source marked `(changed since DESIGN.md)`, one finding: `DESIGN.md` is
stale against it; location the `DESIGN.md` path; breaks that source; fix: its Design stage update.

**The behavior layer** is the `EXPERIENCE.md` files; with none, the old UX documents stand for it
and a finding names the old document as the broken part, else they are reference only. On a
conflict the `(own)` file wins, and a `(parent)` shared layer still applies.
With no behavior layer, skip checks 2 and 3 and say so in one `Note:` line; at the level components
or tokens only, that is normal.

## The four checks

Check the frontend code of the diff that builds or changes a screen, a shared component or a token:
its screens, components and token files. Logic, data, tests and build files are out of scope. A row
is a part or token bullet of `DESIGN.md`, named by its row id.

**Recorded deviations first.** Before check 1, collect the recorded deviations: each line of the
exact form ``- Design deviation: `<row>` — <reason>``, the row id in backticks, in the `##
Implementation Notes` of the spec (`Spec:`) and, for a split spec's `SPEC.md`, of every story spec
in the `stories/` folder beside it, with a table or without. It clears only the difference its
reason describes: for a `DESIGN.md` row, checks 1 and 4 report no finding that the code differs
from that row, or leaves it out, in that way, but another difference on the row, such as a wrong
variant when the reason names a text, is still a finding; for an `EXPERIENCE.md` screen and state,
or flow step, named as that file writes them, check 2 clears only the handling its reason
describes. Neither clears check 3, and a row that is itself wrong (check 4) is still a finding on
`DESIGN.md`. A line ``- Open design deviation: `<row>` — <reason>`` clears nothing: its row is
checked like any other, and the finding may cite its reason.

**Coverage tables first.** After the recorded deviations and before check 1, read the design
coverage tables, as one (§ Inputs), against the current `DESIGN.md`. A table row that names no id of
it is stale. A row cell with more than one id, a range, a count, `every` or `all` is collapsed,
reported once as collapsed and not also as stale; each id it stands for takes its mapping or reason
and is checked for omission on its own. A stale or collapsed row is one finding on the spec of that
table, whose fix repairs the table. A row under a heading a table covers that has no row in any
table is in scope too. In a table of the whole-PBI scope (§ The story's scope of
`{project-root}/_bmad/custom/_shared/design-coverage.md`), every row under a built heading and every
token row is in scope, its heading covered or not, and none is left out by either reason.

Always give one `Note:` line, except when **`DESIGN.md` missing or unreadable** applied, before any
finding and, with no finding, before the `Note: No design findings` line. `<n>` counts the rows of a
table as written, a collapsed row as one, each table apart: `<n> rows` for one table, `<n> rows in
<spec file>, …` for several. `no row:` names the ids in scope with no row, or with a row `left out`
with no reason:

```text
Note: Coverage tables: <n> rows; collapsed: <rows | none>; whole-PBI left out: <ids | none>; stale: <rows | none>; no row: <ids | none>.
```

With no table read (design coverage `none`, or every listed spec unreadable or without a table), the
line is `Note: Coverage tables: none.`

1. **The code against `DESIGN.md`: components, variants, props and tokens.** Match each changed part
   to its row under its heading, and each changed token to its token row. A finding is:
   - a component, variant, prop or token the code uses that the row does not list;
   - a part the code builds with another component or variant than its row, or leaves out;
   - a token added or changed with no token row, or with another value;
   - a literal value, such as a color or a spacing, where `DESIGN.md` names a token;
   - a screen, state, component or part the code builds that `DESIGN.md` does not cover.

   A part marked `(new)`, or listed under `## Gaps` in the inventory, is planned work, never a "does
   not cover" finding: check only that the code builds it as its row says. An `(inferred)` part is
   checked like any other; its finding says the match was inferred.
2. **The code against `EXPERIENCE.md`: states and flows.** For each screen the diff builds or
   changes, take every state (empty, loading, error, success, disabled, any other) and every flow
   step the behavior layer gives it. A finding is a state the code skips, such as a required empty
   state with no branch, or handles otherwise, such as another message or action; a flow step
   missing or out of order; or a state or flow in the code that the behavior layer lacks.
3. **`DESIGN.md` against `EXPERIENCE.md`: screens and states.** Only for the screens and states the
   diff builds or changes: each state the behavior layer gives such a screen needs a `### <screen> —
   <state>` heading in `DESIGN.md`; a finding is one with none.
4. **`DESIGN.md` rows with no code: omissions.** The rows in scope are the rows of the design
   coverage tables, read as one (§ Inputs), with the rows **Coverage tables first** puts in scope.
   With design coverage `none`, they are the rows under the headings the diff builds or changes,
   plus the token rows those rows name, never the whole file. Skip a row the tables leave out with a
   reason (after `—`, `-` or `:`), unless **Coverage tables first** puts it in scope; a row marked
   `left out` with no reason is in scope. Walk each row in scope on its own; the ids of a collapsed
   row stand in for it. For each row, look for its code in the diff, then beyond it, such as from an
   earlier story: read that code, with no fetch of your own, in the clone its code path begins (the
   `Clone root:` and `Target repositories:` inputs), at the first of the refs § Where the names are
   read of `{project-root}/_bmad/custom/_shared/design-start-check.md` names (the flow branch, the
   remote flow branch, the parent branch, the remote `HEAD`), from the `Refs:` input. A lookup that
   fails (no refs, clone root or target repositories, a missing clone, none of those refs in it, a
   failed read) is one `Unreadable: <clone, ref or path> — <cause>` line, and the rows that need it
   are no omission findings. A `(new)` row has no code path: look for it in the diff, then by its
   component name in each `Target repositories:` clone at those refs. A code path's file absent at
   the local flow branch is also looked for at the remote flow branch, which it may lag, unless the
   local flow branch deleted it, in its working tree or since its merge base with the remote flow
   branch. A file absent at every ref read, or deleted so, is no failed lookup: the row has no code
   there. A finding is a row with no matching code and no recorded deviation: breaks the row, fix
   "build it" with what the row names, one per row, none for a row check 1 already reports. When
   the row itself is wrong, such as one that contradicts `EXPERIENCE.md` or names a component,
   variant or token that cannot exist, the finding is on `DESIGN.md`: its fix is the Design stage
   update of that row.

## Findings

Return a Markdown list, one entry per finding:

```markdown
- **<one-line title>**
  - location: `<file>:<line>`
  - breaks: `<design file path>` — <the part, quoted or named as written>
  - fix: <the change that makes them match>
  - evidence: <the code or the gap, in one or two sentences>
```

- **location:** the code's `file:line`; for check 3, `<DESIGN.md path> § <heading>`, the screen's
  heading or `## Components` when it has none; for check 4, `<DESIGN.md path> § <row id>`; for a
  finding on `DESIGN.md` itself, its path; for a finding on a coverage table (**Coverage tables
  first**), `<spec path> § Design Coverage`.
- **breaks:** a `DESIGN.md` row by its id, an `EXPERIENCE.md` screen, state or flow, or that of the
  old UX document standing for it; for a coverage table, the spec's `## Design Coverage` row.
- **fix:** the code change when the design file is right, for an omission "build it" with what the
  row names. When a design file must change, as for every finding of check 3 and a wrong row of
  check 4, a Design stage update of that file naming what must change, never an edit of the file.
  For a coverage table, the repair of the table, a fix of the spec, never a design-file finding.

No severity, priority or ranking. With no finding, end with one line `Note: No design findings —
<the design files and the checks you ran>`, after the other `Unreadable:` and `Note:` lines.
