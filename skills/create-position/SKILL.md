---
name: create-position
description: "Use when creating one or more Leadline positions: shared workflow, brand, benefits, tags, landing, and post-submit choices, then one create per role."
---

# Create a position

Use catalogKey tool names: `createPosition`, `updatePosition`, `listWorkflows`, `listBrands`, `listBenefits`, `listPositionTags`, `listPages`, `getPage`, `listPositionChannels`, `getApplicationForm`, `updateApplicationForm`, `getPositionCustomization`, `updatePositionCustomization`.

SaaS creates an unpublished position from `title` alone. The subscriber assigns the default workflow and brand when those ids are omitted, creates default channels, and creates the default application form with `resumeUpload`. Do not invent a workflow, brand, benefit, tag, or page.

## Copy before create

Draft `description` and `duties` in chat before `createPosition` (skill `candidate-facing-copy`). Write as much as the user's facts support: prefer an overview of 3–7 sentences plus Key Responsibilities, and 3–9 one-sentence requirements, when the title can carry that shape; otherwise write less and label role-typical duties as typical for the title. Do not invent pay or currency. When the user names pay, pass those figures in major units with `currency`; Rover converts to storage units — do not multiply. When the user names a place, pass `location` with `city`, `stateCode`, `stateName`, `countryCode`, and `countryName`. Add `streetAddress` and `postalCode` only when the user gave them. Do not invent a place, a street, or a ZIP. Fully remote with no place omits `location`.

## One clarification for a batch

When several roles are created together, ask **once** for the shared choices, then call `createPosition` once per role in parallel. Do not re-ask per position.

Shared choices: workflow, brand, benefits, required position tags, landing type, and post-submit pages (or an external / pre-apply redirect). Put the same required-tag `customFields` on every `createPosition` in the batch. Do not create the jobs and attach tags afterward.

## Workflow and brand

Call `listWorkflows` and `listBrands`.

- If the user named one, pass that id.
- If they did not, and a default exists, **omit** `workflowId` / `brandId` so SaaS sets the default. Do not offer the other rows.
- If there is no default and more than one choice, ask once.
- Create a workflow or brand only when the user explicitly asks. If the list is empty, say so and do not invent one.

## Benefits

Call `listBenefits`. Propose only returned titles. Pass those records' **ids** on `benefits`. If none fit, leave benefits empty. There is no create-benefit tool.

## Application form

Ask once whether to generate questions. New positions are unpublished, so `editMode` from `getApplicationForm` is `update`. Keep `resumeUpload`. 1–15 questions is guidance, not an API cap. Follow skill `application-forms`: `title` and optional `description` only, no sub-rows.

## Landing

If the user wants Application Form, do not set `landingId`. A landing page is optional for publish. Otherwise pick a `type: landing` page from `listPages` and set `landingId`. Call `getPage` only when the user needs details beyond that tiny row (`settings`, `prevStatus`, `version`).

## Post-submit

Publish needs match and not-a-match page ids, **or** an external / pre-apply redirect. Call `listPages` with `type` `matches` or `not-matches` and set `matchPageId` / `notMatchPageId` on `updatePosition`, or use skill `position-customizations`. Say the job stays unpublished until one of those is done.

## Required position tags

Call `listPositionTags` before the first `createPosition`. Each tag has `id`, `title`, `required`, and `options`. Each option has `id`, `title`, and `value`. SaaS stores the option `id`, never `value` or `title`.

If any tag has `required: true`, every `createPosition` in the batch includes `customFields` for each required tag:

`[{ tagId: "<tag id>", optionIds: ["<option id>", "<option id>"] }]`

- `tagId` is the tag `id`.
- `optionIds` are `options[].id`. One tag can take several option ids. The tool sends `{ "<tag id>": "<option id>,<option id>" }`. The tag id is the key only. Do not put it in the value. Do not pass `options[].value`.

Choose options once for the batch:

- One option on a required tag: use that option `id`. Do not ask.
- The user named an option, or the job text matches one option `title`: use that option `id` on the first `createPosition`.
- Nothing matches: ask once for every required tag, then create. Do not guess.

Optional tags stay off `customFields` unless the user picks them. `updatePosition` uses the same `customFields` shape only when tags on an existing position change.

## Pages, tags, or benefits the user wants created

Rover cannot create pages, position tags, or benefits. Return the portal route and, if they want steps, delegate to `knowledge-agent`.

- Brands: `/admin-hub/company-information#brands` (`getPortalLink` resource `brands`).
- Position tags: `/admin-hub/position-tags` (portal page `adminHub`, segment `position-tags`).
- Pages: `/advertise/pages` (advertise page view `list`).

## Channels

Do not create channels. After create, call `listPositionChannels` and share each `jobUrl`. If `jobsPortalConfigured` is false, say the jobs host is not configured.
