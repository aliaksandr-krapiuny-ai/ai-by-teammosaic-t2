# Build completion: story and last-planned

When a finished build reports its completion, which story it names, and whether it claims to be
the last planned one. The build workflow that reads this file owns the size, the command and what
to do when sending fails.

## When to report

- Report only when this run ended with status `done`. Any other ending (aborted, blocked,
  `ready-for-dev`, or stopped once the plan was approved) sends nothing.
- Every run that ends `done` reports. That includes a rebuild of a story that already reported,
  for example after a review sent it back to `in-progress`, and a follow-up review pass over a
  `done` spec. Do not look for an earlier report, and do not write any marker into the spec, the
  story record or a tracking file.
- A run that sends nothing says so. Print one line that names the reason, such as
  `AI Forge: build-completed not sent — the run ended with status blocked` or
  `AI Forge: build-completed not sent — this run is not tracked (no activity id)`. Never skip in
  silence.

## Which story, and whether it was the last planned

Decide from what this run itself resolved and wrote. Never search the tree for a tracking file:
read only the file each case below names, found from `{spec_file}`'s path or from where
`{story_key}` was resolved. Use the first case that applies.

### 1. `{spec_file}` is a story record: it sits in a directory named `stories/`

(For example, a story built from a spec's story breakdown.)

- The spec folder is the parent of that `stories/` directory, taken from `{spec_file}`'s path.
- **Story:** the record's file name without its extension, `{story_id}-{slug}` (for example
  `2-add-login`). Read it off the record this run wrote. Never use the bare story id, the text the
  build was invoked with, or the spec document's name.
- **Inventory:** `<spec folder>/stories.yaml`. Each entry's `id` maps to its record,
  `<spec folder>/stories/<id>-*.md`, and a record's state is its frontmatter `status`.
  `stories.yaml` itself never carries a status. Ids are prefix-free (`"3"` and `"3-2"` never
  coexist), so a record's name matches at most one entry.
- **With an inventory:** set the last-planned flag only when every entry other than this record's
  own has exactly one record, and that record's status is `done`. An entry with no record, with
  more than one record, or with any other status is unfinished. When no entry's `<id>-` prefixes
  this record's file name, every entry counts as another entry.
- **Without an inventory** (`stories.yaml` is missing or cannot be parsed): set the flag. With no
  story list, the whole spec is one piece of work, so this build is the last planned one.

This case applies even when `{story_key}` is also set. A `sprint-status.yaml` never names a story
record or decides its flag, not even one this run's sprint-status sync has just written to.

### 2. `{story_key}` is set, and `{spec_file}` is not a story record

(For example, a Full Flow story from a sprint plan.)

- **Story:** `{story_key}`.
- **Inventory:** the `sprint-status.yaml` that `{story_key}` was resolved from, the same file this
  run's sprint-status sync writes to. Never any other `sprint-status.yaml`.
- Set the last-planned flag only when every **other** story key under `development_status` is
  `review` or `done`. Story keys look like `<number>-<number>-<slug>`; `epic-*` and
  `*-retrospective` keys are not stories. The story just built is not judged.
- **Without that file** (it is gone or cannot be parsed): set the flag, as with a missing story
  list. Never look for another `sprint-status.yaml`.

### 3. Anything else

(For example, a Quick Flow build of `spec-<slug>.md`, or a build of a spec that has no story
records.)

- **Story:** `{spec_file}`'s file name without its extension.
- Set the last-planned flag. With no tracking file, this build is the whole planned work.
