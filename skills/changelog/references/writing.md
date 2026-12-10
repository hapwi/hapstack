# Writing changelogs and release notes

Write a short public summary for people who use the shipped product. Help them spot what is new, what works differently, and what they need to do. Apply the same rules to release highlights and notes published on a forge or store.

## What to include

Include meaningful features, fixes, improvements, removals, and help changes. A change qualifies when it makes a concrete difference to how people use, access, or rely on the product. A fix can matter even if it has no visible interface change.

Always include changes that require users to act, even when they come from internal or packaging work. Examples include moving to a supported version, changing a setting, or using a different download to keep a workflow working.

Skip routine maintenance, dependency updates, refactors, packaging changes, and minor polish unless the change has a concrete user impact or requires action. For example, leave out removing source code from downloadable assets if people can still install and use the product as before and don't need to change their workflow. Leave out work that was undone before release.

## The test for every entry

Read the entry as someone who has only ever used the product. Ask:

1. **Do they know what it is about?** The entry names the feature, screen, task, or part of the product in words they would recognize.
2. **Do they know what is different now?** The entry says what they can do, what works better, what problem is gone, or what action they need to take.
3. **Do they know why it matters?** The entry makes the outcome clear without making the reader infer it from the implementation.
4. **Would they need to ask someone what a word means?** If yes, replace the word.
5. **Does the outcome stand on its own?** It makes sense without a comparison to another product or a story about where the work came from.

Rewrite a useful entry that fails this test. Omit it if there is no meaningful outcome or action to report. For released entries, propose these changes unless the user explicitly asks to rewrite history.

## Rules

- **Lead with the result.** Start with what they can do or what improved: "You can now…", "Search now finds…", "Fixed a problem where…".
- **Describe this product on its own terms.** Leave out comparisons with other products, even when they inspired the change. Name another product only when users need it to understand supported compatibility, an integration, or an action they must take. Comparisons with earlier behavior in this product are fine.
- **Use the product's own words.** Name buttons, menus, pages, and settings the way the user sees them. Internal names such as components, functions, files, database tables, endpoints, flags, and libraries mean nothing to most readers, so use one only when readers type or see it (see **Developer tools**).
- **Describe fixes by the problem people saw, not the cause.** "Fixed a problem where photos sometimes uploaded sideways" beats "Fixed EXIF orientation handling".
- **Be specific.** "Various bug fixes", "Performance improvements", and "Minor updates" tell the reader nothing. Say what got faster or what stopped breaking. Use a number only when it was measured.
- **One outcome per entry, usually one short sentence.** Combine related changes when they deliver the same outcome. Give required steps the space they need.
- **Plain words.** Avoid jargon such as API, cache, refactor, migration, endpoint, dependency, config, race condition, regression, and backend. When a technical word is unavoidable, add a few plain words that explain it.
- **No work or origin narration.** Leave out where a change came from, including which project inspired it or supplied code. Keep source attribution, license notices, and source pins in their designated files. Keep upstream research in PR descriptions or technical docs as appropriate. Leave out test runs, reviews, AI or agent involvement, PR or ticket numbers, commit hashes, people's names, file paths, hostnames, and private details.
- **Calm, friendly tone.** No hype ("revolutionary", "blazing fast", exclamation marks) and no blame.
- **Complete changes only.** Planned or unfinished work belongs in a roadmap, not the changelog.

## When a user has to do something

Put it under **Action needed** at the top of the release. Say:

1. What changed or stopped working.
2. Who is affected.
3. Exactly what to do, step by step, in plain words.

Example: "Saved filters from before this update no longer load. If you used saved filters, open **Filters**, choose **Import old filters**, and save them again."

## Security fixes

Say what is now protected without describing how to attack it. Tell users whether they need to do anything, such as sign in again or update.

Example: "Improved protection for shared links so they can no longer be opened after you turn sharing off."

## Developer tools

When the product is itself a tool for developers, its users are developers. A command or setting they type is part of the product and can appear in an entry. The other rules still apply: describe the change from the user's side, name the command they run rather than the code behind it, and keep the sentence plain.

Example: "`deploy` now asks before replacing an existing site, so you can't overwrite one by accident."

## Examples

| Instead of | Write |
| --- | --- |
| Refactored auth middleware to use JWT refresh tokens. | You stay signed in for 30 days instead of having to sign in again every day. |
| Fixed race condition in upload queue. | Fixed a problem where uploading many files at once sometimes skipped a few. |
| Added CSV export endpoint. | You can now download your reports as a spreadsheet from the **Export** menu. |
| Ported search from another app so it works like that app's search. | Search now finds matches in archived projects. |
| Performance improvements. | Large projects now open about twice as fast. |
| Updated a dependency without affecting users. | Leave out. |
| Updated copy on onboarding modal. | The welcome screen now explains each step more clearly. |
| Deprecated v1 webhooks. | Under **Action needed**: If you use v1 webhooks, open **Settings → Webhooks** and switch to v2 before June 1. |
| Added retry with exponential backoff to the sync worker. | Syncing now keeps trying on its own when the connection is shaky, instead of giving up. |
| Ran tests and verified the fix. | (Leave out. This is how the work was done, not a change.) |

## Format for a new changelog

Use this layout when a project has no changelog yet. When one exists, keep its layout, headings, and date format, and write new entries in its style while applying the rules above.

```markdown
# Changelog

What's new and changed in <Product>, newest first.

## Unreleased

### New
- You can now …

### Improved
- …

### Fixed
- Fixed a problem where …

## 1.2.0 - 2026-03-04

A short highlight sentence, if useful.

### Action needed
- …

### New
- …
```

Section headings, in this order, used only when they have entries: **Action needed**, **New**, **Improved**, **Fixed**, **Removed**, **Security**. Dates use `YYYY-MM-DD` so readers everywhere read them the same way.
