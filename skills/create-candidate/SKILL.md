---
name: create-candidate
description: "Use when creating one or more Leadline candidate profiles with createCandidate, including a batch from resumes. One create per person. Candidate location is a follow-up."
---

# Create a candidate

Use catalogKey tool names: `createCandidate`, `attachCandidateFiles`, `listCandidateTags`, `createCandidateTag`.

`createCandidate` persists a new profile and a default Applied submission. It does not place someone on a named position, and it does not store a candidate location.

## Fields

Required: `firstName`, `lastName`, and either `email` or `phoneNumber`.

Optional: `tags`, `company`, `availabilityStatus`, `isFavorite`, `links`, `color`.

Named tags: load skill `candidate-tags`. `tags` are numeric ids from `listCandidateTags` or `createCandidateTag`, never labels.

Named links: load skill `candidate-links`.

Resume content from attachments should inform the profile. Do not duplicate large resume blocks in chat.

Chat uploads that should live on the profile: load skill `candidate-files` and call `attachCandidateFiles` after create, with only that person's upload ids.

## Batch

When multiple candidates are requested, call `createCandidate` once per person in parallel (separate tool calls in the same step). That pattern is only for `createCandidate`.

## After create

Summarize with the real Leadline candidate id and contact fields.

Then load skill `candidate-location`. If the prompt or attached source already named a place, that skill assigns it. If not, it offers once. Do not block the create on location, and do not invent a place.
