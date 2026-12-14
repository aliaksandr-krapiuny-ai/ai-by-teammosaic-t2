# Parent context inputs

Decides how `bmad-spec`, `bmad-build` and `bmad-build-auto` get the planning documents of the
ticket's parent and the design layers up to the nearest Initiative from the
`vention-parent-context` skill, and what they keep. Apply it before planning, once the run knows
what it works on (for `bmad-spec`, its spec folder).

Every ticket read of this rule is a `vention-issue-tracker` Skill call and every parent read a
`vention-parent-context` Skill call (in this conversation, never a subagent), which adds
`unattended: true` in a headless or unattended run (`bmad-build-auto` always). Never run
`vsdlc parent-context`, or `vsdlc adapter issue-tracker` to read a ticket, in Bash in place of one.
A parent comes only from a `get_ticket` answer, never from the branch name or `flow.json`.

## Reuse

Parent context is already passed by a spec folder (`SPEC.md` and its `companions:`), a story record
under its `stories/` (that folder's `SPEC.md` and `companions:`) or a dev spec (its `context:` files
and body). Use them as they are; do not look up or ask about the parent, except as
§ Resolving again allows. Still read the own level of § The design walk and keep the files it reads
that the passed context does not list, as § Keeping it says.

## First-time context

When no parent context has been passed:

1. Take the ticket from the request, else the `ticketId` of `vsdlc metrics instance` (run from
   {project-root}). With neither, read only the own level of § The design walk,
   skip the rest of this rule and say nothing about parent context.
2. Invoke the `vention-issue-tracker` skill with `op: get_ticket`, `params: { id: <ticket> }` and
   take `type` and `parent_id`. No parent: the ticket is standalone; make no request of step 3 and
   say nothing about parent context. A `get_ticket` error leaves the parent's requirements
   unavailable (§ What blocks; recovery: check the ticket id, or restore tracker access).
3. Invoke the `vention-parent-context` skill with `ticket: <parent_id>`,
   `kinds: prd, architecture, decomposition, design` and `chain: true`, with no `chain: true` when
   `type` is an Initiative type (a `types.initiative.aliases[].vendor` that the bare
   `vsdlc adapter issue-tracker` prints). Pass a workspace or a document path the user named for
   the parent as `workspace` or `paths`.
4. Apply § The design walk, for a standalone ticket and after a `get_ticket` error too.

Add no search or question of your own beyond § The design walk, and never look above the direct
parent for `prd`, `architecture` or `decomposition`.

## The design walk

The levels above the own one are the `design_levels` of a step-3 request with `chain: true`, up to
its `chain_end`; without one there is only the own level. A chain request that returns neither
counts as `get_ticket_error` at the parent. A `design/` folder with no `index.md`, at any level, is
normal for greenfield work: read the other files of step 1 that it holds and report nothing about
the missing index.

1. **Own level.** Read this flow's `{planning_artifacts}/design/`: its `index.md`, `EXPERIENCE.md`,
   `DESIGN.md` and `design-system-inventory.md` that exist, and every workspace path in the
   `sources` of the `DESIGN.md` frontmatter (`{project-root}` and `{planning_artifacts}` expanded).
   Name each unreadable `sources` path in one line and leave it out; with no readable frontmatter or
   no `sources`, keep the `design/` files only and say so in one line. With no `design/` folder in
   `{planning_artifacts}`, read its old format instead, by the names the `design` kind of
   `vention-parent-context` matches: the UX spec (`ux-spec/index.md`, which stands for its folder,
   or a `*ux*spec*.md` file), the `EXPERIENCE.md` (else `DESIGN.md`) of a stock run
   `ux-designs/ux-*/`, and the Figma index (`figma/index.md`, or a root `*figma-index*.md`) beside
   them, or alone. A name holding `validation` is a report. A level with a `design/` folder never
   falls back to the old format.
2. **Levels above.** At each level, a `found` design is kept: read the files of step 1 in the
   folder of its `path`, and no slice files: a slice comes in only through the own `DESIGN.md`. A
   `path` outside a `design/` folder is the old format: keep it, and with it the Figma index of its
   planning folder (the `planning-artifacts/` folder or OpenSpec change folder that holds the
   `path`), by the names of step 1, when that is another file. A chain that ends in
   `get_ticket_error` never blocks: say in one line, in the user's language, at which ticket it
   stopped and why, with no error block.
3. **Order.** Nearest level first: the own folder and the `sources` of its `DESIGN.md`, then
   `design_levels` in their order. A file's level is the ticket whose `design/` folder, or planning
   folder for the old format, holds it. On a conflict the nearest level wins, and the shared layer
   (the `EXPERIENCE.md` at the root of a `design/` folder) and the item-level `DESIGN.md` of higher
   levels still apply. A file found twice is kept once.

**No design at any level.** Apply this only when the walk reached its end: no parent, an
Initiative, or a `chain_end` other than `get_ticket_error`. When nothing was kept, request a design
ticket named in the ticket's description or this conversation with `kinds: design` and
`chain: true`, and read it the same way. With nothing pointing to a design, continue and ask
nothing. Ask only when something points to a design the walk did not find, and request the answer
with `kinds: design`, as `ticket` (with `chain: true`) or as `paths: { design: <path> }`.
Unattended, ask nothing and report it in one line.

## Keeping it

Keep every `found` document of `prd`, `architecture` and `decomposition`, and every file
§ The design walk kept, in its order:

- **`bmad-spec`** records, as `.memlog.md` entries, each file as an adopted companion (its path
  relative to the spec folder) and the tracker requirements (`prd` text) with their ticket id. A
  file already listed is not listed twice.
- **A direct build** lists each file in the `context:` of its dev spec and writes the tracker
  requirements into it with their ticket id.
- **A build from a spec folder** or a story record lists in the `context:` of the story's dev spec
  the folder's `SPEC.md`, its `companions:` but a design file § Resolving again replaced or left
  out, the own-level files § Reuse kept, and every file § Resolving again kept in this run.

A `context:` path is `{project-root}/`-prefixed inside the workspace and absolute outside it. Never
copy a document of another workspace.

## What blocks

The parent's requirements (`prd`) are necessary; architecture, decomposition and `design` never
block. The requirements are not available when `prd` is not `found` or the `get_ticket` of
§ First-time context step 2 failed. Then:

- **Interactive:** ask for a requirements path, a workspace that holds them, or explicit acceptance
  to continue without them, and wait. For a path or a workspace, request the parent again with
  `kinds: prd` only and `paths: { prd: <path> }` or `workspace: <path>`; when `prd` is still not
  found, ask again with the new cause. Record an accepted continuation in the spec or dev spec.
- **Unattended:** ask nothing and stop before work that needs them; the cause is the `prd` status
  and the sources searched, the recovery the capability's. `bmad-spec` returns
  `status: blocked`, `error_code: insufficient_intent`, both in `reason`; `bmad-build-auto` HALTs
  `blocked` with both as the blocking condition.

## Resolving again

Look up the parent again only when the user asks or a recorded source of its requirements cannot
be read. When a recorded design file (a companion or a `context:` file) cannot be read, request the
parent again with `kinds: design` and `chain: true` only, at most once per run, and keep what
§ The design walk reads from it in place of that file; a file still unreadable is left out. The
gone-source request of `{project-root}/_bmad/custom/_shared/design-start-check.md` is that same one
request: a run makes at most one between the two rules, and both read its one result.

A result that differs from the approved requirements or design files never replaces them silently:
interactive, show the difference and ask; unattended, keep what was approved and report it.
