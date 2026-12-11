---
name: candidate-activity-logs
description: "Use when reading a candidate Activity tab, timeline, or “what happened” question: notes, emails, SMS, meetings, files, profile edits, tags, submissions, availability, block/unblock. Load before narrating listCandidateEvents rows."
---

# Candidate activity logs (`candidates_events`)

Tool: `listCandidateEvents` (catalogKey). Path `users/candidates/:candidateId/events`. Newest first.

This tool is **only** the candidate Activity table. It does not include ATS sync history or HRIS logs. Submission stage timelines live on a different API.

## Row shape

- `category` / `type` — stored enums. Category is derived from type on write.
- `content` — JSON payload. New writes set `contentSchemaVersion: 2` (flat fields). Older rows may nest the payload under `content.data`.
- Actor is joined `user` (`firstName` `lastName`). Missing `user` / `userId` means system- or candidate-driven (application, automated message, inbound reply).
- Optional `positionId`, `flow` (`{ id, name }` for a message flow).
- `sent` / `received` are stored as category `text_message`. Email vs SMS is `content.channel` (`email` | `sms`). On pre-v2 rows the channel may be `content.type` instead of `content.channel`.

## Filters

- Prefer `category`. SaaS accepts `type` on the DTO but the list query does **not** apply a type WHERE.
- Pass `category: email` as given. SaaS remaps it to `text_message` plus content channel `email`.
- `category: note` also returns hiring-stage rows (`submission` + `update_candidate_hiring_stage`).
- `startDate` is required when `endDate` is set. Default page size 20.

## How to read each type

### Messages — `sent` (outbound) / `received` (inbound)

Content: `channel`, `message`, `messageId`, `status`; optional `subject`, `attachments`, `optType`, `initiator`, `isSystem`, `conversationId`, `meeting`, `workflowId` / joined `flow`.

- `channel: email` vs `sms` (or legacy `content.type`).
- `optType` `START` = opt-in, `STOP` = opt-out.
- `isSystem` or automated initiator → automated send, not a recruiter composing.

### Notes — `note_create` / `note_update` / `note_delete`

Content: `noteId`; optional `text`, `submissionId`, `addedFiles` / `removedFiles` (`{ fileId, name, type? }`).

### Files — `file_upload` / `file_delete`

Content: `fileId`, `name`, `type`, `size`; optional `uploadType`, `submissionId`. Ignore storage `key` in summaries.

### Profile created — `profile_created`

Snapshot: `firstName`, `lastName`, `email`, `phoneNumber`; optional `source`, `positionTitle`, `availabilityStatus`, tags.

- `user` present → recruiter created the profile.
- No `user` and `positionTitle` present → created by submitting an application for that position.

### Profile updated — `profile_updated`

`content.changed` is a field map:

- scalar fields: `{ old, new }` (name, email, phone, links, availability, …)
- tags: `{ added, removed }`

Current tag edits are written as `profile_updated`, not `tags_updated`.

### Legacy tags — `tags_updated` / category `tags`

Older tag diff. Read `changed.tags.{added,removed}`. Pre-v2 rows may use `added` / `removed` / `addedTags` / `removedTags` at the content root.

### Availability / block

- `availability_status_updated` (legacy): `{ availabilityStatus, previousStatus? }`.
- `update_candidate_blocked` / `update_candidate_unblocked` (current writers): same availability shape. New value may be implied (Blocked / Active) when `availabilityStatus` is missing.

### Meetings

- `scheduled_candidate` — current writer for schedule / reschedule / attendee change. `scheduled_recruiter` is legacy.
- Content: `pickedDate`, `previousPickedDate`, `wasModified`, `candidateAddedToMeeting`, `candidateRemovedFromMeeting`, `host`, `attendees`, `position`, `duration`, `isVirtual`, `meetingService`, `changed` (diff), `message` / `subject`.
- `meeting_canceled_by_candidate` / `meeting_canceled_by_recruiter` — same meeting payload; optional cancel `message`.

### Submissions on this feed only

- `submission_received` — application received (often position title in content).
- `submission_delete` — `{ submissionId, position?: { id, title } }`.
- `update_candidate_hiring_stage` — hiring-stage / reject row on this table (often a position title). Not the full submission-events stage timeline.

## Narrate

State actor, time, what changed, and ids (candidate, position, note, file, meeting) in plain text. Do not invent fields that are absent. Do not treat missing ATS/HRIS rows as “no activity.”
