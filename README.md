# College-town home sales: ten questions

An interactive, data-driven report on completed home sales in college towns.

## Live website

https://yueli0410.github.io/college-town-home-sales/

## Features

- Ten questions with written findings and charts. Q7–Q10 include accessible data tables and recalculate with their question-specific controls; Q1–Q6 use the full dataset.
- Q7 city median-price bars, Q8 city median days-on-market dots, Q9 a 12-month sales line, and Q10 a miles-to-campus histogram with the exact median marked.
- Explore filters, a map of city-level median coordinates, shareable filter URLs, a two-city comparison, and sortable city results. Explore filters do not change the question results.
- Responsive layouts, keyboard-visible focus, a saved light/dark theme, and bundled Liberation Sans.

## Data and methods

The site reads `data/college_town_home_sales.csv`: 35,442 completed sales collected in March 2026 across 18 cities and towns near 11 campuses. The source values are reported by the collection source and have not been independently verified against county records. The dataset description and caveats are in [`docs/data_description_sheet.md`](docs/data_description_sheet.md).

Most price analyses include sales from $10,000 through $5,000,000 inclusive. Q2 uses every numeric price; Q3 compares all-price and in-range rankings; Q9 includes every row with a valid `sale_date`, regardless of price. Q7 groups in-range sales by city and state for the selected exact bedroom count. Q8 uses its inclusive in-range price endpoints and requires both `list_date` and `contract_date`; days on market is the calendar-day difference from listing to contract. Q10 filters in-range sales by campus, maximum budget, and minimum bedrooms, then reports median straight-line miles to campus. Its histogram uses one-mile bins and places the marker at the unrounded median.

Blank dates are missing, not zero. City and state are grouped together, campus areas use the `university` field, and `listing_id` identifies rows; homes are not deduplicated by street address. Explore map locations use each city's median latitude and median longitude from the full CSV.

To refresh the Q1 median-price table from the source CSV, run `python3 scripts/update_median_sale_prices.py` from the repository root. GitHub Pages publishes the repository files as-is; the site has no build step or server-side code.

## Tools and model

The site uses plain HTML, CSS, and JavaScript with native SVG charts. Leaflet 1.9.4 is loaded from jsDelivr for the Explore map, which uses OpenStreetMap tiles and attribution. Liberation Sans is bundled under `assets/` with its license.

This round used the GitHub Copilot coding agent in Auto mode. Auto mode selects the model; the underlying model was not identified in this session. Independent CSV checks used Python. Browser checks used Playwright; repository and pull-request operations used Git and the GitHub CLI.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
