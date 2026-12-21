# run: signed-form-image-upload   status: complete
request: Add image field to dynamic form builder with direct signed Cloudinary uploads and ~180-day cleanup from upload — acceptance: image field works in admin builder + public submission; bytes go browser→Cloudinary via server-issued signature; uploads deleted 180d after upload; board avatars migrated to same signed flow and exempt from TTL; backend + frontend typecheck pass at final commit
base: super master @ b21597d8d8c76bf50f4b105b1e9891762867a5ff | backend submodule master @ 71ce4c562d1e4f318c3c983c971e309cd1532c01 | frontend submodule main @ 9b3d26db727c2e1cae187207ad7e5ee0e772e69e

| id | kind | status | complexity | model | session | worktree/branch | validated_commit | rounds | depends_on |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BE-1 | implementation | committed | complex | opencode/iceman-free | ses_d65ecf2d6ffeZ7eH2Zts9APmKF | backend-BE-1 / orch/be-1-upload-intents | b96ccaed854807422d74d139e56585e2cddbde87 | 2 | |
| BE-2 | implementation | committed | normal | opencode/iceman-free | ses_d65ecf2ccffetpkMHn5gb2KK7G | backend-BE-2 / orch/be-2-image-field | f308e66c867abf28ee443cceb129933dc1a8c205 | 1 | |
| BE-3 | implementation | committed | complex | opencode/iceman-free | ses_d65dc612bffeKzArP7ridAvTk7 | backend-BE-3 / orch/be-3-submission-attach | dfc41d89fed900d14abacd7c2a1c77dd97192f0f | 1 | BE-1, BE-2 |
| BE-4 | implementation | committed | complex | opencode/iceman-free | ses_d65dc613fffepb4L44RcvAma0Z | backend-BE-4 / orch/be-4-cleanup-cron | 15cbb6b627e0b023811bf2a259f8da38113f32ea | 1 | BE-1 |
| BE-5 | implementation | committed | complex | opencode/iceman-free | ses_d65dc6139ffeS6N0ffd2BHfucJ | backend-BE-5 / orch/be-5-board-avatar | 3bc1aa75fb1ecdf43539bb70d264ae838d1ca912 | 4 | BE-1 |
| FE-1 | implementation | committed | normal | opencode/iceman-free | ses_d65dc6126ffeAoBhWuiDwLPcEB | frontend-FE-1 / orch/fe-1-upload-client | 03d937f0b49fd1bb5e95c18b3557d55c485a2e7b | 2 | BE-1 contract |
| FE-2 | implementation | committed | complex | opencode/iceman-free | ses_d65d2caffffe8lvNQ53zdOXUby | frontend-FE-2 / orch/fe-2-image-field-ui | 4d92ad088ad8f734aeac90f73ad0740af422f845 | 1 | FE-1, BE-2 |
| FE-3 | implementation | committed | normal | opencode/iceman-free | ses_d65c145c8ffe2VZufFia7cA9Q4 | frontend-FE-3 / orch/fe-3-board-avatar | 216ff79174b1f43d944f7c14faae177c5c7756f4 | 1 | FE-1, BE-5 |
| V-1 | verification | committed | complex | orchestrator | | backend-INT / orch/backend-integration; frontend-FE-3 / orch/fe-3-board-avatar | backend typecheck PASS (merged 618a043); frontend typecheck+build PASS (216ff79) | 1 | all |

## Decisions
- 2026-12-21: Option C (server-issued signed params, browser→Cloudinary) chosen over proxy/unsigned; user approved. Rationale: no bytes through Vercel function, no secret/preset exposed, server controls naming/tags. (rejected: Option A proxy, Option B unsigned preset)
- 2026-12-21: Retention clock anchored at Cloudinary `created_at` (upload), not submission or form close; 180d for `form_image`. User approved.
- 2026-12-21: Attached board avatars exempt from 180d deletion; only unattached board uploads expire (~24h). User approved — otherwise live profile photos vanish.
- 2026-12-21: Dangling image references in submissions after 180d accepted (broken image in admin export). User approved.
- 2026-12-21: Keep UploadIntent ledger + confirm endpoint; rejected rubber-duck's "verify Cloudinary response signature at submit only" simplification because it cannot anchor the upload-time clock, find orphans, or prevent asset adoption.
- 2026-12-21: Purpose-bound intents, one-time server-generated public_id, `overwrite=false`, admin auth for board_avatar signatures; Cloudinary signatures valid 1h (Context7-verified), so intent expiry + random id contain replay.
- 2026-12-21: No orchestrator model config file → all tasks use session default model; reviewer/simplifier always session model.
- 2026-12-21: Retried BE-1/BE-2 with explicit models (`opencode/deepseek-v4.1-flash-free`, etc.); all fail with "Free usage limit reached" — every chat model in this environment is out of quota. Run paused pending provider setup.

## Findings & risks
- `backend/` and `frontend/` are git submodules of the root repo; deliveries come from worktrees inside those submodule repos, not the superproject. Anchors above are immutable.
- `sanity-studio` submodule has pre-existing modified `package.json` + `package-lock.json`; unrelated to this run, left untouched, never staged.
- No test suite in either submodule; only `npm run typecheck` (plus frontend `npm run build`) is the quality gate.
- Cloudinary Admin API `delete_resources` max 100 ids/call; `delete_resources_by_tag` max 1000 with cursor. Cron must be bounded and idempotent; `CRON_SECRET` new env var.
- Structural field edits blocked once a form has submissions; `image` field applies to new fields/forms.
- `buildFormZodSchema` has an exhaustive `never` check — adding `image` without a compiler case would fall through to `z.unknown()`.
- Model availability: all chat models (opencode provider: flint, deepseek-v4.1-flash, muse-ember, subq-savant, hy4-flash, iceman, nemotron-3.5-super, nemotron-3.5-lightning, big-pickle) are out of free quota; no paid provider/env key is configured. Code-spawning subagents cannot run until a provider is connected or the free tier resets.
