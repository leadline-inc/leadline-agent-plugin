---
name: schedule-candidate-meeting
description: "Use when scheduling a meeting with exactly one Leadline candidate. One createMeeting call. Keep SmartLines literal ({{Candidate Name}}, {{Meeting Host Link}}); never paste the candidate first name into the invite. Not for bulk invites, reschedule, or cancel."
---

# Schedule candidate meeting

Use catalogKey tool names: `searchCandidates`, `listCandidates`, `getCandidate`, `createMeeting`.

Exactly **one** candidate and **one** `createMeeting` call. Write `Hi {{Candidate Name}}`, not `Hi Ada`.

## Steps
1. Resolve **one** candidate. Copy `id`, `firstName`, `lastName`, and `email` into `createMeeting.candidate`. Never invent those fields.
2. Defaults: `isVirtual: true`. Omit `meetingLink` so SaaS generates it. Omit `pickedDate` so the candidate books via `{{Meeting Host Link}}`.
3. Default HTML copy (keep SmartLines literal):

`<p>Hi {{Candidate Name}}!</p><p>My name is {{Recruiter Name}}, I’m on the hiring team here at {{Organization Name}}. I would love to set up some time to chat - If you’re interested, here’s a link to my calendar where you can book time with me:</p><p><a href="{{Meeting Host Link}}" target="_blank">Meeting Host Link</a></p><p><strong>Note:</strong> This is a virtual meeting.</p><p>Looking forward to it!</p>`

4. Host is the current user unless a colleague is named. Omit `meetingHostId` for "you". When a colleague was resolved, pass `meetingHostId` and a `host` snapshot (id plus name or email) for the preview chip.
5. Extra attendees are emails in `attendees`. Associate a role with `positionId` and display-only `positionTitle`. Position SmartLines require `positionId`.
6. If the user names a datetime, pass `pickedDate`, `duration` (seconds), and `timezone`. For in-person, `isVirtual: false` and `location.displayName`. Use `{{Picked Date}}` in the copy, not a typed-out datetime.
7. `includeSignature` is preview-only (default on). SaaS still attaches the host signature on the booking-link email.
8. Call `createMeeting` once. Surface calendar-not-connected or missing meeting-settings errors from the tool.

Never pass more than one candidate id. Do not use bulk `POST meetings`.

## SmartLines (leave these exact tokens in the HTML)

No `positionId`:

| Token | Becomes |
| --- | --- |
| `{{Candidate Name}}` | Candidate's first name |
| `{{Recruiter Name}}` | Host's first name |
| `{{Recruiter Full Name}}` | Host's first and last name |
| `{{Recruiter Email}}` | Host's email |
| `{{Organization Name}}` | Organization name from Admin Hub |
| `{{Company Name}}` | Legacy alias of `{{Organization Name}}` |

Booking link (omit `pickedDate`):

| Token | Becomes |
| --- | --- |
| `{{Meeting Host Link}}` | Booking URL. Put it in `<a href="{{Meeting Host Link}}">` |
| `{{Meeting Link}}` | Same booking URL |

Require `positionId`:

| Token | Becomes |
| --- | --- |
| `{{Position Name}}` | Position title (linked when published) |
| `{{Position Link}}` | Same as `{{Position Name}}` |
| `{{Position Url}}` | Job URL |
| `{{Position Type}}` / `{{Job Type}}` | Position type label, or the stored custom text |
| `{{Position Location}}` | Location, or Remote |
| `{{Position Salary Information}}` | Salary text, or blank when unset |
| `{{Brand Name}}` | Candidate-facing brand on that position |

Named datetime (`pickedDate` + `duration` + `timezone`):

| Token | Becomes |
| --- | --- |
| `{{Picked Date}}` | Formatted meeting datetime |
| `{{Meeting Url}}` | Meeting URL (`{{Meeting URL}}` matches too). Use for the video link on a virtual picked-time invite |
| `{{ICS File}}` | Add-to-calendar file URL. Portal label is "Add to Calendar"; the token is `{{ICS File}}`, not `{{Add to Calendar}}` |
| `{{Reschedule Meeting}}` | Reschedule URL. Not `{{Reschedule Meeting Link}}` |

Do not use `{{Meeting Time}}`. SaaS does not replace it (the portal fills that token in the browser before send). Use `{{Picked Date}}` instead.
