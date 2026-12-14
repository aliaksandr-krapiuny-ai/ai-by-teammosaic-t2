# Spec folder inputs

Decides how a skill finds the spec folder of the current flow and which of its files it reads. A
spec folder is what `bmad-spec` writes: `SPEC.md`, the companions it lists, an optional story list,
and one record per built unit of work under `stories/`.

## Where to look

Only the flow's ticket folder, `{output_folder}/{ticket_folder}`, and its subfolders. If the
running skill has not resolved it, take `output_folder` and `ticket_folder` from
`{project-root}/_bmad/bmm/config.yaml`, expanding `{ticket_folder}` by that file's own rule. Never
search the whole output folder: it also holds other flows' files.

Search that folder once. If it holds no `SPEC.md`, there is no spec folder — never widen the
search to the output folder or anywhere else. A `SPEC.md` outside it belongs to another flow and
is never this flow's.

A spec folder is a folder that holds a `SPEC.md`. Find it by that file, not by a fixed path —
where `bmad-spec` writes is configurable, and a second spelling of it would drift.

## Choosing the folder

- **None found:** there is no spec folder. Say nothing about it and continue exactly as you would
  without this rule.
- **One:** use it.
- **Several:** use the one that corresponds to the ticket this flow works on, judged from its id
  and summary. When that is unclear, list them and ask which one. Headless: stop and name them.
  Never choose silently.

## What to read, in this order

1. `SPEC.md`.
2. Each path in its frontmatter `companions:`, resolved relative to the spec folder. A path may
   point outside the folder. Every companion is part of the contract — read all of them, not a
   sample. A listed file that does not exist: name it and continue.
3. The story list `stories.yaml`, if present. Its entries are in execution order, and that order is
   authoritative — a filename sort is not. A `stories.yaml` that cannot be read, is empty, or has an
   entry without an `id` counts as absent: say so and continue as below.
4. For each entry, the records matching `stories/{id}-*.md`. No record yet: name the entry by its
   id and title and use its description instead. Several records for one id: name them all and read
   them all. A record under `stories/` that matches no entry: name it and read it too.

Do not read the `sources:` entries of `SPEC.md` — they were absorbed into it and have no remaining
downstream value — and do not read `.memlog.md`.

## When the story list is absent

Say in one line that the spec has no story list, and continue from `SPEC.md` and its companions.
The capabilities in `SPEC.md` are then the units of work. Records under `stories/`, if any, are
still named and read. Never stop, and never produce less without saying so.

## Report what was resolved

Before producing anything, list every file read: `SPEC.md`, each companion, the story list, and
each record with the `status` in its frontmatter. This list is what shows the inputs were resolved.
