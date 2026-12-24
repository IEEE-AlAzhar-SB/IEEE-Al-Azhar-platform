# Orchestrator learnings

## 2026-12-24 — year-based-committees-events

- **Subagent quota drift:** `code-simplifier` subagents failed with "Free usage limit reached..." while other subagents had run earlier in the same session. When simplifiers fail for quota, the orchestrator can do a narrow manual pass (diff-scoped only), run the same gates, and keep the no-behavior-change rule.
- **Sanity production backfill vs deployed schema:** Sanity MCP `patch_documents` validates against the *deployed* schema. When a new field (`committee.year`) exists only in local schema code, MCP patch will reject it until Studio schema is deployed. Workaround used (with user-approved scope): read token from WSL `~/.config/sanity/config.json` and patch via Sanity HTTP mutate API directly; do not print the token. Endpoint is `https://<project>.api.sanity.io/v2025-02-19/data/mutate/<dataset>` (not `/data/mutations/<dataset>` which returned 404). Always take a full JSON backup before mutation and verify count/ids/field equality after.
- **Worktree hygiene:** `node_modules` junctions in temp worktrees must be removed (`cmd /c rmdir <wt>\node_modules`) before `git worktree remove`; otherwise removal can fail on Windows.
- **Frontend data-layer gating:** when a modal is always mounted but conditionally visible, queries inside it still run unless gated. Mounting a child picker component only when `open && create` is a simple way to gate hooks without changing shared hook signatures.
- **Year-filtered pickers:** when filtering a linked-entity picker by year, resolve an already-linked entity by id (`useEventByIdQuery`) so older-year links still display.
- **Contracts to keep stable:** keep new query keys under existing `["events"]`/`["committees"]` prefixes so existing partial invalidations continue to work; keep API response shapes additive/backward compatible.
