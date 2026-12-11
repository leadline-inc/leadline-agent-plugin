---
name: candidate-files
description: "Use when the user wants chat uploads stored on a candidate profile: attach or add files, or create people from those uploads. Copy upload ids from upload:{id} labels and call attachCandidateFiles."
---

# Candidate files from chat uploads

Use catalogKey tool names: `searchCandidates`, `getCandidate`, `createCandidate`, `attachCandidateFiles`.

Chat files appear as `[Attached document: filename upload:{id}]` or `[Attached image: filename upload:{id}]`. Copy the UUID after `upload:`. Do not invent upload ids or candidate ids.

## Which uploads

- Named files: attach only those upload ids.
- "These files" / "the files" with no narrower name: every upload id in the **latest** user message.
- Do not attach an earlier message's files unless the user pointed at them.

## Existing candidate

"Attach these", "add the files to Ada", "put this on their profile": resolve that person with `searchCandidates` / `getCandidate`. Do **not** create a profile only to hold a file when they already exist.

Call `attachCandidateFiles` **once** with that candidate id and every upload id the user meant.

## New profiles from the uploads

A batch of resumes is one case. Create one candidate per person, then attach **only** the upload ids of the documents that person came from.

- One file per person: that person's `createCandidate` id with that one upload id.
- Two files for one person (resume and cover letter): both ids on that one `attachCandidateFiles` call.
- Do not attach the whole batch to every new profile.

## After attach

Report names that landed in `files`. If `errors` is non-empty, retry `attachCandidateFiles` with only those upload ids. A failed attach is not a failed create.

Company id is taken from the access token. `attachCandidateFiles` copies the chat object; it does not delete it.
