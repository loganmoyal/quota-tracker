# GitHub Quota Tracker

A single-file HTML quota tracker for field reps. License + Metered streams, separate Q3 / Q4 / H2 (or Q1 / Q2 / H1) views, and a weighted combined attainment %.

**Live app:** see the GitHub Pages URL in the repo's About panel (right sidebar) or under Settings -> Pages.

The whole app is one file (`index.html`). No install, no server, no accounts. Open it in any modern browser and your data saves to that browser's local storage.

## Features

- Period field drives the labels: type `H1 FY27` and the quarters flip to Q1 / Q2; anything else stays on the H2 / Q3 / Q4 view.
- Editable stream weights (default License 40% / Metered 60%). Editing one auto-balances the other to 100%.
- Per-quarter quotas, License actuals (Aviso / GHAS / GHE), and monthly metered actuals.
- Three attainment boxes per section: License %, Metered %, and a weighted Combined %.
- Export / Import JSON, Print / Save as PDF, Reset.

## How reps use it

1. Open the live URL and bookmark it.
2. Enter your name and period (e.g. `H2 FY26`).
3. Type your per-quarter License and Metered quotas from your comp plan.
4. As deals close, update Aviso / GHAS / GHE per quarter and the monthly metered actuals.
5. Update weekly. Your numbers save automatically to your own browser.

## Privacy

All data lives in the rep's own browser (`localStorage`). Nothing is sent to a server, GitHub, or anywhere else. Each rep's numbers are private to their own machine and browser. Use Export JSON if you want a backup or to share a snapshot.

> Note: data is per-browser and per-device. If a rep switches browsers or machines, or clears site data, their saved numbers will not carry over. Export JSON first if that matters.

## Weighted attainment formula

For each quarter and for the half:

- License % = license total / license quota
- Metered % = metered total / metered quota
- Combined % = (License % x licenseWeight) + (Metered % x meteredWeight)

When both streams are equal, the combined equals that value. That is a property of weighted averages whose weights sum to 100%. The weighting only shifts the result when the two streams differ.
