# Long-Term Stock Research Dashboard

This repository hosts the mobile-friendly stock research dashboard using GitHub Pages.

## Publish
1. Upload the dashboard HTML file as `index.html` in the repository root.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` will deploy the site after each push to `main`.

The app stores its research library in the browser's local IndexedDB. It does not sync data between devices. Use Export backup / Import backup to transfer records.


## Latest research data
- Sharda Cropchem (SHARDACROP): `data/shardacropchem-2026-12-11.json` (research updated 11 December 2026).
- The dashboard loads versioned research JSON on startup and updates the matching local company record when the research version changes. Other locally stored company records are preserved.
