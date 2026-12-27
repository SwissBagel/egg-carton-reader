# Notes for Claude

**Site:** Egg carton reader, a single self-contained `index.html` published with GitHub Pages at https://swissbagel.github.io/egg-carton-reader/. The owner mostly opens it from an iPhone Home Screen icon ("Egg reader").

## Agreed plan: version label and update banner

The owner decided (Dec 25, 2026) to add the following. **Done in 2026-12-23.15**; keep all three working with every change:

1. **A version label.** Already there: `const VERSION` in `index.html` (date style, e.g. `2026-12-23.14`), shown at the bottom of the page and in the diagnostics report. Bump it with every change.
2. **A `version.json`** file next to `index.html`, holding the same version, e.g. `{"version":"2026-12-23.15"}`. Update it in the same commit as every change, to exactly the same string as `VERSION`.
3. **A "New version available — Reload" banner.** The page fetches `version.json` with `cache: "no-store"` when it loads, when it comes back to the foreground (`visibilitychange`) and every few minutes while open. If the version differs from `VERSION`, it shows a small banner with a **Reload** button that reloads the page. No banner when the versions match, and no permanent Update button.

Why: GitHub Pages publishes changes on its own, but Home Screen copies on the phone can keep an old version. The banner and label make it obvious when a change has arrived.

## Icons

`icon-180.png` is the iPhone Home Screen and tab icon, linked with `apple-touch-icon`. The Home Screen name is set to "Egg reader" with `apple-mobile-web-app-title`.

## Working on this repo

- Keep it one self-contained page, with no build step or frameworks.
- The **Send to Claude** button shares a diagnostics report and picture; ask the owner for one when a scan goes wrong.
- Commit and push to `main`. Pages republishes within a minute or two.
