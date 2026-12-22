---
name: candidate-links
description: "Use when listing a candidate's profile links with listCandidateLinks, adding, replacing, or clearing them with assignCandidateLinks, or passing links on createCandidate. getCandidate does not include links."
---

# Candidate links

Use catalogKey tool names: `listCandidateLinks`, `assignCandidateLinks`, `createCandidate`.

Links are hrefs on the candidate profile (LinkedIn, portfolio, personal site). Each stored row has `id`, `href`, and optional `icon`. Do not invent links the user did not name.

## Show current links

Call `listCandidateLinks` with the candidate id. Summarize `href` values. An empty list means the profile has no links.

## New candidates

Pass `links` on `createCandidate` as `{ href, icon? }`. A host such as `mi.com` is valid. Do not call `assignCandidateLinks` after a successful create for the same person.

## Existing candidates

Before a delete or replace, call `listCandidateLinks` so the remaining set is chosen from real hrefs.

Add: call `assignCandidateLinks` with `mode: "add"` and only the new links. The tool keeps current rows and their ids.

Replace or delete: call `assignCandidateLinks` with `mode: "replace"` and only the links that should remain. An empty `links` array removes all links.

Do not pass stored `id` values. The tool loads current rows and reuses ids when the href already exists.
