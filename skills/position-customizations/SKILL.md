---
name: position-customizations
description: "Use when a position should send candidates to an external URL or a pre-apply redirect instead of match and not-a-match pages."
---

# Position customizations

Use catalogKey tool names: `getPositionCustomization`, `updatePositionCustomization`.

Customization is a separate row keyed by the position's **numeric** `id`, not a field on the position. Pass a UUID or a numeric id; the tools call the API with the numeric id.

Call `getPositionCustomization` before changing anything. `updatePositionCustomization` is the write and runs immediately. There is no bulk tool and no delete tool. The same settings can be applied to each position in a batch after one clarification, as a separate update per position.

## What replaces match and not-a-match pages

Publish accepts either both page types, or one of these flags:

- `redirectToExternalUrl: true` plus an https `redirectUrl` and `redirectAlertMessage`. This replaces match / not-a-match pages.
- `preApplicationRedirect: true` plus an https `preApplicationRedirectUrl`. Optional `preApplicationRedirectMessage`. This skips the same page check.

Leave the flags off when the user assigned `matchPageId` and `notMatchPageId` instead. Do not invent URLs.
