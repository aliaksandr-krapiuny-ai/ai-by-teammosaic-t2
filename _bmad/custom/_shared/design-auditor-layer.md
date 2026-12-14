# Design Auditor layer

The `design-auditor` review layer of `bmad-code-review`, `bmad-build` (its plan-route review only)
and `bmad-build-auto`. Each skill's `[[workflow.review_layers]]` entry points its `when` to § When
and its `instruction` to § Instruction. `{spec_file}` and `{diff_file}` are the values the skill's
review step resolved for its layers; `{output_folder}`, `{planning_artifacts}` and
`{ticket_folder}` come from `{project-root}/_bmad/bmm/config.yaml`, expanded by its rules. This
file is the layer's own instruction, read by the run that launches the layers; the reviewer reads
`_shared/design-review.md`. § Design-file findings is the triage rule of each skill's
`Design files in triage` fact.

## When

Only when the PBI of the reviewed flow needs a design check, decided in this order. Never drop the
layer silently: say each skip line below as its own line of visible reply text, in the user's
language with the layer name and the reason kept, before any layer is launched or its prompt
written, and repeat it word for word in the review's final summary next to the layers that ran. A
loopback or re-review pass does not repeat a line this run wrote. An unattended run, as a
`bmad-build-auto` or `bmad-loop` run always is, writes it where § Instruction step 8 writes the
`Note:` lines. A silent skip of another rule, such as the start check of implementation, does not
cover this layer's skip line.

1. The PBI. When `{spec_file}` is set and lies in a ticket folder `{output_folder}/<folder>/`
   whose `flow.json` holds a `ticketId`, the ticket is that `ticketId` and the folder `<folder>`;
   otherwise the ticket is the `ticketId` of `vsdlc metrics instance`, run from {project-root},
   and the folder the `{ticket_folder}` of the loaded config. The PBI's planning folder is
   `{planning_artifacts}` with that folder in place of `{ticket_folder}`. With no ticket, drop the
   layer and say "Design Auditor skipped — no flow ticket for this review."
2. Own `DESIGN.md`. When the PBI's planning folder holds `design/DESIGN.md`, the level is
   `not judged`: go on to step 4.
3. The level. Otherwise apply `{project-root}/_bmad/custom/_shared/design-level-check.md` to the
   spec at `{spec_file}` when set and the ticket, reading no code, the diff included. Behavior, or
   components or tokens only: the layer runs at that level. Neither: drop the layer and say
   "Design Auditor skipped — the change needs no design layer." Unclear: ask that rule's one
   question, at most once per run, and take the answer as the level on every review pass, a
   loopback included; in a headless, auto-confirm or other unattended run, ask nothing, drop the
   layer and say "Design Auditor skipped — the design level is unclear and the PBI has no
   DESIGN.md."
4. Parts left. Drop the layer and say "Design Auditor skipped — every part in scope was checked in
   a story run, and its files are unchanged since." only when all hold: the design coverage of
   § Instruction step 4 maps row ids to steps and § Checked parts leaves out the key of each; the
   completeness pass there is `held`; no `sources` entry is marked `(changed since DESIGN.md)`
   (§ Instruction step 2); every file of the reviewed diff is on a checked line § Checked parts
   reads, with its recorded hash. Otherwise the layer runs, with `Left out:`.

## Instruction

Resolve the design files, then launch the reviewer. Read no design file beyond the frontmatter of
`DESIGN.md` and the events of the PBI's `{planning_artifacts}/design/.memlog.md`, and edit none.

1. Take the PBI's design as step 1 (Own level) of § The design walk of
   `{project-root}/_bmad/custom/_shared/parent-context-inputs.md` does, with these differences:
   - read the `design/` folder of the PBI's planning folder that § When resolved;
   - with no `DESIGN.md` there, take nothing else, the old format included: the reviewer reports
     it missing;
   - keep an unreadable `sources` path, for the reviewer to name; skip an entry with no `path`;
   - make every path absolute (an absolute `sources` path as given) and take a file once;
   - request nothing up the tracker chain and search nothing else.
2. For each `sources` entry, run `git hash-object <path>` from {project-root}. Mark the entry
   `(changed since DESIGN.md)` when it has no `hash`, the command fails, or the output differs.
3. Sort the paths into four lists, `none` when empty:
   - `DESIGN.md`: the PBI's own, or `none — expected at <absolute path of design/DESIGN.md in the
     PBI's planning folder>`;
   - `EXPERIENCE.md`: each `EXPERIENCE.md` not of the old format, marked `(own)` in the PBI's own
     `design/` folder and `(parent)` otherwise;
   - `Old UX documents`: each source that step 1 names as the old format (a UX spec, the
     `EXPERIENCE.md` of a stock `ux-designs/ux-*/` run, a Figma index);
   - `Other design files`: the rest (design indexes, the inventory, a parent's `DESIGN.md`, the
     `DESIGN.md` of a stock `ux-designs/ux-*/` run).
4. The spec: the absolute path of `{spec_file}` when it is set, else `none`. The design coverage:
   the absolute paths of the list § Coverage in a review of
   `{project-root}/_bmad/custom/_shared/design-coverage.md` gives, so the review of a split spec
   gets the table of every story spec; `none` when it gives none. The completeness pass: with
   `DESIGN.md` `none`, `none`; else `held` when § Completeness record of
   `{project-root}/_bmad/custom/_shared/design-start-check.md` holds for the PBI's `DESIGN.md`, else
   `missing — <its cause>`. The keys left out: those § Checked parts leaves out, else `none`.
5. The code beyond the diff, for check 4. Refs: run `vsdlc flow context` from {project-root} and
   write `flow branch <branch.name>, parent branch <flow.parent_branch_name>`; `none` when the
   command fails or gives no `branch.name`. Clone root: the absolute path of the
   `[workspace].clone_root` of `.vsdlc/workspace.toml`, else `none`. Target repositories: in
   `bmad-build-auto`, its `target_repo_roots`; elsewhere, the repositories the diff changes, as
   absolute paths; `none` when unknown.
6. Launch a context-free subagent with the prompt between the fences, `{project-root}` and
   `{diff_file}` expanded, and the level § When decided and the inputs of steps 3 to 5 filled in:

```text
Read `{project-root}/_bmad/custom/_shared/design-review.md` completely and follow it as your review instructions.

Level: <level>
DESIGN.md: <list>
Completeness pass: <record>
EXPERIENCE.md: <list>
Old UX documents: <list>
Other design files: <list>
Spec: <path>
Design coverage: <paths>
Left out: <keys>
Refs: <refs>
Clone root: <path>
Target repositories: <paths>

Review content: the unified diff at `{diff_file}`. Read that file — it is the content under review.

Do not invoke any skill, and do not spawn subagents of your own — you are the reviewer. If the instruction file is unreadable, report that exact failure and stop. Return your findings as text in your final message; do not route them through any findings-reporting tool the host may offer.
```

7. Without subagents, make the child prompt for another session self-contained: after its first
   line put the contents of `design-review.md` and of the contract it cites, and after each listed
   design file and the spec its contents, as the stock review step does for `{diff_file}`; for a
   split spec's `SPEC.md`, also every story spec of its `stories/` folder. The stock step's child
   prompt for this layer is this reviewer prompt, built so, never this file.
8. The reviewer's lines that begin with `Unreadable:` or `Note:` are not findings: drop each before
   triage and show it to the user as it is. A headless, auto-confirm or other unattended run writes
   each instead where it keeps its result: in `bmad-build-auto`, under `## Auto Run Result` of
   `{spec_file}`, adding that section at the end of the spec when it is missing; in any other run
   (Build, Code Review, a `no-spec` review), in the review's final output or report, never in a
   section of the spec that the skill does not write. The rest are this layer's findings; an answer
   with only such lines is a completed layer with no findings, not a failed one. Once the pass's
   findings are routed, record the checked parts (§ Checked parts).

## Checked parts

A story run records the parts its layer checked at which file contents, so a later review leaves
them out while those files are unchanged. A part is a key: a state key, a row id's text before its
last `.<n>`, or a token row id (§ State keys and § Row ids of
`{project-root}/_bmad/custom/_shared/design-contract.md`). The layer name here is Design Auditor.

- **Writing.** In `bmad-build` and `bmad-build-auto`, with `{spec_file}` set, once a pass's
  findings are routed and its patches applied, write in the spec's `## Implementation Notes`, added
  when missing, `- <layer> checked: <keys> — <file>@<hash>, … (<skill>, run <start>)`:
  - Keys: those of the reviewer's `Note: Keys checked:` lines since this run's last loopback, less
    each key an open or deferred finding names (a row id of that key, its heading, or an
    `EXPERIENCE.md` state of that heading); an open or deferred coverage finding writes no line.
  - Files: each file of the reviewed diff and each file check 4 read beyond it, as
    `<repo>/<path in repo>` (`<repo>` as in a `DESIGN.md` code path), then the PBI's `DESIGN.md`
    and own `EXPERIENCE.md` by their paths from {project-root}, and any design file the layer adds;
    each with its `git hash-object` on the working tree at that point.
  - `<start>` is `YYYY-MM-DDTHH:MM`. A later pass or run replaces only its own layer's line, and
    carries over the keys it left out with their files; with no key, it removes the line. Code
    Review writes none.
- **Reading.** In any review, read these lines in the `## Implementation Notes` of `{spec_file}`
  and, for a split spec (§ Coverage in a review of
  `{project-root}/_bmad/custom/_shared/design-coverage.md`), of each story spec, in story order. A
  key a line lists is left out when every file the line lists keeps its hash and no later story
  spec names the key in its coverage rows in scope or its steps. A file under {project-root} is
  hashed on its working tree, a code file on its clone's when that clone is on the local flow
  branch, else as `git rev-parse <flow ref>:<path in repo>`, the flow ref being the flow branch of
  the Refs of § Instruction step 5, local, else remote. With Refs `none`, no line matches; a file
  gone or unreadable is no match. Say one `Note:` line per spec, as § Instruction step 8 says:
  `Note: Left out: <keys> — checked by the <layer> of <spec file name>; their files are unchanged
  since.` A line with no files leaves out nothing.

## Design-file findings

A design-file finding is a finding of any layer whose `fix` is a Design stage update of a design
file: a `DESIGN.md`, an `EXPERIENCE.md`, a design index, a `design-system-inventory.md` or an
old-format UX document. When that is unclear, the code fix wins; a fix that changes both code and a
design file is split in two, the code part routed by the stock rules. A design-file finding is
never `patch` and never `bad_spec`, and never re-derives the spec. No run applies one by editing
the design file, neither the review nor the run that triages, defers or lists it, nor a later run
that reads the deferral: only the Design stage changes a design file, `bmad-ux`, and
`vention-design-index` for a design index. Its note names the Design stage update (`bmad-ux`) of
the ticket whose planning folder holds the file, the design file, and the part of it the finding
names; for a file in no ticket's planning folder, the file's path and the reviewed PBI instead.
Each skill's fact gives the route.

A design-file finding is recorded in the pass that found it, before that pass routes any other
entry: its `## Review Triage Log` row carries its route, never "moot", and its route's records (the
Build close's list, the Autonomous implementation `deferred` item and `## Auto Run Result` line, the
Code Review decision or defer) are written then, also when another entry's `bad_spec` or
`intent_gap` loopback, or a HALT, ends the pass: re-deriving the code never fixes a design file.
In a later pass the same finding (the same design file and the part its note names, whatever the
code reads) gets its row again as `carried` and no second record; for it, this overrides the
stock "do not look for duplicates".

In both builds, the route applies only to findings that survive verification and the reject rules:
a `false` or a rejected `low` finding stays rejected. For these findings it overrides "prefer
bad_spec" and the out-of-scope rule, in Autonomous implementation its "never to patch or defer"
too. Before grouping, take the design-file findings out of the groups: each stays its own entry,
and the other entries group and route as if it were not there, so a group's highest verdict never
carries one into a `bad_spec` or `intent_gap` loopback. No revert: the code stays as built.

### Build: `design-file`

- It is not `intent_gap`: no loop back. Its row in `## Review Triage Log` of `{spec_file}` carries
  the route `design-file` and the note.
- A `bad_spec` or `intent_gap` loopback of another entry reverts and re-derives the code as the
  stock step says; the next pass checks design-file rows again by the stock `carried` rule.
- The story can finish with design-file findings open; the close lists each once, from the latest.

### Autonomous implementation: `defer`

- It is `defer`, never `intent_gap`.
- Its item in the spec's frontmatter `deferred` list starts its `summary` with
  "Design stage update needed:" and carries the note in its `evidence`.
- `## Auto Run Result` lists the design-file deferrals on a line of their own, apart from the rest.
