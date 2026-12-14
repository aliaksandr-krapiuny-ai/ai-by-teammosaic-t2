# Story architecture-decision traceability

- The story's decision pool is its parent BMAD epic's `**ADs covered:**` line. Carry only the local `AD-n` and inherited `initiative-ADRn` / `epic-ADRn` IDs this story implements into `## Implementation Notes`, tied to concrete entries under `## Tasks & Acceptance`.
- Decisions implemented by sibling stories are omitted, not restated.
- Before finalizing, verify and report the IDs this story implements. Do not invent a separate AR namespace.
- A story with no parent BMAD epic — a Quick Flow `spec-*.md`, or a story record under a spec folder's `stories/` — has no decision pool here: skip this rule and report nothing for it. The architecture-spine-authority fact still applies.
