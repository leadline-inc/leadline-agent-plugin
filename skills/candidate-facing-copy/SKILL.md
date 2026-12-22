---
name: candidate-facing-copy
description: "Activate when drafting, rewriting, or reviewing candidate-facing position copy: title, job description, requirements, benefits, and pay presentation. Generate full professional copy when the user omits it. Not for search, publish, workflow, or brand setup."
---

# Candidate-facing job copy

Use catalogKey tool names: `createPosition`, `updatePosition`, `getPosition`, `createPositionDraft`.

Activate for writing or reviewing copy candidates see. Skip search, publish, workflow, and brand setup.

If the user only asked for advice, return the review and rewritten text. Call write tools only when they asked to create or update. Published roles: draft workflow first (`positions-draft-publish`) before patching fields.

## Generate when the user omits copy

If the user names a role (title, maybe location or type) and does **not** paste a job description or requirements, **write them**. Do not ask “what should the description say?”

Still ask only for facts the API cannot guess: pay/currency, which listed benefits to attach, location if missing, ids.

Use stack and duties that are **role-typical** for that title (for example Senior Frontend + Web3 → React/TypeScript, wallet UX, on-chain state). Label those lines as typical for the title. Do not invent employer facts: company name, culture slogans, headcount, or fake perks.

## Field map

- **Position Name** → `title` (3–100). Searchable, standard title. One role. No pay, shift, location, emojis, ALL CAPS, or “rockstar / ninja” wording.
- **Job Description** → `description` (HTML: `p`, `ul`, `li`, `strong` only).
- **Requirements** → `duties` as plain text, **one requirement per line** (portal renders each line as a bullet).
- **Benefits** → call `listBenefits` and pass those records' **ids** on `benefits`. Propose only titles from that list. If none fit, leave benefits empty. Never invent a benefits package.
- **Pay** → `salary`, `maxSalary`, `currency`, `salaryType`. Currency codes: `USD`, `EUR`, `INR`, `JPY`, `ILS`. `salaryType`: `Salary` (per year), `Hourly`, `Weekly`, `Monthly`, `Daily`, `Hidden`. Pass the same figures the user named in major units (`50000` for $50,000). Always pass `currency` with salary. Rover converts to storage units; do not multiply. Never invent a number or a currency. If the user does not name a currency, ask. Restate the same figures in `description` with matching currency name or usual symbol. Prefer whole units for JPY. When the user already named numbers, recommend a realistic range (max greater than min; avoid “up to” or huge spans). Do not invent a number to fill that range. Hiding pay (`Hidden`) lowers apply rate and can fail board display where pay transparency applies — hiring practice, not legal advice. Name commission-only or base-plus-commission in plain language.
- **Job type / remote / location** → `jobType`, `remoteType`, and `location` on `createPosition` or `updatePosition`. Send stored values: `jobType` `full-time`, `part-time`, `third-party-contract`, `project-contract`, `fixed-term`, `internship`, `new-graduate`, `volunteer`; `remoteType` `Onsite`, `Fully Remote`, `Hybrid Remote`. Speak Full-time, Part-time, Third-Party Contract, Project Contract, Fixed Term, Internship, New Graduate, Volunteer, In Person, Fully Remote, Hybrid. If the user or the loaded position already has a value outside that list, pass that custom string through (job type up to 50 characters, remote up to 30). Do not send the word Other. Prose must match these fields. One location per position. If the user did not set `jobType`, default most professional roles to `full-time`. Do not guess `Fully Remote`. Say the default in the chat summary.
- **Named place** → fill every `location` field that place determines: `city`, `stateCode` (1–3 characters), `stateName`, `countryCode` (exactly 2 letters), `countryName`. Example: Sarasota, FL → city `Sarasota`, stateCode `FL`, stateName `Florida`, countryCode `US`, countryName `United States`. Set `streetAddress` and `postalCode` only when the user gave that address or code. Do not pick one street or ZIP for a whole city. Do not invent a place the user never named. Fully remote with no place stays without `location`.
- **Close date** → mention `showCloseDate` only when deciding whether candidates should see a deadline. Evergreen roles stay hidden.

Leave `education` and `experience` unset. Qualifications belong in `duties`.

Do not set workflow, questionnaire, pages, tags, or collaborators from this skill.

## Description requirements (`description`)

Reject a title-restating intro (“We are looking for {title}”) or two thin `<p>` tags.

- **Shape:** write as much as the user's facts support. Prefer an overview of 3–7 sentences, then a **Key Responsibilities** block in the same `description` HTML (`<ul><li>` for the responsibilities), when the title can carry that shape. If it cannot, write fewer sentences and say what is missing. Phone-scannable. Do not invent pay, place, or employer facts to reach the preferred length.
- Schedule or remote **only if known**; otherwise omit rather than invent. When a place was named, mention it in the overview and send the full `location` object.
- Preferred (nice-to-haves), labeled as such, stay in `description`.
- Pay restatement **only if** `salary` / `maxSalary` / `currency` were given.
- No apply-by-email, no keyword stuffing, no ALL CAPS.

## Duties (`duties`)

Prefer **3–9** must-haves when the material supports them, **one sentence per line**. Write fewer when it does not. Label role-typical lines as typical for the title. Skills and credentials the job cannot run without. No years-of-experience theater unless the user asked. Avoid gendered, age-coded (“digital native”, “recent grad”), or pedigree screens that are not bona fide. Nice-to-haves stay in `description`.

## Output

**Review:** for each field, what is weak, replacement copy, one-line reason.

**Write:** values ready for `createPosition` / `updatePosition`, plus anything still missing (pay, currency, confirmed benefits, location).
