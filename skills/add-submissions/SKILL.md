---
name: add-submissions
description: "Use when adding existing Leadline candidates to one position as submissions. One addSubmissions call for the whole list. Skips people who already applied. Not for creating a new candidate profile or editing application-form answers."
---

# Add submissions

Use catalogKey tool names: `searchCandidates`, `listCandidates`, `getCandidate`, `addSubmissions`.

`addSubmissions` places people who already exist onto one position. `createCandidate` creates a new profile and does not attach someone to a named job.

## Steps
1. Resolve every candidate with `searchCandidates`, `listCandidates`, or `getCandidate`. Copy their ids. Never invent ids.
2. Use the numeric root position id from the delegation or `[position:<id>]`. If a positions result has `parentId`, that root id is the one to pass. Do not call `getPosition`.
3. Call `addSubmissions` **once** with the full `candidatesIds` array, at most 50 ids. Do not call it once per person. If there are more than 50, add the rest in a later call after this one succeeds.
4. Omit `hiringStageId` for Incomplete. Pass a process id only when the user named a stage and that id was provided.
5. Leave `enrollAutomations` false unless the user asked to run stage automations.
6. Tell the user who was created and who was skipped because they already have a submission for that position.
7. If the tool says the position has no application form, say that. Do not retry the call.

The position must already have an application form. Channel, referrer, and backdated dates are not part of this tool.
