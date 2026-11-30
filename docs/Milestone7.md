# Milestone 7 | Prototype 1

## Renting and buying can tell different stories

Project: Buying a Home Across Global Cities. Prototype title: Two ways to call a city home.
Audience: working-age people considering a long-term move, who may rent first and hope to buy later.
Main message: Cities with similar rent burdens can have very different home prices relative to local income, so readers should compare both.

## Team member documentation

Active participants in this M7 submission, confirmed by the team representative: Xuanang Ren, Yibo Sun and Harris Ahmed.

Responsibility allocation continues the work documented in M6:
Xuanang Ren - two-city rent/buy comparison, narrative text, centre/outside design and process-book integration. This builds on Xuanang's Tokyo–Chicago and centre/outside analyses.
Yibo Sun - source-data preparation, pipeline and webpage integration, and the rent-burden ranking draft. This builds on Yibo's shared 2022 dataset and rental-ranking exploration.
Harris Ahmed - matched-country spread comparison and the innovative peer-view design. This builds on Harris's M6 country analysis and earlier similar-city proposal.

The entries record the team's agreed responsibility allocation and prior analytical foundations; they are not a claim about individual line-by-line code authorship. Code, repeated calculations, design drafts and M7 documentation were prepared with ChatGPT/Codex assistance in Xuanang's session. No individual hours, unobserved meetings, TA feedback or peer-evaluation judgments are invented.

## From the previous milestones to this prototype

M2–M4 explored a 2026 Mid-Year property-index table and six possible views. M6 changed the evidence and narrative to the team's 2022 Numbeo/Kaggle snapshot, comparing rent and purchase prices with average individual net salary. M7 follows that newer direction. The older published household price-to-income index is not mixed into these calculations.

We prioritize the Tokyo–Chicago comparison and the country-level spread comparison because they form a coherent progression from an understandable example to a broader observed pattern. A map, mortgage plot and historical animation are not required by this story and are deferred. The original process-book pages are preserved as historical work; their old proposals are not claims about the current implementation. M4 simulated discussion and voting remain explicitly labeled and must not be presented as actual votes.

The M5 source is a separate Team Script & TA Q&A document. Its full available text is archived between M4 and M6 in the submitted PDF. It records preparation, not evidence of attendance or actual TA feedback. The available M1 tab contains a short member/link page; no missing earlier activity has been fabricated.

## Complete data pipeline

The source CSV and column dictionary are the same local artifacts used in M6. The process book links to Yibo's repository file: https://github.com/yiboooooooo/numbeo-scraper/blob/main/data/kaggle_cost_of_living_2022.csv. This task uses a completed historical acquisition; no new scraping is claimed. The exact upstream Kaggle listing is not present in the available records.

The reproducible pipeline is scripts/prepare_data.py. It reads the unchanged raw CSV, maps source fields with the provided dictionary, trims city/country whitespace, retains data_quality = 1, parses finite positive values, checks uniqueness by country+city, calculates the required indicators, creates matched-country groups, and exports local JSON/CSV for D3 loading. No values are imputed and no valid extremes are removed. Each calculation uses complete positive values for its own inputs.

Source rows: 4,956. Quality-filtered rows: 923. Excluded quality rows: 4,033. Within the quality-filtered rows, one salary, 21 centre purchase-price and 25 outside purchase-price values are missing or nonpositive. Centre rent and outside rent have no invalid values. Complete rent/salary comparisons: 922. Complete centre rent, centre purchase price and salary: 901. Country chart: 22 countries, 578 cities, at least 10 matched cities per country. City/country duplicate keys: zero.

Rent burden = 100 × centre one-bedroom monthly rent / average monthly net salary.
Purchase multiple = 90 × centre purchase price per m² / (12 × average monthly net salary).
Outside rent burden = 100 × outside-centre one-bedroom rent / average monthly net salary.

Country spread = P90/P10 of the city-level indicator. Quantiles use linear interpolation at index (n−1)p, matching the previous pandas analysis. Both rent and purchase spreads use the same cities in each country. P75/P25 is computed as a sensitivity check.

Reproduction checks passed: Tokyo rent 39.8%, purchase 23.91×; Chicago rent 40.9%, purchase 5.44×; Canada n=41, rent spread 1.92×, purchase spread 3.48×; buying spread is wider in all 22 countries under P90/P10 and in 19 countries under P75/P25. Full precision and source SHA-256 are recorded in public/data/audit.json.

## Implemented visualization 1: two-city comparison

Question: Can cities with similar rent burdens have different purchase-price-to-income multiples?
Data: complete centre one-bedroom rent, centre purchase price/m² and average net salary. The default Tokyo–Chicago example is loaded from real data; selectors offer all 901 complete cities.
Marks and channels: two side-by-side horizontal bar panels. Bar length encodes rent burden (%) in the left panel and purchase multiple (× annual net salary) in the right. Both panels start at zero, use explicitly different units, and share city identity colours. The first selected city is rust; the second is teal. Numeric labels make exact values visible.
Interaction: reveal the purchase panel; choose either city; reset to Tokyo/Chicago; hover for input values; expand a table alternative. Changing a city reveals both measures and recalculates panel domains so values are not clipped. The introductory Tokyo–Chicago hook remains the story anchor; the comparison result switches to selected-city wording during exploration.
Rationale: this directly implements M6's hook and reveal. An explicit reveal button replaces a complex scrollytelling animation for Prototype 1 while retaining narrative order. The two panels count as one combined view.
Limitation: no claim that either city is universally more affordable. A city-average price-per-m² benchmark is not a matching property listing. A 90 m² purchase is not the same housing basket as a one-bedroom rental.

## Implemented visualization 2: within-country spread

Question: How differently do renting and buying ratios vary across cities within the same country?
Data: 578 matched cities in 22 countries, each with at least 10 eligible cities. Two P90/P10 values per country use the identical city set.
Marks and channels: one country per row; circle = renting and square = buying, on one shared spread axis. A thin connector shows the difference between the two spread values, not temporal change. The sample count and exact values are visible for every row. Colour is redundant with shape and labels.
Interaction: sort by spread gap, buying spread or country name; inspect a country with a dropdown; highlight that row and show its exact values and n; hover for details; expand a table alternative. Sorting changes order only, not the observations or denominators.
Rationale: a country average would hide city variation. Percentile ratios avoid relying solely on extreme minima and maxima. A 3× spread means P90 is three times P10 for that indicator; it does not mean buying costs three times renting.
Limitation: countries have uneven coverage and sample sizes. The n≥10 cutoff is pragmatic, not a guarantee of representativeness. Showing 19/22 under P75/P25 makes sensitivity to the chosen summary explicit.

## Additional draft 1: searchable rent-burden ranking

Status: updated design, not implemented. Schematic illustration uses labeled fictional cities and values.
Question: Where does a selected city stand among cities with complete rent and salary data?
Revision: adapts Yibo's rental exploration and M4's horizontal ranking to M6's rent/salary metric instead of the older property price-to-income index.
Data: 922 complete rent/salary cities. Use centre rent burden, country, city and stable city ID.
Encoding: one horizontal lollipop per city, position on a zero-based percentage scale; selected city highlighted in rust; all other cities in teal; exact value and city/country label.
Planned interactions: search, country filter, ascending/descending sort and reset. Show only a manageable window of rows, with the selected city's position explicitly identified. Display the active subset and denominator; country filtering must not silently label subset rank as global rank. Keep an optional full-data rank separate.
Why retain it: the implemented case comparison contrasts two choices, while this draft provides context among a larger set. A search-based ranking is easier to read than a world map for exact city comparison.

## Additional draft 2: centre/outside-centre rent comparison

Status: updated design, not implemented. Schematic illustration uses labeled fictional cities and values.
Question: How much does moving outside the centre change the rent burden, and what burden remains?
Revision: extends Xuanang's M6 centre/outside analysis; unlike M4's HA4 price-to-rent design, this view compares rent relative to salary. The metric change is explicit.
Data: 922 cities complete on centre rent, outside rent and salary. Both burdens use the same city salary. Show each city's percentage-point difference and, in details, relative rent reduction.
Encoding: two dots on one percentage axis, linked within city; centre/outside labels and distinct shapes supplement colour. An optional 50% reference line is descriptive, not a universal affordability threshold.
Planned interactions: search cities, choose country, sort by absolute burden or percentage-point reduction, and reset. Do not assume outside rent must always be lower; preserve and label exceptions. Tooltip explains that commuting and other costs are excluded.
Why retain it: this introduces a possible adjustment within a city without implying it solves every high-burden case.

## Novel-view draft: rent peers, divergent purchase futures

Status: first concrete design, not implemented. Proposed innovative view; course acceptance has not been confirmed by the TA.
Question: Among cities with rental burdens close to a familiar city, how different are the purchase multiples?
Revision: replaces M4's vague HA3-R force-network proposal with an aligned rent-conditioned peer comparison. Geographic and causal links are not implied. Its task-specific novelty is conditioning on one housing measure and exposing divergence in the other, rather than connecting cities with an unexplained similarity score.
Data rule: start from the 901 cities complete on centre rent, centre purchase price and salary. Exclude the selected city from candidates. Rank by absolute rent-burden difference in percentage points; break ties by country+city ID. Show up to six nearest peers, plus the selected city. A planned tolerance control limits allowable rent gaps; default ±5 percentage points. If fewer than six qualify, show fewer and state the count. Six is a provisional readability limit to test, not an empirical discovery.
Encoding: aligned rows preserve city identity across two columns. The narrow left column shows signed rent-burden difference around a zero reference at the selected city. The wider right column shows purchase multiple on its own zero-based scale, with a vertical reference at the selected city's purchase multiple. Labels expose both raw burdens and purchase multiples. Do not connect positions across unlike numeric axes as if they shared a unit.
Planned interactions: city search; tolerance adjustment; hover or keyboard focus on a row to emphasize it in both columns; pin a comparison; reset. Clearly display the selected city, eligible count and tolerance. Changing the selected city recomputes the peer set and references.
Why this may help: a two-axis scatterplot shows the whole distribution, but near-rent peers can overlap and be difficult to follow. The aligned conditional view deliberately holds rent similarity visible while giving purchase differences room and explicit values.
Planned evaluation: ask a reader to identify two near-rent peers with different purchase multiples and explain why they were selected. Compare task clarity with a simple sorted table. The design is not declared successful until tested; no user-study results are claimed.

## Website structure and storytelling

The single-page site follows M6: opening question → Tokyo/Chicago rental hook → purchase reveal → matched-country evidence → explicit main message → two questions for readers → labeled future views → data notes. Short explanatory text surrounds each figure; the story does not require users to discover the takeaway through filtering.

The page uses an ivory background, dark green text, restrained rust/teal marks and serif story headings. Labels explain what colour means in each view: city identity in the first figure, measure identity in the second. On mobile, comparison panels stack and the country chart scrolls within its own container to preserve label size. Tables provide a non-graphical way to read values, selects are native controls, and keyboard focus is visible.

## Verification and current limitations

The standard-library data script ran successfully, including all M6 reproduction assertions and the alternate-spread check. The production build completed without compiler warnings. Browser checks covered real data loading, SVG rendering, purchase reveal, Calgary selection, reset, country sorting, United States detail and table disclosure. No console errors were observed in that interaction session. At 390px and 1280px viewport widths, the document did not overflow horizontally; the mobile country chart intentionally scrolls inside its container.

No outside usability participants or formal screen-reader testing were involved. Hover details are implemented, with persistent labels and table alternatives for non-hover access. The three drafts are not interactive. No map, mortgage calculator, historical animation or cross-view brushing is claimed as complete.

Data limitations: this is a historical 2022 snapshot; crowd-contributed city averages and a quality flag do not eliminate uncertainty. Coverage varies by country. Income refers to an individual average net salary. The purchase estimate omits financing, taxes, down payments and transaction costs. The story does not establish causes or predict a household's ability to save.

## Submission mapping and next steps

1. Member documentation: all three active participants are listed above, with responsibility allocation and AI-assistance disclosure.
2. Data pipeline: completed source ingestion, cleaning, derivation and local exports with reproducible code.
3. Two D3 visualizations: implemented and data-loaded; paired city panels count as one, country spread as the second.
4. Additional designs: three updated, unimplemented drafts with encodings and interactions.
5. Website structure: complete single-page narrative layout with clearly labeled future views.
6. Storytelling: explicit M6 hook, reveal, broader evidence and takeaway.
7. Novel view: detailed rent-conditioned peer design, with rules and planned evaluation.
8. Process book: retained prior source pages, archived M5 preparation and this M7 chapter.

Package: website source, pinned dependency configuration, prebuilt dist site, data and cleaning code, run instructions, and the updated Process Book PDF, all in one ZIP. One designated teammate uploads the ZIP. Every team member independently fills in the private self/peer evaluation form. This work does not submit that form or the assignment.

Next development priorities: review the peer design with the TA; run a short comprehension test; then implement the most useful additional view. Preserve source attribution and resolve upstream dataset redistribution terms before any public data release.
