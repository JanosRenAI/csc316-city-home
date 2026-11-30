# Two ways to call a city home

CSC316 team project by **Xuanang Ren, Yibo Sun and Harris Ahmed**.

A Svelte + D3 data story about renting and buying relative to local income. This repository starts from the working **Milestone 7 / Prototype 1** submission. It is the collaboration baseline for the final project, **not a claim that the final project is complete**.

## Run locally

Requirements: **Node.js 22.12+** (Node 22 recommended), npm and **Python 3**. With nvm installed, run `nvm use` first.

```sh
npm ci
npm run data
npm run dev
```

Open the local address printed by Vite. Keep that terminal running. `npm ci` requires internet access for the initial dependency installation. The website itself uses bundled files and does not require an API key.

The generated JSON/CSV files are already committed. `npm run data` regenerates them from the included original CSV and verifies the expected calculations.

## Build and preview

```sh
npm run build
npm run preview
```

Open the preview address printed by Vite. The build writes a deployable site to `dist/`. Do not double-click `index.html`: data loading needs an HTTP server.

`dist/` and `node_modules/` are generated locally and are not committed. To serve an existing build using Python:

```sh
python3 -m http.server 8000 --directory dist
```

Then open `http://localhost:8000`.

## What works now

- **Two-city comparison:** Tokyo/Chicago rental hook, purchase reveal, selectors for 901 complete cities, reset, hover details and a table alternative. Renting and buying panels together count as one visualization.
- **Country comparison:** 22 countries / 578 matched cities, renting and buying P90/P10 spreads, three sorting options, country selection, details and a table alternative.
- A complete page structure with explanatory text, source/method notes and three clearly labeled static design drafts.

The searchable ranking, centre/outside comparison and rent-peer view are **drafts only**. A clickable map and shared selection across views are **not implemented**.

## Start here for team development

Read [Team handoff](docs/TEAM_HANDOFF.md) for the proposed task, acceptance criteria and final-submission checklist. Read [AGENTS.md](AGENTS.md) before using a coding agent.

Work on a feature branch and open a pull request. Prefer a separate component over rewriting the whole page. Do not push unfinished changes directly to `main`.

## Data and calculations

This is the **2022 Numbeo-based, Kaggle-derived snapshot** carried forward from M6. It is not the earlier 2026 property-index dataset, and M7 did not perform new scraping.

Team source: [source CSV in Yibo's repository](https://github.com/yiboooooooo/numbeo-scraper/blob/main/data/kaggle_cost_of_living_2022.csv).

The exact original Kaggle listing and upstream redistribution terms are not recorded in the available project material. Preserve attribution. No new license is granted for third-party data by this repository. The initial collaboration repository is intended to be private; confirm the appropriate data-publication arrangement before the final public website release.

See [Data dictionary](docs/DATA_DICTIONARY.md) for source aliases, units and formulas.

- Rent burden = 100 × centre one-bedroom monthly rent / average monthly net salary.
- Purchase multiple = 90 × centre purchase price per m² / (12 × average monthly net salary).
- Country spread = P90 / P10 of each city-level indicator, using the same cities for both indicators within a country.
- Raw rows: 4,956; quality flag = 1: 923; complete rent/salary: 922; complete rent/buy/salary: 901.
- Countries require at least 10 matched cities, giving 22 countries and 578 cities.
- Missing inputs are not imputed. Extreme positive values are retained, but are not thereby independently verified. Some unusual records need review.
- Purchase multiples are not mortgage payments or years needed to save. Rental and purchase observations are not matched properties.

`scripts/prepare_data.py` reproduces the M6 values and checks uniqueness, sample counts and alternate spread definitions. `public/data/audit.json` records results and the original source hash.

## Project layout

```text
src/App.svelte            Current page and working visualizations
src/style.css             Current styles
public/data/              Derived JSON/CSV loaded by the website
public/drafts/            Static illustrations of proposed views
data/raw/                 Original CSV and source column dictionary
scripts/prepare_data.py   Data preparation and reproduction checks
docs/DATA_DICTIONARY.md   Field definitions and methods
docs/Milestone7.md        Historical M7 implementation record
docs/TEAM_HANDOFF.md      Current task and delivery checklist
```

## Libraries

- Svelte 5 for interface state and SVG rendering.
- D3 7 for JSON loading, scales and number formatting.
- Vite 8 and the Svelte Vite plugin for development/building.
- Python standard library for data preparation.

Exact dependency versions are pinned in `package-lock.json`.

## Process book and final delivery

- [Team Process Book — M7](https://docs.google.com/document/d/1gQluMHe-jpNIDq2YrdpdgfItbiW4834pI38rLyQYTaI/edit?tab=t.iblz9v3vdaxg)
- [M8 presentation and questions](https://docs.google.com/document/d/1wBY78RQ5QdAPZNlin7PXDtn9vDdE85bej-sqWdL3FrE/edit)

Keep the Process Book in its existing Google Doc. The historical M7 record is retained here for context; it must not be mistaken for the final implementation status. A final PDF, narrated video and public website link still need to be assembled for submission.

AI assistance in M7 code, calculations and documentation is recorded in the Process Book. Team members must understand and review the work they submit.
