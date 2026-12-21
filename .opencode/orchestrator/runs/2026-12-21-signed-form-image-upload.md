# run: signed-form-image-upload   status: active
request: Add image field to dynamic form builder with direct signed Cloudinary uploads and ~180-day cleanup from upload — acceptance: image field works in admin builder + public submission; bytes go browser→Cloudinary via server-issued signature; uploads deleted 180d after upload; board avatars migrated to same signed flow and exempt from TTL; backend + frontend typecheck pass at final commit
base: super master @ b21597d8d8c76bf50f4b105b1e9891762867a5ff | backend submodule master @ 71ce4c562d1e4f318c3c983c971e309cd1532c01 | frontend submodule main @ 9b3d26db727c2e1cae187207ad7e5ee0e772e69e

| id | kind | status | complexity | model | session | worktree/branch | validated_commit | rounds | depends_on |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BE-1 | implementation | pending | complex | default | | | | 0 | |
| BE-2 | implementation | pending | normal | default | | | | 0 | |
| BE-3 | implementation | pending | complex | default | | | | 0 | BE-1, BE-2 |
| BE-4 | implementation | pending | complex | default | | | | 0 | BE-1 |
| BE-5 | implementation | pending | complex | default | | | | 0 | BE-1 |
| FE-1 | implementation | pending | normal | default | | | | 0 | BE-1 contract |
| FE-2 | implementation | pending | complex | default | | | | 0 | FE-1, BE-2 |
| FE-3 | implementation | pending | normal | default | | | | 0 | FE-1, BE-5 |
| V-1 | verification | pending | complex | default | | | | 0 | all |

## Decisions
- 2026-12-21: Option C (server-issued signed params, browser→Cloudinary) chosen over proxy/unsigned; user approved. Rationale: no bytes through Vercel function, no secret/preset exposed, server controls naming/tags. (rejected: Option A proxy, Option B unsigned preset)
- 2026-12-21: Retention clock anchored at Cloudinary `created_at` (upload), not submission or form close; 180d for `form_image`. User approved.
- 2026-12-21: Attached board avatars exempt from 180d deletion; only unattached board uploads expire (~24h). User approved — otherwise live profile photos vanish.
- 2026-12-21: Dangling image references in submissions after 180d accepted (broken image in admin export). User approved.
- 2026-12-21: Keep UploadIntent ledger + confirm endpoint; rejected rubber-duck's "verify Cloudinary response signature at submit only" simplification because it cannot anchor the upload-time clock, find orphans, or prevent asset adoption.
- 2026-12-21: Purpose-bound intents, one-time server-generated public_id, `overwrite=false`, admin auth for board_avatar signatures; Cloudinary signatures valid 1h (Context7-verified), so intent expiry + random id contain replay.
- 2026-12-21: No orchestrator model config file → all tasks use session default model; reviewer/simplifier always session model.

## Findings & risks
- `backend/` and `frontend/` are git submodules of the root repo; deliveries come from worktrees inside those submodule repos, not the superproject. Anchors above are immutable.
- `sanity-studio` submodule has pre-existing modified `package.json` + `package-lock.json`; unrelated to this run, left untouched, never staged.
- No test suite in either submodule; only `npm run typecheck` (plus frontend `npm run build`) is the quality gate.
- Cloudinary Admin API `delete_resources` max 100 ids/call; `delete_resources_by_tag` max 1000 with cursor. Cron must be bounded and idempotent; `CRON_SECRET` new env var.
- Structural field edits blocked once a form has submissions; `image` field applies to new fields/forms.
- `buildFormZodSchema` has an exhaustive `never` check — adding `image` without a compiler case would fall through to `z.unknown()`.
