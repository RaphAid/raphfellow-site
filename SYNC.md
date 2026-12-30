# RaphFellow sync

Live site: https://raphaid.github.io/raphfellow-site/
Public repo: https://github.com/RaphAid/raphfellow-site
Private repo: https://github.com/RaphAid/raphfellow
Muse space: RaphFellow, slug fellowship-dashboard

## Simple flow, no export or import

Work in Muse RaphFellow, the site updates automatically about every 15 minutes.
Work on the github.io site, tap Save to Muse once, and Muse reflects it within about 15 minutes.
Export and import remain only as an advanced backup on the site. Normal work needs neither.

## Save to Muse button

One-time setup for Raphael: create a fine-grained GitHub token at https://github.com/settings/personal-access-tokens/new
Resource owner RaphAid. Repository access: only raphfellow-site. Permissions: Contents read and write, nothing else.
Paste it once in the site Save to Muse panel. It is stored only in that browser localStorage, sent only to api.github.com, never committed, and can be cleared with Clear token.
Auto-save toggle: when on and a token is present, stage edits debounce about 2.5 seconds, then commit.
Visitors without a token can browse and edit locally. Save to Muse explains the token is for Raphael only.

Save writes public catalog fields only to data/catalog.json. Before writing it fetches the latest catalog and its sha, merges by fellowship name plus official link, and newer updatedAt wins for public fields. That is the conflict check.
Answers, documents, profile edits and notes on the site stay in that browser and are never sent to GitHub. CV stays private in Muse only.

## Automatic sync

Schedule raphfellow-sync runs about every 15 minutes America/Toronto, silent if no change.
Muse to GitHub: export public fields to data/catalog.json, commit only if changed, site loads it on next visit.
GitHub to Muse: read data/catalog.json, match by name plus official link, update Muse through addfellowship, updatefellowship and setstatus, no duplicates.
Muse private fields, notes, drafts, documents, answers, tasks and CV are never overwritten by GitHub and never sync to public GitHub.

Privacy: no CV, private answers, personal contact details, age, citizenship or BuddyRide registration guesses in the public catalog.
Rules: small open fellowships only, easy to apply, not entrepreneurship heavy, nonprofit and travel first, no PhD scholarships, eligibility checked on official page before adding, nothing submits without Raphael approval of the exact pack, no em-dashes.
