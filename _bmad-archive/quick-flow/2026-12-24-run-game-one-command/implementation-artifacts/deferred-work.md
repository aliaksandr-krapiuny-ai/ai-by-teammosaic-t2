# Deferred work

- source_spec: `_bmad-output/userstory/implementation-artifacts/spec-ff-9-local-run-skeleton.md`
  summary: The Vite dev proxy and the `npm run dev` launcher have no automated check.
  evidence: No test imports `apps/game/vite.config.ts` or `scripts/dev.mjs`; removing the proxy leaves tests and build green. Developer tooling only, and no game code calls the API yet.
