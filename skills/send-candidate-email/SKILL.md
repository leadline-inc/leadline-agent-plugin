---
name: send-candidate-email
description: "Use when emailing 1–50 Leadline candidates who share one subject and body. One sendEmail call with a candidates array. Personalize with literal {{Candidate Name}}; never one call per person. Not for SMS, template editing, or different copy per recipient."
---

# Send candidate email

Use catalogKey tool names: `searchCandidates`, `listCandidates`, `getCandidate`, `listMessagingTemplates`, `sendEmail`.

SaaS sends the same `subject` and `message` to every id in `candidates` and replaces `{{Candidate Name}}` with that person's first name. Put all 1–50 snapshots on **one** `sendEmail`. Call again only when the user asked for different copy.

- Wrong: three `sendEmail` calls whose bodies say "Hi Ada", "Hi Ben", "Hi Cam".
- Right: one `sendEmail`, `candidates: [Ada, Ben, Cam]`, message `<p>Hi {{Candidate Name}}</p>`.

## Steps
1. Resolve every recipient with `searchCandidates`, `listCandidates`, or `getCandidate`. Never invent `id`, `firstName`, `lastName`, or `email`.
2. Copy each snapshot into `candidates`.
3. If the user wants a template: `listMessagingTemplates` with `type: 'email'`, then copy that template's `subject` and `message` unchanged. Set `templateId` when a template was chosen.
4. Otherwise compose HTML `subject` and `message` with the SmartLines below. Write the token, not a real name, email, or position title.
5. If the copy uses a position SmartLine, set `positionId`.
6. `includeSignature` defaults on; set false only when the user asks to omit the signature.
7. Call `sendEmail` once. That call sends immediately. Confirm recipients, subject, and body before the call.

## SmartLines (leave these exact tokens in the HTML)

No `positionId`:

| Token | Becomes |
| --- | --- |
| `{{Candidate Name}}` | That recipient's first name (per person, on this one call) |
| `{{Recruiter Name}}` | Sender's first name |
| `{{Recruiter Full Name}}` | Sender's first and last name |
| `{{Recruiter Email}}` | Sender's email |
| `{{Organization Name}}` | Organization name from Admin Hub |
| `{{Company Name}}` | Legacy alias of `{{Organization Name}}` |

Require `positionId` (same position for everyone on this call):

| Token | Becomes |
| --- | --- |
| `{{Position Name}}` | Position title (linked when the position is published) |
| `{{Position Link}}` | Same as `{{Position Name}}` |
| `{{Position Url}}` | Job URL. `{{Position URL}}` matches too |
| `{{Position Type}}` | Position type label (Full-time, Third-Party Contract, …) or the stored custom text |
| `{{Job Type}}` | Same as `{{Position Type}}` |
| `{{Position Location}}` | Location, or Remote |
| `{{Position Salary Information}}` | Salary text, or blank when unset |
| `{{Brand Name}}` | Candidate-facing brand on that position (not the organization name) |

Do not use landing-page-only tokens (`{{Job Description}}`, `{{Requirements}}`, `{{Benefits}}`, `{{Remote Type}}`) or meeting-only tokens (`{{Meeting Host Link}}`, `{{Picked Date}}`, `{{ICS File}}`) in `sendEmail`.

Do not send SMS. Do not create or edit templates.
