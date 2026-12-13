# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-11-20 — College-town median sale prices

- **Asked:**

  > Use the YUELI0410/college-town-home-sales repository. Switch to the existing part1-late branch before editing. If you cannot access that branch, stop and tell me.\
  > \
  > Read AGENTS.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a simple English webpage comparing median home sale prices across college towns. Use data/college_town_home_sales.csv. Exclude sales below $10,000 and explain this filter on the page.\
  > \
  > Show a table with city, state, number of included sales, and median sale price rounded to the nearest dollar. Sort the table from highest to lowest median price. Keep the dataset citation on the page and leave the original data files unchanged.\
  > \
  > Verify the results for Champaign and Urbana against the CSV. Record the work in AGENT_LOG.md and show me the changes for review. Do not push, merge into main, or deploy yet.

- **Agent produced:** An English webpage with 18 cities ranked by median home sale price, an explanation of the $10,000 cutoff, and the original dataset citation. Added a script that refreshes the table from the CSV and documented it in the README.
- **Checked or changed:** The initial branch switch failed because the checkout lacked a local branch reference. The agent confirmed the branch existed on GitHub, fetched it, and switched to it before editing. An independent SQL calculation loaded the CSV and matched every table row in order. Champaign had 2,285 included sales and a $240,000 median, with one sale excluded. Urbana had 1,131 included sales and a $229,900 median, with zero sales excluded. The refresh script reproduced the page exactly, and Git confirmed that the original data files were unchanged. The page was also checked in Chromium through a localhost preview.

## 2026-12-13 — Round 2 map and comparison tools

- **Asked:**

  ```text
  Round 2: Map, shareable filters, comparison, and sortable results.

  Read AGENTS.md and docs/data_description_sheet.md first. Start a new feature branch from the latest main, which includes merged PR #8 and its Explore section.

  Implement directly without plan review. Prefer short single-line commands; avoid shell heredocs. Keep normal tool permissions enabled.

  Extend the existing Explore section:

  1. Interactive geographic map
  Show all 18 cities at the median latitude and longitude of their sales, calculated from the full CSV. Use a real geographic map, not an arbitrary diagram. Selecting a city marker must update the Explore city filter, chart, and key numbers. Changing the city dropdown must update the selected marker. Keep all cities selectable even when other filters return no results. Provide clear selection styling, readable labels/popups, attribution where required, and accessible city controls. Never require a paid API key.

  2. Shareable filter state
  Save all Explore filters in the URL: city, year, exact bedrooms, price endpoints, distance endpoints, and basement state. Restore the same controls and results when that URL opens. Support browser back/forward navigation. Add a Copy view link button with success/failure feedback. Reset must update both controls and URL. Validate malformed URL values gracefully.

  3. Side-by-side city comparison
  Provide two city selectors and show each city's median sale price and qualifying sales count side by side, plus a clearly labeled comparison chart. Apply the Explore year, bedroom, price, distance, and basement filters to both cities, but let the comparison selectors determine the two cities independently of the Explore city dropdown and map. Explain this behavior clearly. Handle no-result cities and ties correctly.

  4. Sortable results table
  Add an Explore city summary table showing city/state, median sale price, and qualifying sales count. Each column header must sort ascending/descending. Sort numbers numerically, not as formatted strings. Use SVG sort icons and aria-sort; provide keyboard-accessible header buttons and clear active-sort styling. On phones, adapt the table into readable rows/cards without horizontal scrolling.

  Design round 2:
  Improve the Explore layout to integrate the map, chart, comparison cards, and results table with consistent spacing and a small coordinated color palette. Provide matching hover/focus states, clear empty/error states, and responsive desktop/tablet/phone layouts.

  Preserve Q1–Q10 calculations and controls, Insights, and Data and methods. Explore controls must not change the graded question results. Keep the source dataset unchanged.

  Verification:
  Independently compare at least three combined-filter cases with the CSV. Test map/dropdown synchronization, URL restoration, back/forward navigation, reset, malformed URLs, numeric sorting in both directions, and comparison results including a no-results city. Verify that map coordinates are derived from the CSV. Check phone layout and preservation of existing Q1–Q10/Insights. Do not start an HTTP server or expose the workspace over a network.

  Inspect staged and unstaged changes. Commit only intended files, push the feature branch, and open one PR against main titled “Round 2: Map and comparison tools”. Do not merge it. Report the PR URL and verification results.
  ```

- **Agent produced:** Extended `index.html` with a Leaflet/OpenStreetMap map, URL-backed Explore filters, comparison cards and chart, accessible sortable city summary, and responsive layouts. Added the map and comparison methodology. Adjusted Q6's tablet layout after browser inspection found horizontal overflow at 768px. No dataset file was changed.
- **Checked or changed:** Compared the Round 2 calculations with independent CSV calculations for three combined-filter cases: Madison (434 sales; $410,500 median), all cities (139; $197,000), and Urbana (6; $203,750). Compared all 18 map centers with Python medians from the full CSV. A direct comparison with `origin/main` showed Q1–Q10 input summaries unchanged. A production-code browser fixture verified URL restoration, back/forward, reset, malformed values, clipboard success feedback, numeric sorting in both directions, comparison no-result/tie cases, and responsive layouts at 375px and 768px; Q1–Q10 answers and Insights remained present. A separate isolated map shim confirmed marker/dropdown synchronization, accessibility labels, 18 selectable cities during an empty result, and Gainesville's median coordinates. This shim did not verify the real Leaflet map: the CDN could not resolve in this environment, and production Leaflet plus map tiles did not load. No HTTP server was started, and the temporary fixtures were removed.

## 2026-12-13 — Mobile results sorting correction

- **Asked:**

  ```text
  Please make these corrections in the existing PR #9 before merging:

  1. At widths below 640px, the results-table header is visually clipped, hiding all sorting buttons. Provide visible, keyboard-accessible mobile sorting controls for city, median price, and count, including ascending/descending state. Keep them synchronized with the desktop table sorting.

  2. Fix the corrupted currency amounts in the PR description. The documented results are Madison: 434 sales / $410,500 median; all cities: 139 / $197,000; Urbana: 6 / $203,750. Use a body file or structured API argument so shell expansion cannot remove dollar signs and digits.

  Verify mobile sorting in both directions and update the same PR. Preserve the explicit limitation that the real Leaflet map and map tiles have not been browser-verified. Do not merge.
  ```

- **Agent produced:** Added visible mobile sort buttons for city, median price, and qualifying sales, with keyboard access, active direction labels, and shared sorting state with desktop headers.
- **Checked or changed:** In a 375px browser viewport, confirmed all three mobile sort controls are visible, their ascending and descending orders are correct, direction and `aria-sort` labels stay synchronized with desktop sorting, and the page has no horizontal overflow. Kept the real Leaflet and tile verification limitation in the PR description; no map shim was used for this check.
