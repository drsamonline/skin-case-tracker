# The six badges on the landing page load from img.shields.io

Found by `node gate-kit.js links` on 2026-12-21. Recorded rather than fixed, because the fix is a
decision only the owner can make.

`docs/index.html` loads six images from `img.shields.io`:

| Badge | What it claims |
|---|---|
| `github/stars/...` | a star count GitHub owns |
| `github/last-commit/...` | a commit date GitHub owns |
| `badge/licence-...` | the licence, which this repository owns |
| `badge/version-7.0-...` | the version, which this repository owns |
| `badge/PWA-...` | that the app installs and works offline |
| `badge/data-stays...` | that the data stays on the device |

**Why this is a finding and not a nit.** The app's whole promise is that it works with no network. A
landing page that asks an image service to describe it has broken that promise on the first screen,
before the app has even started — and it does it in a way nobody notices, because a badge that fails
to load leaves a gap rather than an error.

**Why it is not fixed here.** `drsamonline/badge-kit` draws these locally, and four of the six are
claims this repository owns, so they can be replaced outright. **The other two are counts GitHub
owns**: a local `stars` or `last-commit` badge would be a number frozen on the day it was drawn, and
a stale badge is exactly the false claim badge-kit exists to prevent. So the two GitHub counters need
a decision:

1. **Drop them.** The page states nothing it cannot check. Nothing is lost that the repository page
   does not already show.
2. **Keep them, off the page.** A README badge is not fetched until someone reads the README, which is
   a weaker promise than the app's landing page.
3. **Keep them and accept the exception**, declared in `GATE.json`'s `ignore` list so the check
   records the decision instead of failing on it.

Until one is chosen, `links` stays red on this repository. **A blocked red beats a false green.**
