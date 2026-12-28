## 2026-12-24 — FF-9 drift resolutions

- Which database do the tests use? — low — kept Code.
  Confirmed: "a separate temporary test database (in memory, or in a temporary folder), never the game database".
  Also stated in: FF-9 (ticket, Deliverables), the FF-9 decomposition doc (Deliverables), the spec (Boundaries).
  Code: sources/forge-first-project/scripts/setup.test.ts and apps/api/src/server.test.ts use temporary folders; apps/api/src/app.test.ts is in memory.
  Write-back: pending.

Write-back status
- FF-9 (ticket): written.
- FF-9 decomposition doc: written.
- spec-ff-9-local-run-skeleton.md: written.

Coverage: 11 requirements checked against the code, 10 agree, 1 drifted (above).
Not reached: macOS and real-browser behaviour (needs runs that did not happen).
Seen beside the check, documented in the spec's Implementation Notes only: a lock file refuses a second process on one database folder.
