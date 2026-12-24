# run: year-based-committees-events   status: active
request: Organize committees and events by calendar year (separate committee docs per year; events year derived from startDate) across sanity-studio, backend, frontend, plus production backfill of existing committees to year 2026 — acceptance: committee docs carry year + API/UI year filtering (committees default latest year, no All); events API/UI year filter (latest default, All, Unknown for missing/invalid startDate, startDate desc ordering, orderNum removed); committee slug for new docs = name-year (existing slugs untouched); home events show latest year with previous-year fallback when latest-year count < 5; forms event pickers filtered by year; typecheck/build pass for all three repos
base: super master @ e650ef84410b369aad728057ecbe42343a60f152 | sanity-studio main @ 3109a97e5127cfdce176522c4e808524650975e2 | backend master @ 4689b638e2abdfcc963353f392ca99e73c925a5e | frontend main @ 3e0578b723af3c02210dbed3fe5695264e5ab62f

| id | kind | status | complexity | model | session | worktree/branch | validated_commit | rounds | depends_on |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ss-year-schema | implementation | pending | normal | default | | | | 0 | |
| be-year-api | implementation | pending | complex | default | | | | 0 | |
| fe-data-layer | implementation | pending | normal | default | | | | 0 | |
| fe-committees-year | implementation | pending | normal | default | | | | 0 | fe-data-layer |
| fe-events-page | implementation | pending | normal | default | | | | 0 | fe-data-layer |
| fe-home-events | implementation | pending | normal | default | | | | 0 | fe-data-layer |
| fe-forms-picker | implementation | pending | complex | default | | | | 0 | fe-data-layer |
| data-backfill-2026 | data | pending | - | - | | | | 0 | |
| verify-year-feature | verification | pending | complex | default | | | | 0 | all |

## Decisions
- 2026-12-24: Years are calendar years; existing 26 committees = 2026; committees repeat per year as separate docs (not all repeat).
- 2026-12-24: Committee `year` stored in Sanity (required, integer 2010-2100); new-doc slug source = name + year; existing stored slugs untouched.
- 2026-12-24: Event year derived from `startDate` (UTC year), never stored; missing/invalid startDate -> `"unknown"`; ordering switches to `startDate desc`; `orderNum` dropped from schema and all code.
- 2026-12-24: Committees API: `GET /committees?year=YYYY` (omitted -> latest year), same grouped shape; additive `year` on Committee; `GET /committees/years` -> years desc. Service defensively treats missing year as 2026 during migration window.
- 2026-12-24: Events API: `GET /events` (omitted or `all` -> all events, backward compatible); `?year=latest|all|unknown|YYYY`; additive `year` on event items; `GET /events/years` -> available years desc + hasUnknown.
- 2026-12-24: Frontend default views: committees = latest year only (no All); events = latest year default + selector with All and Unknown; home events = latest year, plus previous year when latest year has < 5 events; forms event pickers filtered by year selector.
- 2026-12-24: No orchestrator model config file present -> all sub-agents use session default model.
- 2026-12-24: Pre-existing drift left untouched: superproject submodule pointers uncommitted (backend @ 4689b63, frontend @ 3e0578b, sanity-studio dirty package.json/lock), frontend package-lock.json dirty, prior run worktrees still in temp. Base anchors = current submodule branch heads.

## Findings & risks
- Multi-repo run: three git submodules (backend, frontend, sanity-studio); worktrees + branches live inside each submodule repo.
- sanity-studio targets live production dataset `production`; no dev dataset. Studio deploy (`npm run deploy`) not done in this run; backfill ordering must be reported to user.
- Backfill via Sanity MCP `patch_documents` validates against deployed schema; adding `year` may require either schema deploy first or a direct API script. Left pending decision at integration.
- Frontend `FormSettingsModal` only shows event link select in create mode; `FormDetailDashboard` resolves linked event name from events list -> needs stable lookup (e.g. `useEventByIdQuery`) when picker is year-filtered.
- `useFormMutations` invalidates `queryKeys.events.all` -> keep new query keys prefixed with `["events"]` so partial invalidation still matches.
- Backend cache keys `committees:list` / `events:list` must become parameterized; webhook invalidation patterns `committees:*` / `events:*` already match.
- Backend route order: `/events/years` and `/committees/years` must be registered before `/:id` routes.
- No test suites anywhere: gates are `npm run typecheck` (backend), `npm run typecheck` + `npm run build` (frontend), `npx tsc --noEmit && npx eslint .` (sanity-studio; verified `npx` works from Windows G: checkout too).
