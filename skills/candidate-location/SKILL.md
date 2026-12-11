---
name: candidate-location
description: "Use when setting or clearing the candidate location with assignCandidateLocation or deleteCandidateLocation, and after createCandidate when a candidate location might be set. One shared city, region, and country for up to 100 candidates. This is not the position job location."
---

# Candidate location

Use catalogKey tool names: `assignCandidateLocation`, `deleteCandidateLocation`.

This is the location on the candidate profile (`city`, `region`, `countryCode`, optional `postalCode`). It is not the position job location on `createPosition` / `updatePosition` (`stateCode`, `stateName`, `countryName`).

Do not invent a city, a region, or a country. `region` is the state, oblast, or province **name** (`Florida`, `Kyiv Oblast`), not a 2-letter code. `countryCode` is ISO alpha-2 (`US`). Pass `postalCode` only when the user gave one.

## After create

`createCandidate` does not accept a location. Set it afterward with `assignCandidateLocation`. Do not block the create on this question.

A place counts as given only when the user message or an attached source already states city, region, and country. Do not infer one from a phone area code, a company name, or a partial hint.

When the place is given, do not ask. After the creates succeed, call `assignCandidateLocation` with the new ids. One call when they share a place; one call per place when they differ. The same call covers one id or a batch of up to 100.

When the place is missing, do not call the tool and do not invent a place. After the create summary, ask once, in one sentence, whether to add a location. One question covers the person or the whole batch. If they name a place, follow Assign. If they decline or move on, stop.

Mixed batch: assign the people whose source already had a place, and offer only for the rest.

## Assign

Call `assignCandidateLocation` once when every selected candidate gets the **same** place. `candidateIds` is 1–100 ids copied from this run. A different place per person is a separate call.

The write **replaces** the candidate location. Omitting `postalCode` clears any postal code already stored. SaaS drops ids that are not in the company. After the call, tell the user the `updatedIds`. If `updatedIds` is shorter than the request, name who was skipped.

## Delete

Call `deleteCandidateLocation` once with every candidate id whose candidate location should be removed (1–100). That call removes the listed locations. Tell the user `deletedIds`. That list is only people whose location was removed. A shorter list means those ids were skipped (no location, or not in this company). Empty `deletedIds` means nothing was removed.
