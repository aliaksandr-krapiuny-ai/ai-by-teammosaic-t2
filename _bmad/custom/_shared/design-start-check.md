# Design start check

The start check of implementation: whether `bmad-build` or `bmad-build-auto` may write code
against the PBI's `DESIGN.md`. Apply it after
`{project-root}/_bmad/custom/_shared/parent-context-inputs.md`, once the build knows the work it
implements, and before any planning or code.

`bmad-build` may ask. `bmad-build-auto` never asks: every stop of this rule is a HALT with status
`blocked` and blocking condition `<text>` naming what is needed to continue. Neither build runs
`bmad-ux` or `bmad-correct-course` itself, and neither switches the branch of a clone. Every line
this rule says is visible reply text, not only reasoning.

**Silent skip.** Where this rule says the build stays silent, it says nothing of this check in the
whole run, its final summary, close, result and `<result>` line to `vention-help` included: not the
level ("Neither" or a translation), the level check or how the level was judged, nor that the check
was skipped or not needed, beyond the one line § The level says for Neither, said once. The
parent-context rule's lines keep their own rules.

## When it runs

Run `vsdlc metrics instance` from the workspace root ({project-root}). Apply the rest of this rule
only when it exits 0 with `flowType` `full_flow` or `quick_flow`. With any other flow type, or the
refusal for a direct build with no flow (its message begins `no started flow for branch`), there is
no check, and the build stays silent. Any other non-zero exit stops before planning, with the CLI's
message verbatim: `bmad-build` asks the user how to go on; `bmad-build-auto` HALTs `blocked`,
blocking condition: `metrics instance could not be read: <the CLI's message>`.

## The level

Apply `{project-root}/_bmad/custom/_shared/design-level-check.md` to the work this build
implements (the story record, the dev spec's intent, or the request), with the ticket as context,
not to the whole ticket: a backend story of a frontend PBI needs no layer.

- **Neither:** no design check. Both builds say exactly one short line, once per run, in the
  user's language, that design is not needed for this work, with a few-word reason naming what the
  work changes, for example "Design is not needed for this work: only the API and data change.":
  its own line, after the parent-context rule's lines and before planning, not said when the level
  came from the user's answer to the level question. Otherwise the build stays silent.
- **Unclear:** `bmad-build` asks the level check's one question with its three options and takes
  the answer as the level. `bmad-build-auto` HALTs `blocked`, blocking condition: the design level
  needs the user's answer to that question.
- **Behavior, or components or tokens only:** apply the rest of this rule.

## The PBI's DESIGN.md

It is `{planning_artifacts}/design/DESIGN.md` of this flow, the parent-context rule's own level. A
parent's item-level `DESIGN.md`, an `EXPERIENCE.md`, an old UX document or a Figma index never
stands in for it. A missing `EXPERIENCE.md` is no stop.

- **Unfinished update:** `{planning_artifacts}/design/.working/DESIGN.md` exists: stop before
  planning, whatever else holds. `bmad-build` says the Design stage update must finish first.
  `bmad-build-auto` HALTs `blocked`, blocking condition: the Design stage update of `DESIGN.md` is
  unfinished; finish it.
- **Missing:** stop before planning. `bmad-build` says the work needs the PBI's `DESIGN.md` and the
  Design stage must write it before the build runs again. `bmad-build-auto` HALTs `blocked`,
  blocking condition: the PBI's `DESIGN.md` is missing; run the Design stage.
- **Present:** say one line naming the `DESIGN.md` read by its path, apart from the parent-context
  rule's lines and before any finding of this check, then apply § What the check does.

## Completeness record

`DESIGN.md` is final only when its completeness pass holds by § Completeness event of
`{project-root}/_bmad/custom/_shared/design-contract.md`, read from the frontmatter of `DESIGN.md`
and the events of `{planning_artifacts}/design/.memlog.md` only. Otherwise the pass is missing,
with its cause named: no `completeness_pass` key, no such event, or the two start times.

## Freshness

For each `sources` entry of `DESIGN.md`, expand `{project-root}` and `{planning_artifacts}` in its
`path` as the parent-context rule's own level does, and run `git hash-object <path>` from the
workspace root. No `sources`: nothing to re-hash. A changed source, named, is:

- an entry whose hash differs from its `hash`, or with no `hash`;
- an entry with no `path`, or unreadable frontmatter (then `sources` as a whole);
- an entry whose `git hash-object` fails for another cause than a gone path, with the error named.

**Gone source.** A `path` inside this flow's own `{planning_artifacts}` that no longer resolves is a
changed source, with no request. Any other gone `path` requests the chain again, by the one request
of § Resolving again of the parent-context rule for all such paths, or, when that rule already made
it in this run, by the `design_levels` it returned. In those `design_levels`, the file with the
same name and path below its `design/` folder (planning folder for the old format) is hashed
against the entry's `hash`; none, several, or no parent to request again is a changed source.

**Accepted risk.** A continued build (§ What the check does) records in the dev spec's
`## Implementation Notes` one line per changed source, exactly
`- Accepted design risk: <path> @ <hash>`: `<path>` as the `sources` entry writes it, `<hash>` its
current hash, or `none` without one (gone, failed hash, no `path`). A later run of the same story,
in either build, counts no source as changed whose path and hash match such a line in its dev spec
(`none` while still unhashable).

**Affected stories.** The dev specs of this flow are the story records under
`{output_folder}/{ticket_folder}/specs/*/stories/` and the `spec-*.md` files in
`{implementation_artifacts}`. The affected stories are those whose dev spec lists a changed source
or the PBI's `DESIGN.md` in its `context:`, and the stories of a spec folder whose `SPEC.md` lists
one of them in its `companions:`; a story with no record yet counts only through those
`companions:`. With none, it is the current story.

## Stale names

The names to check are the components, variants and props of the PBI's
`{planning_artifacts}/design/design-system-inventory.md`, each component with its code path, when
the `sources` of `DESIGN.md` list it (its `path` expanded as in § Freshness). With no inventory, or
one the `sources` do not list, such as one an Update with no library left in place, there is
nothing to check. A name the inventory does not list, such as a variant or prop that `DESIGN.md`
adds or a part marked `(new)`, is planned work, never a stale name.

**The clone.** A code path is `[<dir>/]<clone folder>/<path in repo>` under the
`[workspace].clone_root` of `.vsdlc/workspace.toml`; a missing file or `clone_root`, or a code path
that begins no clone on disk, stops the check: name it.

**Where the names are read.** Run `vsdlc flow context` from the workspace root: the flow branch is
its `branch.name`, the parent branch its `flow.parent_branch_name`. A failing command, or no
`branch.name`, stops the check: name it. Fetch the clone's remote first, then read at the first of:

1. the local flow branch: its working tree when the clone is on it, else that branch;
2. `<remote>/<flow branch>`;
3. `<remote>/<parent branch>`;
4. the remote's `HEAD`.

Read any other ref with `git -C <clone> show` and `ls-tree`; the remote, its `HEAD` and a failed
read are as in the Ref bullet of § Frontend code in
`{project-root}/_bmad/custom/bmad-ux/design-mode.md`. A clone with no flow branch is no stop. A
failed read stops the check: name the clone and the error. When the clone is on the local flow
branch, a failed fetch is no stop: read that working tree and name the failed fetch in one line.
Otherwise a failed fetch stops the check the same way. Never read a ref after its fetch failed.

A component whose code path is not there, or a variant or prop the inventory lists for it that its
code no longer has, is a stale name. Name each on one line,
`<component>` `<variant or prop>` — <parts of `## Components`> — `<code path>`: the parts of
`## Components` in `DESIGN.md` that use it, joined by `; `, and the inventory's code path; a
component whose code path is gone drops the `<variant or prop>` slot. Names read at another ref
than the local flow branch name that ref once after the lines, never in place of a code path.

## What the check does

Apply § Completeness record, § Freshness and § Stale names, then act on all they found:

- **Nothing found:** the build goes on.
- **A missing pass** (§ Completeness record): stop before planning, whatever else was found, with
  no choice to continue, naming the missing pass with its cause and any other finding. `bmad-build`
  says the Design stage must update `DESIGN.md` (`bmad-ux`, Update), which runs the completeness
  pass, before the build runs again. `bmad-build-auto` HALTs `blocked`, blocking condition: the
  completeness pass of `DESIGN.md` is missing (its cause), and any other finding; run the Design
  stage update of `DESIGN.md`.
- **A stop of § Stale names** (no flow context, no clone, a failed fetch that stops, a failed
  read): stop before planning and name it, with any other finding. `bmad-build-auto` HALTs
  `blocked`, blocking condition: that stop, and any other finding.
- **Stale names:** stop before planning, whatever else was found, naming each stale name in the
  line form of § Stale names and any changed source with its affected stories. `bmad-build` adds
  that the Design stage must bring `DESIGN.md` up to date before the build runs again.
  `bmad-build-auto` HALTs `blocked`, blocking condition: those names and changed sources.
- **Changed sources only:** `bmad-build` names the changed sources and their affected stories and
  asks with two choices, in the user's language:
  - **Stop:** the build stops before planning. The user updates `DESIGN.md` through the Design
    stage, runs `bmad-correct-course` on the affected stories, and builds again.
  - **Continue on the current `DESIGN.md`:** the build goes on, and its dev spec records the
    accepted risk lines of § Freshness: when the dev spec is written, or now when it exists.

  `bmad-build-auto` HALTs `blocked`, blocking condition: the changed sources, their affected
  stories, and both steps that clear the stop: update `DESIGN.md` through the Design stage, then
  run `bmad-correct-course` on the affected stories.

## Nothing is recorded

The check records no level and no result, in `flow.json` or anywhere else; its one entry is the
accepted risk of a continued build. Each run decides the level and checks `DESIGN.md` again.
