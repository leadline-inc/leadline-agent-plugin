---
name: indeed-position-status
description: "Use when the user asks whether a position was sent to Indeed, is live or expired on Indeed, is ineligible or not selected, or why Indeed status cannot be retrieved. The tool is not pinned: call search_tools with \"indeed status\", then get-indeed-position-statuses with up to 100 root ids. Sent to Indeed is Leadline's sync record, not Indeed's live status."
---

# Indeed position status

Two statuses are different. Report both when the tool returns them.

- **Indeed sync status** is Leadline's record: Sent to Indeed, Expired, Ineligible, Not selected for Indeed, or Unknown - not synced. Use the tool's `label` and `reason`. Do not recompute it from published or active.
- **Indeed status** is Indeed's own report (live, expired, sponsorship, unknown) after a successful send. It is present only when `indeedStatusAvailable` is true.

`Sent to Indeed` is not `Live on Indeed`.

## How to call the tool

1. Resolve titles with `searchPositionsTiny` or `listPositions` when the user named a job and did not give an id. Use the numeric root `id`.
2. Call `search_tools` with "indeed status".
3. Call `get-indeed-position-statuses` with `positionIds`. One id or a batch, up to 100 per call. For a longer list, call it again with the next ids. Pass root ids, not a draft UUID.

## When Indeed status is missing

- `indeedEnabled: false`: Indeed is turned off for the company. Do not invent either status.
- `indeedStatusAvailable: false`: say `indeedStatusUnavailableReason`. A disconnected or reauth connection means a company admin must connect the Indeed employer account (3-legged OAuth) before Indeed's live status can be read. Sync status is still valid.
- `indeedSelectionConfigError`: the Indeed selection list could not be loaded. Do not claim a position was intentionally left out of Indeed.
- `found: false`: that id did not match a root position.
- `indeedStatusNote` of "Not applicable": Indeed status does not apply because the position was not selected.
- `Unknown - not synced` is Leadline's record. `Status unknown on Indeed` is Indeed's reply after a connected login, or Indeed was not asked because the position is unpublished or has no landing page. Use the note.

Do not guess a live or expired label when `indeedStatus` is absent.
