# Implementation audit

- PASS: `npm run build` produces a static `dist/` directory without dependencies.
- PASS: Chromium DOM tests on the equivalent HTML with local assets inlined at 1440×1000 and 390×844: title, portrait load, five publication entries, accepted filter (two entries), all filter, expandable overview, mobile menu toggle and navigation, no horizontal overflow and no JavaScript errors.
- PASS: Visual inspection of both rendered screenshots; white background, readable content, no visible clipping in the initial viewport.
- SUPERSEDED: The previously redacted local PDF has been removed. All CV buttons now point to the supplied Google Drive viewing link. The remote file contents and sharing permissions have not been verified.
- LIMITATION: The browser environment blocks direct local-file and localhost navigation; browser tests used the same built HTML with CSS, JS and image inlined. Actual deployment, external URLs, PDF download behavior, full accessibility audit and Lighthouse scores were not tested.
- LIMITATION: Existing portfolio source repository was not supplied. This is a new frontend based on the CV, not an in-place update to a deployed site.
- LIMITATION: Source CV uses incomplete author lists and provides no official abstracts or BibTeX. Research summaries are explicitly labeled as overviews. Unverified paper PDF links, code links, academic profiles and metrics are omitted.
- LIMITATION: Final hosting URL is unknown, so sitemap generation is conditional on SITE_URL. No live hosting or changes to an external website were performed.
- LIMITATION: Academic references include several institutional and archived researcher profiles; external sites were reviewed for content hierarchy, not independently rendered or benchmarked.

- CV update: Rebuilt `dist/index.html` and verified all three rendered CV anchors use the exact supplied Google Drive URL, open a new tab, and have no local PDF reference.
