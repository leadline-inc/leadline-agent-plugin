---
name: application-file-answers
description: "Use when the user asks to analyze a resume, or to analyze files on an application, submission, or questionnaire answer. Load before reading those documents. Match each form file answer key to a candidate file, then read by fileId."
---

# Application file answers

Use catalogKey tool names: `getSubmission`, `getSubmissionAnswers`, `listCandidateFiles`, `readCandidateFile`.

A file question on the application form stores the same storage key as the candidate file row created from that upload. `getSubmissionAnswers` returns that key. `listCandidateFiles` returns the same key next to `fileId`. Compare the strings. Do not send a key to any tool.

## Steps

1. Resolve the submission. Copy `candidate.id` from `getSubmission` or `listSubmissions`. Do not invent it.
2. Call `getSubmissionAnswers` for that submission. Collect answers whose `type` is `file`. Skip `videoFile`.
3. Call `listCandidateFiles` with that candidate id.
4. For each file answer, find the listed row whose `key` is identical. Skip the answer when no row matches.
5. Call `readCandidateFile` only when that row's `readable` is true. Pass `candidateId` and `fileId`. Skip images, video, and other unreadable rows.
6. Base the analysis on the returned markdown. Do not describe a resume from its filename. If the read returns an error, say the document could not be read.
