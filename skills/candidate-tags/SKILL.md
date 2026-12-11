---
name: candidate-tags
description: "Use when listing company candidate tags with listCandidateTags, creating a missing tag with createCandidateTag, assigning tags with assignCandidateTags, or passing tag ids on createCandidate. Match labels case-insensitively; create only when nothing matches."
---

# Candidate tags

Use catalogKey tool names: `listCandidateTags`, `createCandidateTag`, `assignCandidateTags`, `createCandidate`, `getCandidate`.

Candidate tags are company-wide labels (`id` + `label`). They are not position tags (`listPositionTags`). Do not invent labels the user did not ask for.

## Resolve labels to ids

1. Call `listCandidateTags` with `query` set to the label the user named.
2. A match is **case-insensitive exact equality** on `list[].label`. A substring in `query` is not a match.
3. If the named tag is missing from this page and `list.length < total`, page with `skip = previous skip + list.length` until it appears or the list is exhausted.
4. If a match exists, use that row's `id`. Do not call `createCandidateTag`.
5. If nothing matches, call `createCandidateTag` with `{ label }` only. Company comes from the access token. SaaS returns the existing row when that label already exists for the company. If the tool returns 403 (candidate-tags limit), tell the user and stop creating tags.
6. Resolve the full set of labels **once** for a batch. Reuse the same ids on every candidate.

## New candidates

Pass the resolved ids on `createCandidate.tags`. Never pass labels there. Do not call `assignCandidateTags` after a successful create for the same people.

## Existing candidates

Call `getCandidate` when you need the tags already on the profile. A candidate can hold **5** tags. If they already have 5, say so and skip them.

Call `assignCandidateTags` once with every candidate id and the resolved tag ids. That call **adds** tags. It does not replace the set. SaaS silently skips anyone who would go over 5. After the call, tell the user who was targeted (`affected`) and who was already at the limit.

## Permissions

Assigning tags needs Assign/Remove Candidate Tags unless the user is a company admin. Creating tags can fail when the company is over its candidate-tags limit.
