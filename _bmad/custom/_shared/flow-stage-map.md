# Flow-stage map

Which flow stage a piece of work belongs to, by what the artifact is for — not by its path or
its file name. Used for the `course-corrected` fact's `distribution`.

The stage names are spelled exactly like this: `Requirements`, `Design`,
`Architecture`, `Planning`, `Implementation`, `Testing`. This is also their order.

| Stage | What belongs to it |
|---|---|
| `Requirements` | product brief, PRD (a Master PRD too), and their addenda |
| `Design` | the design layers in a `design/` folder: the design index (`index.md`) and its slices (`design/<slice>/`), `EXPERIENCE.md`, `DESIGN.md`, the design-system inventory (`design-system-inventory.md`) and the working files `bmad-ux` keeps there (`mockups/`, `wireframes/`, `imports/`); in older layouts, the Figma index, the UX spec and the stock `bmad-ux` run folders (`ux-designs/ux-*/`) |
| `Architecture` | architecture documents: the spine (`ARCHITECTURE-SPINE.md`), ADRs, C4 views, epic and initiative architecture |
| `Planning` | epics-and-stories list, decomposition (its index and the child epic / PBI files), implementation-readiness report (`implementation-readiness.md`), a spec folder under `specs/` — its `SPEC.md`, the companions it wrote itself, `stories.yaml` and the story specs in `stories/` — and a story's spec (`spec-*.md`) and its story file under `implementation-artifacts/` |
| `Implementation` | code in any repository, the developer notes that go with it, the automated checks a developer writes and runs while building the story, and the records of those runs |
| `Testing` | test documentation — checklists, end-to-end scenarios, test cases — the `test-artifacts/` folder, the test summary under `implementation-artifacts/tests/`, automated tests that QA writes |

**One edit, one stage**, by the purpose of the document it touched. A report that checks one
document — its validation report, or a `review-*.md` or `reconcile-*.md` in its folder — goes to
that document's stage. A spec's adopted companion, such as a UX spec or an architecture
document that `SPEC.md` only points to, keeps its own stage. An edit that fits no row is
not counted: the course-correction's own output (the sprint change proposal), `sprint-status.*`,
`.decision-log.md`, `.memlog.md`, agent memory and configuration, anything that is not a flow
artifact.

Only the work of **this session** counts — what the agent itself changed or produced — never a
git diff, and never work another run did earlier on the same branch.
