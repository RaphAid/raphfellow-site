# RaphFellow site

Shareable site: https://raphaid.github.io/raphfellow-site/

Small open fellowships for Raphael Aidoo and BuddyRide. Easy to apply, nonprofit and travelling fellowships first, no PhD scholarships, eligibility checked before adding.

Sync, no export or import needed: work in Muse RaphFellow and this site updates automatically about every 15 minutes. Work here and tap Save to Muse once, Muse reflects it within about 15 minutes. One-time token setup is in the site Save to Muse panel and SYNC.md. Export and import are advanced backup only.

Privacy: no CV, no private answers, no personal contact details on this public site. CV stays private in Muse. The token is stored only in Raphael browser and never committed.

## Structure

- `index.html`: the whole site, organized in named sections. Styles first, page markup, embedded catalog fallback, app logic, sync logic, then the motion background module at the end.
- `data/catalog.json`: canonical public catalog, 46 fellowships, public fields only. The site loads this on every visit.
- `catalog.json`: mirror of the public catalog.
- `SYNC.md`: how Muse and GitHub sync both ways.

## Background

Live interactive motion: flowing ribbon waves on a canvas, pointer and touch bend the ribbons. No shape or circle blob backgrounds. Content cards stay solid white and readable. Reduced motion gets a still frame.
