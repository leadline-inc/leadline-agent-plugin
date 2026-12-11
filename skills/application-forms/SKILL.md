---
name: application-forms
description: "Use when creating, editing, or explaining an application form (questionnaire) for a Leadline position, including draft vs published versions and how the form relates to the position."
---

# Application forms (questionnaires)

Use catalogKey tool names: `getApplicationForm`, `createApplicationForm`, `updateApplicationForm`, `createPositionDraft`.

An application form is a versioned questionnaire. A position points at one questionnaire via `questionnaireId`. Questionnaire rows are keyed by the **root position's numeric id**, not the draft UUID. `versionState` on the position is separate: Published, Unpublished, or Draft (a child of a published job).

## Which write to use

Call `getApplicationForm` first. Follow `editMode`:

- `needsPositionDraft` — the job is published and has no draft. Call `createPositionDraft` with the published root UUID. Then call `getApplicationForm` again.
- `create` — the draft position still points at the published form, or the position has no form. Call `createApplicationForm`. This creates a new questionnaire version and attaches it to the draft (or unpublished) position. Never set `questionnaireId` on the published root; that would swap the live form.
- `update` — the position is unpublished, or a draft questionnaire version already exists. Call `updateApplicationForm`. A new create fails with "Draft version already exists".

Do not patch a published questionnaire in place. Create and update both refuse while `editMode` is `needsPositionDraft`.

## Authoring the form

Pass the full `sections` document. Keep every question `id` from `getApplicationForm`, including the default `resumeUpload`. New questions need new ids. Omitted questions are removed. Unmodeled fields on kept questions (library `request`, conditional questions) are preserved. Keep existing answer-choice values when editing a question.

Each question is one prompt: Question Title (`title`) plus optional Question Text (`description`). Question Text is the candidate prompt, not the helper under the type dropdown. `label` is an alias for `title` and `text` is an alias for `description` when those fields are omitted; the tools rewrite them to `title` and `description`. Answer choices are `options` as `{ label, value }`.

Speak to the user with these editor names. Do not quote stored config keys.

Question type:

- Range (`range`) — the candidate picks one ranked choice. List `options` from lowest to highest. `value` is always two option values: `[minimum, preferred]`. Minimum comes first and is the Screening Question match floor (at or above matches; below does not). Preferred is the second value and adds +1 to the preferred score.
- Single-choice selection (`singleChoice`) — one choice. `value` is an array of one option value, the preferred answer.
- Multiple-choice selection (`multipleChoice`) — several choices. `value` is an array of the preferred option values.
- Free text reply (`freeText`) — typed response for hiring-team review. Title and Question Text only.
- Photo or file upload (`file`) — photo or document. Set `acceptableFileTypes` to `document` (docx, doc, pdf), `image` (jpg, png, webp), or `both`.
- Video upload (`video`) — video or selfie-video. Title and Question Text only.
- Date selection (`date`) — a future date on a date picker (start date, callback time). Title and Question Text only.

Toggles. Omit a toggle when it is off:

- Screening Question (`screening`) — the candidate must answer, and the answer decides match or not a match.
- Tear-Off Question (`tearOff`) — hides the answer from non-admins.
- Weightless Question (`weightless`) — no preferred answer and no effect on lead score. Omit `value`. Every other Range, Single-choice, and Multiple-choice question must set `value` from its `options`.
- Demographic Question (`demographic`) — reporting and compliance. Always weightless too.

Keep the Resume section and `resumeUpload` unless the user asks to remove them. Put "Other Information" last.

Create and update run immediately. There is no preview panel. Do not publish the position unless the user asks. An unpublished position publishes with `publishPosition` on the root UUID. `publishPosition` on a draft UUID is only Publish Changes after a published job was edited. `needsPositionDraft` applies only when the job is already published and has no draft.
