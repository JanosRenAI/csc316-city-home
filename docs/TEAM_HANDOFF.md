# Final-project team handoff

## Starting point

This repository is the working M7 baseline. Its two visualizations and data pipeline already exist. The assignment now requires a finished public web-based data story, not just the M7 prototype. Incorporate actual TF feedback before settling the final scope; no new feedback is assumed in this document.

## Proposed task for the teammate working tonight

**Implement the rent-peer comparison view: select a city, find cities with similar rental burdens, and compare their purchase multiples.**

Suggested branch: `feature/rent-peer-comparison`.

Build a separate Svelte component, suggested path `src/lib/RentPeers.svelte`. Keep it usable with the current dataset and straightforward to connect to later shared city selection. This task implements the existing design direction; it does not establish that the course has accepted the view as novel.

### Selection rules

1. Use the existing city records from public/data/cities.json. Only cities with non-null rent_burden and purchase_multiple are eligible (901 in the baseline).
2. Use the existing `id` (country + city) as the identity. Display both city and country in search results.
3. Let a reader search for and select a city. Exclude that city from the candidate peers.
4. Default to peers within ±5 **percentage points** of the selected city's rent burden. A 40% reference therefore admits 35%–45%, not a relative ±5% range.
5. Sort eligible peers by absolute rent-burden difference, breaking ties by stable city ID. Display up to six peers, plus the selected city. Expose the tolerance and result count; if fewer qualify, show fewer.
6. Do not silently change the underlying data or exclude extreme values only to improve the picture.

### View and interaction

- Keep city rows aligned across rental similarity and purchase-multiple columns. Give each axis an explicit label and unit.
- Show exact rent burdens (%) and purchase multiples (× annual net salary).
- Explain the selected reference city and why these peers were chosen.
- Provide city selection, a tolerance control and reset. Let clicking a peer make it the selected city if that interaction is ready; preserve keyboard access.
- Offer persistent values or a table alternative so hover is not the only way to read the data.
- Explain that purchase multiples are not years needed to save, and that the figures are historical city averages.

### Integration boundary

Pass the loaded city array into the component instead of downloading another dataset. A useful proposed interface is `cities`, `selectedCityId` and `onSelectCity(id)`. Coordinate any changes to this interface in the PR; do not assume that the current App.svelte already supplies shared selection across all charts.

Xuanang will coordinate main-page integration and existing-chart revisions. Avoid rewriting App.svelte or the global stylesheet as part of this component task. A map and geographic coordinates are outside this task.

### Ready for review when

- The view runs locally using real data, not fictional draft values.
- Selecting a city updates the peer set and purchase values correctly.
- The selected city is not repeated as a peer; zero/fewer-than-six results are handled clearly.
- Reset works, controls can be used with a keyboard, and the layout is readable on a narrow screen.
- Data reproduction and the production build pass.
- The PR has brief run instructions, a screenshot and known limitations.

## Existing issues for integration

- Figure 1's heading says “Similar rent,” but the comparison concerns **rent burdens**, not equal dollar rents.
- Its introductory Tokyo–Chicago text stays fixed after changing cities. Separate the default example from exploration or update the copy with the selection.
- Figure 2 measures relative within-country spread. It is a related finding, not direct proof that similar-rent cities usually have different purchase multiples.
- Investigate unusually large source values. A quality flag and positive numeric input do not establish source accuracy.
- The prototype's map, ranking, centre/outside view and rent-peer view are not all working features. Label their actual status accurately after integration.

## Final submission checklist

Deadline supplied by the course: **Tuesday, December 1, 2026, 12:00 pm (noon)**. Confirm the course/Quercus timezone. Aim to finish development, integration and recording before the final morning.

- [ ] Merge and test the chosen final interactions; review actual TF feedback.
- [ ] Publish a working public website on GitHub Pages or another host, and test it as an outside visitor.
- [ ] Resolve the data-publication arrangement and preserve attribution before public release.
- [ ] Update the Process Book with all previous milestones, final decisions, innovative visualization/interaction designs, active member names and the public website link; export a clean PDF.
- [ ] Storyboard and record a narrated screencast, **no more than two minutes**, with clear sound; MP4/H.264 is a suitable format.
- [ ] Include the README, complete code, data and field descriptions.
- [ ] Assemble a single final ZIP; one designated teammate submits it.
- [ ] Every member separately completes the final self/peer evaluation form provided by the course.

Uploading this repository is a collaboration handoff. It does not itself deploy the public website, record the final video or submit the assignment.
