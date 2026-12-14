# The design contract

Where an item's design decisions and readings are kept and keyed, which one wins, how `DESIGN.md`
numbers its rows and records its completeness pass. Every file that uses them cites, never restates.

## Where kept

- **Decisions.** A visual decision is a row of the item's `DESIGN.md`; a behavioral one is in
  `EXPERIENCE.md`, its `**Deviation from the design:**` line included. `DESIGN.md` holds only
  decisions: per state, its parts and the components that build them, and the tokens the item adds
  or changes. It holds no reading, no pixel value taken from a frame, no sample text and no layout.
- **One memlog.** Every reading, `(decision)` entry and run start of the item goes to its
  `design/.memlog.md`, whatever folder `{doc_workspace}` is, a slice folder included, through the
  stock `memlog.py init --path` when it is missing, else `append --path`; a subagent that reads
  frames returns its reading lines, and the run appends them. Nothing in it is edited; a later
  entry for the same state key or row id wins.
- **Records.** `.working/` holds the `DESIGN.md` draft, raw tool output, which no step reads as a
  reading, and the record of each completeness pass and frame check, written anew each time: first
  `Run start: <time>` (§ Readings), then per state the address read and the reading compared, by
  state key, or why none, then the findings, `F1`, `F2`, … The run never edits those lines; it adds
  a `## Settled` section, one line per finding that starts with its `F<n>` and says how. Every
  finding is settled when each `F<n>` has its line. A record stays in `.working/`.
- **No copies.** No reading and no record is copied into another file. A design index holds no
  reading: an index update drops an older index's `## Layout` section and its records.

## State keys

A state is keyed by its index id, such as `S4` or `O2`; a state of a slice index under a top index
adds its slice id, `billing/S4`, since each slice index numbers from `S1`. A built state with no
index id, and a screenless `### <component>` heading, takes `K<k>`: `<k>` is the number after the
highest `K` key in the item's `DESIGN.md` and memlog. A state keeps the key it had when first
written. A `DESIGN.md` heading, a reading and a record name the state by this key.

## Readings

- **Form.** One line, as `memlog.py` stores it: `(note) reading <state key>: <part> =
  <component> <variant> {<props>} "<text>"[ (sample)] [<tokens>]; …; layout: <containers in
  order, dividers, gaps, paddings, sizes>[; placement: <side> of <trigger>, gap <n>, <top | left>
  offset <n>]`. Props hold a text style, else the font, size, weight and line height; tokens hold
  the bound variables and each unbound color. A local component, an `(inferred)` match and a
  prototype reading with no layout say so. A text that the `## Data` of an `EXPERIENCE.md` lists as
  a field, or a note calls sample data, takes ` (sample)`.
- **Placement.** A state that opens from a trigger of another state (a menu, a submenu, a popover,
  a tooltip) gives its placement. Drawn in one frame with its trigger, or as a node beside its
  trigger or a copy of the trigger's part, it gives the side, the gap between the two and the offset
  of its edge from the trigger's, in pixels, from the `x`, `y`, `width` and `height` that
  `get_metadata` gives for both nodes, each `x` and `y` added up through its parents to their
  common parent: the design context gives no position for a loose node. A frame of its own on the
  canvas, apart from its trigger, gives `placement: next to S<n>, not read`: its place on the
  canvas says nothing about the screen.
- **Run start.** A Create or Update of the experience or design mode first appends
  `(event) run start: <time>`, the output of `date -u +%Y-%m-%dT%H:%M:%SZ`, the `Run start:` of its
  records; a resumed run keeps its run's. Validate appends nothing. A reading is current for a run
  when it comes after the run's start entry, or the run read its state and found it unchanged.
- **Reuse.** Every state, an `[instance]` one included, has a reading under its own key: another
  state's reading or a report stands for none. A read appends one only when the state has none or
  it differs from the latest. The design mode takes a built state's latest reading and opens its
  address only for a state with none; the completeness pass reads every built state anyway;
  experience Finalize compares only against readings current for its run, opening other addresses.

## Decisions

`(decision) <row id>: <what differs> — <reason>` is logged only with the person's yes; an
unattended run logs none. While `DESIGN.md` is drafted, a row that departs from the latest reading
needs its decision entry, or the completeness pass raises a finding.

## Order

1. A row of a final `DESIGN.md` whose pass holds (§ Completeness event), and an `EXPERIENCE.md`
   decision, is the requirement, also where a reading differs, with or without a decision entry.
2. Where no decision covers it, the latest reading is the requirement.
3. A `(sample)` reading is never a requirement.

In Build and review, code or a document that follows this order raises no finding. Validate of
`DESIGN.md` reports a final row that differs from the current frame as drift for the person.

## Row ids

A part bullet is `<state key>.<n>`, such as `S4.2` or `billing/S4.2`, and a token bullet `TK<n>`,
so it never clashes with the `T<n>` tasks of a spec. The id comes first on its bullet, as
`` `S4.2` ``. On Update an existing row keeps its id, and a new row takes the number after the
highest id under its heading, or among the token bullets. There is no frontmatter counter.

## Completeness event

The run that writes `DESIGN.md` with `completeness_pass` appends
`(event) completeness pass: Run start: <time>; all findings settled` right after that write, never
before. `<time>` is the `Run start:` text of the record whose findings are all settled, and
`completeness_pass` quotes the same `<time>`. The pass holds when the latest such event in the
item's `design/.memlog.md` has the `<time>` that `completeness_pass` quotes, compared as text.
