# Dynamic Form Sections — Implementation Plan

## Status

- **Implemented** on `feat/form-sections` (backend + frontend); this doc is the spec/reference.
- Repo note: `backend` submodule was fetched and rebased onto `origin/master` (duplicate local commits were skipped). `backend` is now aligned at `d17d207` (`master...origin/master`, clean). No form code changed.

## Context (current implementation)

- Form is a single Mongo document with a flat `fields: IFieldDefinition[]` (`backend/src/modules/forms/form/form.model.ts`).
- Field identity is `key` (slugified from label). `_email` is a system field injected at creation (`isSystem: true`, `key: _email`) and is currently forced to remain first on reorder.
- Structural changes are blocked after submissions (`hasSubmissions = currentSubmissionCount > 0`): `addField` / `removeField` are blocked. `reorderFields` and display updates (`updateField`) are allowed.
- Submission validation compiles from `form.fields` at runtime (`buildFormZodSchema(form.fields)`) and submission data is stored as a flat map keyed by field key.
- Public DTO strips `validation/errorMessages` and sorts by `order`; admin DTO returns full fields.
- Frontend `DynamicForm.tsx` renders a flat list sorted by `order`; admin builder (`FormDetailDashboard.tsx`) is a flat list with up/down reorder.

## Locked decisions

- Sections are **organization only** (visual headers, not collapsible).
- Section shape: **`title` + optional `description`**.
- `_email` can be in **any order** and in **any section**, but **cannot be deleted**.
- Move a field across sections via **`updateField.sectionKey`**.
- Deleting a section => its fields become **unsectioned** (not deleted).
- Must work for **current forms and new ones** (including forms that already have submissions).

## Recommended design

Model sections as first-class form metadata, and keep fields as the flat data/validation units.

- Add top-level `sections` on the form.
- Add optional `sectionKey` on each field.
- Keep global field ordering (`field.order` + existing reorder contract) as the source of truth for field sequence.
- Section ordering is separate (`section.order`).
- Rendering: ungrouped fields first (fields with no `sectionKey`), then sections in `section.order`, with each section’s fields sorted by `field.order`. (Ungrouped-first preserves current behavior and keeps `_email` simple until assigned.)

Why this fits:
- **Organization only, zero submission impact.** Compiler (`buildFormZodSchema`) and submission storage keep using fields by key; `sectionKey` is display metadata they ignore.
- **Backward compatible.** Existing forms have `sections: []` / missing and fields have no `sectionKey` => render exactly as today. No migration required.
- **Works for current forms (including with submissions).** Section CRUD is non-structural metadata (allowed post-submissions). Assigning/moving a field to a section is a display-only field update (allowed post-submissions). Reorder is already allowed post-submissions.

---

## 1) Backend plan

### 1.1 Types / model

**`backend/src/modules/forms/form/form.types.ts`**
- Add `IFormSection`:
  - `key: string` (stable server-generated identity; do not rewrite on rename)
  - `title: string`
  - `description?: string`
  - `order: number`
- Extend `IFieldDefinition` with:
  - `sectionKey?: string` (optional; absent/undefined = unsectioned)
- Extend `IForm` with:
  - `sections: IFormSection[]` (default `[]`)

**`backend/src/modules/forms/form/form.model.ts`**
- Add `sectionSchema` (`_id: false`):
  - `key: { type: String, required: true }`
  - `title: { type: String, required: true, trim: true }`
  - `description: { type: String, trim: true }`
  - `order: { type: Number, required: true }`
- Add to `formSchema`:
  - `sections: { type: [sectionSchema], required: true, default: [] }`
- Add to `fieldDefinitionSchema`:
  - `sectionKey: { type: String, trim: true }` (optional)
- No new indexes required (small in-document arrays).

Backward compat: existing docs without `sections`/`sectionKey` remain valid.

### 1.2 Validation (Zod schemas)

**`backend/src/modules/forms/form/form.schema.ts`**
- Add:
  - `createSectionSchema = z.object({ title: z.string().min(1).max(120), description: z.string().max(500).optional(), order: z.number().int().min(0).optional() })`
  - `updateSectionSchema = z.object({ title?, description?, order? }).refine(atLeastOneField)`
  - `sectionKeyParamsSchema = z.object({ slug: z.string().min(1), sectionKey: z.string().min(1) })`
  - (optional) `reorderSectionsSchema = z.object({ orderedKeys: z.array(z.string().min(1)) })`
- Extend `updateFieldSchema` with:
  - `sectionKey: z.string().min(1).nullable().optional()`
    - `null` = explicitly unassign field (becomes unsectioned)
    - `undefined` = no change
  - Include `sectionKey !== undefined` in the “at least one field provided” refine.
- Keep `addFieldSchema` unchanged (new fields are created unsectioned; assignment is via `updateField`).
- **Do not** change `buildFormZodSchema` / submission compiler. Sections never affect submission validation or stored data.

### 1.3 Service (business rules)

**`backend/src/modules/forms/form/form.service.ts`**

#### Email/order rule changes (locked decision)
- `reorderFields`:
  - **Remove** the constraint that `_email` must be first (`orderedKeys[0] !== SYSTEM_EMAIL_KEY`).
  - Require the payload to contain **exactly the full set of current field keys** (including system fields), no extras/no omissions. (Today it validates only non-system keys; tighten this so `_email` can move but cannot be dropped/duplicated.)
  - Continue re-sequencing `order = index`.
- `updateField`:
  - Today it blocks all system fields (`System fields cannot be modified`). Change to a controlled rule:
    - system fields **cannot** change data/structure semantics (label/placeholder/helpText/options/errorMessages/required/type/key) and cannot be deleted (delete path already enforced elsewhere),
    - system fields **may** change `sectionKey` (organization-only).
  - For any field, when `input.sectionKey` is provided:
    - non-null => validate the section exists on the form; set `field.sectionKey = sectionKey`
    - `null` => clear it (`undefined`)
  - This remains display-only and therefore allowed even when `hasSubmissions`.

#### New section operations (allowed even with submissions)
- `addSection(slug, input)`:
  - Load form (404 if missing). No `hasSubmissions` block.
  - Generate stable unique `key` (e.g. slugified title + disambiguation suffix if needed). Reject empty slug (422).
  - `order` = provided ?? `form.sections.length` (append).
  - Push `{ key, title, description?, order }`, save, return form.
- `updateSection(slug, sectionKey, input)`:
  - Find section (404 if missing). No `hasSubmissions` block.
  - Update `title`/`description`/`order`.
  - **Do not** change `key` on rename (stable identity; field references depend on it).
- `removeSection(slug, sectionKey)`:
  - Find section (404). No `hasSubmissions` block.
  - Remove section from `form.sections`.
  - **Unassign its fields**: for every field where `field.sectionKey === sectionKey`, set `sectionKey = undefined`.
  - Re-sequence remaining section `order` to be contiguous.
  - `markModified("fields")` and `markModified("sections")` as needed, save, return form.
- (Optional, recommended) `reorderSections(slug, orderedKeys)`:
  - Validate payload contains exactly the current set of section keys.
  - Reassign section `order` by index. No `hasSubmissions` block.

#### Field add/remove interactions
- `addField`: unchanged behavior (still blocked when `hasSubmissions`). New fields are created with no `sectionKey`.
- `removeField`: unchanged behavior (still blocked when `hasSubmissions`); no section bookkeeping required.
- `deleteForm`: unchanged.

#### Guards
- Assigning `sectionKey` to a non-existent section => clear domain error (404/422).
- Deleting a section never deletes fields.
- `_email` remains non-deletable.

### 1.4 DTOs

**`backend/src/modules/forms/form/form.dto.ts`**
- Add `PublicFormSectionDTO { key: string; title: string; description?: string; order: number }`.
- Add `sectionKey?: string` to `PublicFormFieldDTO`.
- Extend `PublicFormDTO` with `sections: PublicFormSectionDTO[]`.
- Extend `toPublicFormDTO`:
  - include `sections` (sorted by `order`, mapped to public shape)
  - include `sectionKey` on fields
  - keep existing field sort by `order` and existing `submittable/capacityReached` logic
- Extend `AdminFormDTO` with `sections: IFormSection[]` (or admin DTO shape) and ensure fields carry `sectionKey`.
- Extend `toAdminFormDTO` to map `sections`.

### 1.5 Routers

**`backend/src/modules/admin/forms/admin.forms.router.ts`** (additive)
- `POST   /:slug/sections` -> validate params + `createSectionSchema` -> `FormService.addSection` -> emit `FORM_UPDATED` -> 201 admin DTO.
- `PATCH  /:slug/sections/:sectionKey` -> validate params + `updateSectionSchema` -> `FormService.updateSection` -> emit `FORM_UPDATED`.
- `DELETE /:slug/sections/:sectionKey` -> validate params -> `FormService.removeSection` -> emit `FORM_UPDATED`.
- (optional) `POST /:slug/sections/reorder` -> validate params + `reorderSectionsSchema` -> `FormService.reorderSections` -> emit `FORM_UPDATED`.

All rate-limited / validated consistent with existing routes.

**`backend/src/modules/forms/form/form.router.ts`**
- No new routes. Public GET continues returning the DTO (now including sections/sectionKey).

### 1.6 Submission / export impact

- `buildFormZodSchema` unchanged (reads fields only).
- `submission.service.ts` unchanged.
- Submission storage unchanged (flat data keyed by field key).
- Export/submissions remain field-key based; sections are not columns.

### 1.7 Docs

- Update `backend/docs/dynamic-forms.md`.
- Update form docs (`backend/src/modules/forms/form/form.docs.ts`, `backend/src/modules/admin/forms/admin.forms.docs.ts` as applicable) for new endpoints/fields and the relaxed email-order rule.

---

## 2) Frontend plan

### 2.1 Types

**`frontend/src/features/forms/types.ts`**
- Add:
  - `FormSection { key: string; title: string; description?: string; order: number }`
- Extend `FormField` with:
  - `sectionKey?: string | null`
- Extend `PublicFormDTO` and `AdminFormDTO` with:
  - `sections: FormSection[]`
- Add inputs:
  - `CreateSectionInput { title: string; description?: string; order?: number }`
  - `UpdateSectionInput { title?: string; description?: string; order?: number }`
- Extend `UpdateFieldInput` with:
  - `sectionKey?: string | null`

### 2.2 API service

**`frontend/src/features/forms/service/forms.ts`**
- Add:
  - `addSection(slug, input)`
  - `updateSection(slug, sectionKey, input)`
  - `deleteSection(slug, sectionKey)`
  - (optional) `reorderSections(slug, orderedKeys)`
- Existing `updateField` remains the transport for `sectionKey` moves.

### 2.3 Hooks

**`frontend/src/features/forms/hooks/`**
- Add `useSectionMutations.ts` (or extend existing hooks) with:
  - `useAddSection(slug)`
  - `useUpdateSection(slug)`
  - `useDeleteSection(slug)`
  - (optional) `useReorderSections(slug)`
- All invalidate `queryKeys.forms.bySlug(slug)` on success (same pattern as field mutations).
- Export from `features/forms/index.ts` as needed.

### 2.4 Admin builder UI

**`frontend/src/pages/FormDetailDashboard.tsx`**

Main UX changes:
- **Section management (allowed even when form has submissions):**
  - Add "Sections" management UI (add section; per-section rename/edit description/delete).
  - Render fields grouped by section:
    - Ungrouped block first: fields where `!sectionKey` (includes `_email` until assigned).
    - Then each section (sorted by `section.order`) with a header (title + optional description) and its fields (sorted by `field.order`).
- **Cross-section move (primary):**
  - Add a section selector (`Ungrouped` + sections) per field row (and/or in edit modal). Changing it calls `updateField({ fieldKey, input: { sectionKey } })`.
  - Must work even when `hasSubmissions` (organization-only).
- **Post-submission org actions:**
  - Lift the current `!hasSubmissions` UI gate for organization-only actions:
    - allow reorder (up/down) post-submissions (backend already allows; remove UI-only block),
    - allow section assignment/move post-submissions,
    - allow section CRUD post-submissions.
  - Keep structural actions gated as today:
    - add field: disabled when has submissions (and backend enforces),
    - delete field: disabled when has submissions / system,
    - structural field edits (type/required/key) remain disallowed; existing edit modal remains for display edits where appropriate.
- **System field (`_email`):**
  - Still cannot be deleted.
  - Can be reordered and assigned to a section.
  - Show move/reorder controls for it; do not show delete. For the full edit modal, restrict system field to organization-only changes (or hide modal for system field and rely on inline section selector).
- **Section delete UX:** confirm, then delete; fields become ungrouped after refetch.
- **Empty sections:** allow (render header even if empty) for predictability in builder; public render can follow same rule.

**`frontend/src/features/forms/components/FieldBuilderModal.tsx`**
- Extend to support `sectionKey` selection when editing (optional), respecting system-field constraints.
- No change to "add field" structural rules.

### 2.5 Public form renderer

**`frontend/src/features/forms/components/DynamicForm.tsx`**
- Read `form.sections`.
- Group and render:
  1. Ungrouped fields (`!sectionKey`) first, sorted by `order`.
  2. Sections sorted by `section.order`; for each, render a visual header (title + optional description) then that section’s fields sorted by `order`.
- Forms with no sections / fields with no `sectionKey` render exactly as today.
- No change to validation/submission payload logic (payload remains flat keyed by field key).
- Draft/sanitization utilities are field-key based; confirm they ignore section metadata safely.

### 2.6 Admin preview

- `FormDetailDashboard` preview `publicForm` object must include `sections` so preview matches visitor rendering.

### 2.7 Misc frontend

- Update exports in `frontend/src/features/forms/index.ts` if needed.
- Update any fixtures/tests/mocks that construct `PublicFormDTO` / `AdminFormDTO` to include `sections: []`.

---

## 3) Migration / backward compatibility

- **No DB migration script required.** Documents without `sections`/`sectionKey` remain valid.
- Existing forms render unchanged (no sections => flat).
- Existing forms with submissions can be organized later because section CRUD and section assignment/reorder are organization-only operations.
- `_email` remains undeletable; it becomes movable/assignable.

---

## 4) Edge cases / rules to enforce

- `_email` cannot be deleted (unchanged).
- `_email` cannot have type/key/required/validation/options/label semantics mutated through system-field protections; `sectionKey` assignment is allowed.
- `reorderFields` must require the **exact full key set** (including `_email`) so no field is dropped/duplicated; only positions change.
- `sectionKey` must reference an existing section or be cleared (`null`).
- Deleting a section unassigns its fields (`sectionKey -> undefined`) in the same save.
- Section `key` is stable (never rewritten on title rename).
- `addField` / `removeField` remain blocked after submissions (structural). Sections do not bypass this.
- Empty sections are allowed (rendered consistently).
- Public/admin DTOs always include `sections` (default `[]`) to keep frontend types stable.

---

## 5) Suggested implementation order

1. Backend types + model + schema (`IFormSection`, `sectionKey`, section schemas).
2. Backend service (section CRUD, `updateField` section assignment, relax reorder/email-first rule, unassign-on-delete, full-key-set reorder validation).
3. Backend DTOs + routers + docs.
4. Backend verification (manual/API).
5. Frontend types + service + hooks.
6. Frontend admin builder (section CRUD UI + section selector + post-submission org actions).
7. Frontend `DynamicForm` grouped rendering + preview wiring.
8. End-to-end verification (old unsectioned form, new sectioned form, existing form with submissions).

## 6) Verification checklist

- Existing form with no sections renders identically (public + admin + preview).
- Form with submissions: can add/rename/delete sections; can assign/move fields (including `_email`) between sections; can reorder; **cannot** add/delete fields.
- Delete a section => its fields become ungrouped, no data loss.
- `_email` can be moved to any position and any section, but delete is rejected.
- Submission POST/validation unchanged; exported submissions unchanged.
- `PATCH /fields/:fieldKey` with unknown `sectionKey` fails cleanly.
- `reorderFields` rejects missing/extra/duplicate keys (including missing `_email`).
- Public form shows visual section headers (title + optional description) only.
