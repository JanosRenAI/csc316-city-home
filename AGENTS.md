# CSC316 collaboration instructions

This repository contains the M7 baseline for the team's final project. Start with README.md and docs/TEAM_HANDOFF.md. Implement only the task assigned by the team.

## Data and scope

- Preserve data/raw/ as original reference data. Do not replace the 2022 snapshot or silently change indicator definitions.
- Regenerate public/data/ with `npm run data` if needed; do not hand-edit derived values to change a finding.
- Do not call purchase multiples years of saving, or country spreads national affordability levels.
- Keep actual results separate from schematic draft images and planned interactions.
- Do not claim new scraping, user testing, completed map interactions or new team feedback without evidence.

## Work independently

- Use your own feature branch and open a pull request.
- Prefer a component under src/lib/ with local styles. Keep edits to src/App.svelte and src/style.css small and explicit to reduce conflicts.
- Avoid broad dependency upgrades or page redesigns while implementing one view.
- Document any added dependencies and setup steps.
- Do not deploy the site, publish data, change repository visibility or invite collaborators unless the user specifically requests that work.

## Verify your change

- Run `npm run data` and `npm run build`.
- Check affected interactions in a browser, including empty/few-result cases, reset and a narrow screen. Confirm labels and units remain readable.
- Describe what works, what remains unfinished and how to reproduce the check in your pull request.
- Never include tokens, local credentials, private evaluation forms, node_modules or unrelated coursework in a commit.
