# Long-Term Stock Research Dashboard

This repository hosts the mobile-friendly stock research dashboard using GitHub Pages.

## Publish
1. Keep `index.html` in the repository root.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` deploys after each push to `main`.

## Central research library
- `data/index.json` is the manifest for centrally published company reports.
- Each manifest entry points to a versioned JSON report in `data/`.
- On startup, the dashboard fetches the manifest and loads every published report.
- When a report's `researchVersion` changes, the browser's copy is refreshed from the central record.
- The central library is shared across devices; browser-only edits and quarterly notes remain local to that browser.

## Publishing a new full report
The dashboard is a static GitHub Pages site. It deliberately contains no GitHub write token or secret in browser code. Therefore it cannot safely write directly to the repository from the public webpage.

For each completed ChatGPT research report, publish a versioned JSON file under `data/` and add/update its entry in `data/index.json`. The assistant can do these repository updates using the connected GitHub integration after completing the report. The dashboard then picks it up on refresh across devices. No paid hosting or database is required.

## Existing records and backups
Older records that were only summaries remain labelled as summaries; they must not be represented as reconstructed full reports. Use **Export backup / Import backup** to transfer any browser-only edits or notes between devices.
