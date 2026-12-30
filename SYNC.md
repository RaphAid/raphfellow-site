# RaphFellow sync

Live site: https://raphaid.github.io/raphfellow-site/
Public repo: https://github.com/RaphAid/raphfellow-site
Private repo: https://github.com/RaphAid/raphfellow
Muse space: RaphFellow, slug fellowship-dashboard

## How it works

Canonical public catalog: data/catalog.json in the public repo. Public fields only: name, organization, category, tags, deadline, award, location, eligibility, eligibility status and check, effort, components, fit, why fit, screen note, public pipeline stage, official link, updatedAt.

Muse to GitHub: daily sync exports the Muse catalog public fields to data/catalog.json, commits only if changed, and the github.io site loads it on next visit. Embedded catalog in index.html is only a fallback.

GitHub to Muse: daily sync reads data/catalog.json and any committed public changes, matches by fellowship name plus official link, and updates Muse through addfellowship, updatefellowship and setstatus. No duplicates. Raphael notes, drafts, documents, answers, tasks and CV in Muse are never overwritten by GitHub.

Site edits: pipeline stage, notes, answers, documents and profile edits on github.io save in that browser and are marked pending sync. Export or copy the sync pack and give it to Muse, or commit it to the private repo, and the next sync reflects it in Muse. A public website cannot write privately into Muse by itself, so this step is required. Do not commit a sync pack to the public repo.

Conflict rule: newer updatedAt wins for public fields. Muse private fields always win and never sync to public GitHub.

Privacy: CV, private answers, personal contact details, age, citizenship and BuddyRide registration guesses never sync to public GitHub. Private repo holds sync log and backup catalog only, no CV unless Raphael explicitly approves saving it there.

Rules: small open fellowships only, easy to apply, not entrepreneurship heavy, nonprofit and travel first, no PhD scholarships, eligibility checked on official page before adding, nothing submits without Raphael approval of the exact pack, no em-dashes.

Schedule: raphfellow-sync, daily morning America/Toronto, silent if no change, report only conflicts or new fellowships.
