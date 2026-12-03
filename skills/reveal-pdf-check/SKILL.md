---
name: reveal-pdf-check
description: Verify actual PDF exports when creating, editing, or deploying a Reveal.js deck. Use for Reveal.js slide work even when PDF export is implicit, and for troubleshooting ?print-pdf, blank slides, or broken pagination.
---

# Verify Reveal.js PDF export

1. Open the finished deck in Chrome or Chromium with `print-pdf` in the query string, before any `#/…` slide hash. Use the local or preview URL for code changes and the live URL after an authorized production deploy.
2. Wait for Reveal's print layout to finish and fonts and images to load. In versions that expose it, wait for `pdf-ready` or confirm the generated `.pdf-page` elements are in place. Export an actual PDF with backgrounds enabled. When using DevTools `Page.printToPDF`, set `printBackground: true` and `preferCSSPageSize: true`.
3. Check the PDF page count and order against the deck, accounting for intentional fragment or speaker-note pages. Inspect rendered pages for blank or clipped slides, hidden animated content, missing assets, and visible presentation controls. Include the first and last pages and any pages affected by the changes.

If export fails, inspect the print layout before editing. Reveal may wrap slides in `.pdf-page`, so CSS that targets only direct children of `.slides` can stop applying. Check for custom animations that hide content and controls or widgets that carry into print. Fix the issue within scope and export again. After changing shared CSS or initialization, also check normal presentation mode.

Before calling the work done, report how many pages the PDF contained and where it was verified. If export is blocked, report the specific blocker and mark PDF verification as incomplete. Keep test exports temporary unless the user requests a PDF.
