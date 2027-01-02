# RaphFellow site

Shareable site: https://raphaid.github.io/raphfellow-site/

Small open fellowships for Raphael Aidoo and BuddyRide. Easy to apply, nonprofit and travelling fellowships first, no PhD scholarships, eligibility checked before adding.

Sync, no export or import needed: work in Muse RaphFellow and this site updates automatically about every 15 minutes. Work here and tap Save to Muse once, Muse reflects it within about 15 minutes. One-time token setup is in the site Save to Muse panel and SYNC.md. Export and import are advanced backup only.

Privacy: no CV, no private answers, no personal contact details on this public site. CV stays private in Muse. The token is stored only in Raphael browser and never committed.

## Structure

- `index.html`: the whole site, organized in named sections. Styles first, page markup, embedded catalog fallback, app logic, sync logic, then the video background module at the end.
- `data/catalog.json`: canonical public catalog, 47 fellowships, public fields only. The site loads this on every visit.
- `catalog.json`: mirror of the public catalog.
- `assets/`: campus background video and poster.
- `SYNC.md`: how Muse and GitHub sync both ways.

## Background

Slow muted campus video loop (`assets/campus-bg.mp4`, poster `assets/campus-poster.jpg`), like the BuddyRide website, with a pause and play button. No colour patterns, no shape or circle blob backgrounds, no overdone motion. Content cards stay solid white and readable over a light wash. Reduced motion shows the poster still.

## RaphJobs
Separate RaphJobs page added 2 Jan 2027: aligned jobs, pipeline discovered to offer, Let Muse answer prompts, weekly Monday alert. Public jobs catalog: `data/jobs.json`, public fields only, no CV or contact details.

## Tracker table
Added 2 Jan 2027: one table for fellowships and jobs, grouped Not started, In progress and Completed, with search, type, group, status and initiative filters and deadline, status or name sorting. Public fields only. Jobs load from `data/jobs.json` with an embedded fallback.
