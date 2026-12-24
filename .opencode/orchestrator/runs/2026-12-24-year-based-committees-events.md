# run: year-based-committees-events   status: complete
request: Organize committees and events by calendar year (separate committee docs per year; events year derived from startDate) across sanity-studio, backend, frontend, plus production backfill of existing committees to year 2026 — acceptance: committee docs carry year + API/UI year filtering (committees default latest year, no All); events API/UI year filter (latest default, All, Unknown for missing/invalid startDate, startDate desc ordering, orderNum removed); committee slug for new docs = name-year (existing slugs untouched); home events show latest year with previous-year fallback when latest-year count < 5; forms event pickers filtered by year; typecheck/build pass for all three repos
base: super master @ e650ef84410b369aad728057ecbe42343a60f152 | sanity-studio main @ 3109a97e5127cfdce176522c4e808524650975e2 | backend master @ 4689b638e2abdfcc963353f392ca99e73c925a5e | frontend main @ 3e0578b723af3c02210dbed3fe5695264e5ab62f

| id | kind | status | complexity | model | session | worktree/branch | validated_commit | rounds | depends_on |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ss-year-schema | implementation | validated | normal | default | ses_d570c7bdcffeCgefFWLsfALMhs | sanity-studio-SS-1 / orch/ss-year-schema | 139a3cbb3954e9292a5f1ae1f517debb12d8b901 | 0 | |
| be-year-api | implementation | validated | complex | default | ses_d570c7bd9ffe1E8py6b15CcGpI | backend-BE-1 / orch/be-year-api | d941386c6b313426f0df19b61badcb30205cb2ed | 0 | |
| fe-data-layer | implementation | validated | normal | default | ses_d570c7bd8ffeGzAudKafkaxXDh | frontend-FE-1 / orch/fe-data-layer | 4bca94369fed69bf478c4ccbfa51a87b8eef62e7 | 0 | |
| fe-committees-year | implementation | validated | normal | default | ses_d57053fa0fferT4DxGn6X17l0a | frontend-FE-2 / orch/fe-committees-year | 3c7dd827965be74d6f55bb54a4f66a8d15091701 | 0 | fe-data-layer |
| fe-events-page | implementation | validated | normal | default | ses_d57053f83ffe7OlI8zhzZxZ10y | frontend-FE-3 / orch/fe-events-page | ef158ade0c9b6d9cd9c6a9ffdd441ab3cde5a797 | 0 | fe-data-layer |
| fe-home-events | implementation | validated | normal | default | ses_d57053f80ffeXofFJ6u1q407Ew | frontend-FE-4 / orch/fe-home-events | aeddaa18b9ed358ca51c5387a9556cf079661c5c | 0 | fe-data-layer |
| fe-forms-picker | implementation | validated | complex | default | ses_d57053f7dffeIlsSQKTEvkrB9E | frontend-FE-5 / orch/fe-forms-picker | 1672f93a0f25de1e5da5c8ddd672e60a1609c9d4 | 1 | fe-data-layer |
| data-backfill-2026 | data | validated | - | - | ses_d56fbf4f7ffe6Z2PFMq5KPIJEP | (WSL temp script, prod Sanity API) | prod: 26 committees patched year=2026, 0 drafts | 0 | |
| verify-year-feature | verification | validated | complex | default | ses_d56fa7c8cffe4k6bG06DO82hNC | verify-backend d941386 / verify-frontend 7b4fb4f / verify-sanity-studio 139a3cb | PASS | 0 | all |

## Decisions
- 2026-12-24: Years are calendar years; existing 26 committees = 2026; committees repeat per year as separate docs (not all repeat).
- 2026-12-24: Committee `year` stored in Sanity (required, integer 2010-2100); new-doc slug source = name + year; existing stored slugs untouched.
- 2026-12-24: Event year derived from `startDate` (UTC year), never stored; missing/invalid startDate -> `"unknown"`; ordering switches to `startDate desc`; `orderNum` dropped from schema and all code.
- 2026-12-24: Committees API: `GET /committees?year=YYYY` (omitted -> latest year), same grouped shape; additive `year` on Committee; `GET /committees/years` -> years desc. Service defensively treats missing year as 2026 during migration window.
- 2026-12-24: Events API: `GET /events` (omitted or `all` -> all events, backward compatible); `?year=latest|all|unknown|YYYY`; additive `year` on event items; `GET /events/years` -> available years desc + hasUnknown.
- 2026-12-24: Frontend default views: committees = latest year only (no All); events = latest year default + selector with All and Unknown; home events = latest year, plus previous year when latest year has < 5 events; forms event pickers filtered by year selector.
- 2026-12-24: No orchestrator model config file present -> all sub-agents use session default model.
- 2026-12-24: Pre-existing drift left untouched: superproject submodule pointers uncommitted (backend @ 4689b63, frontend @ 3e0578b, sanity-studio dirty package.json/lock), frontend package-lock.json dirty, prior run worktrees still in temp. Base anchors = current submodule branch heads.
- 2026-12-24: Integration merges into base branches (no pushes/deploys): sanity-studio main ff to 139a3cb; backend master ff to d941386; frontend main sequential merges fe-data-layer 4bca943 (ff), fe-committees-year 3c7dd82 (ff), fe-events-page ef158ad, fe-home-events aeddaa1, fe-forms-picker 1672f93 → integration HEAD 7b4fb4f. All clean.
- 2026-12-24: data-backfill-2026 applied via Sanity HTTP mutate API (`/data/mutate/production`; `/data/mutations/production` 404s) from WSL with user token: 26 committees patched `year: 2026`, 0 drafts, other fields deep-equal, backup JSON saved in temp.
- 2026-12-24: fe-forms-picker rework round 1: reviewer blocked because useEventYearsQuery fetched when modal closed/in edit mode; fix extracted CreateEventPicker mounted only when open && !isEditing (1672f93); re-review APPROVE; typecheck+build pass.
- 2026-12-24: End-to-end verification PASS on integration snapshots (backend d941386, frontend 7b4fb4f, sanity-studio 139a3cb): all acceptance criteria verified in code + gates, production read-only checks (26 committees all year 2026, 0 drafts, existing slugs unchanged). Non-blocking observations only (fixed bounds 2000–2100 vs studio 2010–2100; events ?year=0000 accepted; duplicate initial fetch while years load; Home no fallback if events/years fails; forms picker has no All option; 7 production events retain unused orderNum values; cache/services in-memory filtering; committee bounds differ from board pattern).
- 2026-12-24: Post-integration simplification: backend got a small behavior-preserving refactor (deduped committee year normalization via `normalizeYear`, removed redundant cast) committed as `4244ca2` on master after typecheck+build pass. Frontend and sanity-studio reviewed manually; no safe simplifications worth making (code already clear). Simplifier subagents hit free-usage quota, so orchestrator performed the manual pass.

## Findings & risks
- Multi-repo run: three git submodules (backend, frontend, sanity-studio); worktrees + branches live inside each submodule repo.
- sanity-studio targets live production dataset `production`; no dev dataset. Studio deploy (`npm run deploy`) not done in this run; backfill ordering must be reported to user.
- Backfill via Sanity MCP `patch_documents` validates against deployed schema; adding `year` may require either schema deploy first or a direct API script. Left pending decision at integration.
- Frontend `FormSettingsModal` only shows event link select in create mode; `FormDetailDashboard` resolves linked event name from events list -> needs stable lookup (e.g. `useEventByIdQuery`) when picker is year-filtered.
- `useFormMutations` invalidates `queryKeys.events.all` -> keep new query keys prefixed with `["events"]` so partial invalidation still matches.
- Backend cache keys `committees:list` / `events:list` must become parameterized; webhook invalidation patterns `committees:*` / `events:*` already match.
- Backend route order: `/events/years` and `/committees/years` must be registered before `/:id` routes.
- No test suites anywhere: gates are `npm run typecheck` (backend), `npm run typecheck` + `npm run build` (frontend), `npx tsc --noEmit && npx eslint .` (sanity-studio; verified `npx` works from Windows G: checkout too).
