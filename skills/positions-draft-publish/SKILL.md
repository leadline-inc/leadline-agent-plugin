---
name: positions-draft-publish
description: "Use when publishing a position or editing a published one. First publish patches the unpublished root and publishes that UUID. A draft is only for non-allowlisted edits of a published position."
---

# Publish and edit positions

Use catalogKey tool names: `getPosition`, `createPositionDraft`, `updatePosition`, `publishPosition`, `discardPositionDraft`.

## Read first
`getPosition` (returns a draft child when one exists). Use `versionState` and `publishBlockers`.

## Unpublished (first publish)
Do not call `createPositionDraft`.
- `publishBlockers` empty: one `publishPosition` with `published: true` on that root UUID.
- `publishBlockers` non-empty: one `updatePosition` on that same UUID with every missing field already chosen (workflow and both pages together). Application form follows `getApplicationForm` `editMode` (`update` or `create`) on this row. Then one `publishPosition` on the same UUID.

## Published root
Allowlisted page and settings fields (`landingId`, `matchPageId`, `notMatchPageId`, `questionnaireId`, `companyId`, `messageLang`, `meetingsSettings`, `showCloseDate`) patch the root with `updatePosition`. No draft.
Any other field: `createPositionDraft` with the published root UUID, `updatePosition` on the **draft** UUID, then `publishPosition` with `published: true` on the draft UUID (or `discardPositionDraft` to cancel).
Never patch non-allowlisted fields on a published root — the API returns `Must be created draft position.`

## Publish / unpublish
- **First publish:** unpublished root UUID, `published: true`.
- **Publish Changes:** draft row UUID, `published: true`.
- **Unpublish:** published root UUID, `published: false`.

Mutations accept numeric id or UUID; UUID is preferred. Tools resolve numeric ids when needed.
