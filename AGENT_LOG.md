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

## 2026-12-13 — Round 1: Explore filters and methods (retrospective record)

- **Asked:** The original verbatim Round 1 prompt was not preserved in the repository or PR description. This retrospective entry intentionally does not reconstruct or invent a quotation.
- **Agent produced:** Added the isolated Explore section with city, year, exact-bedroom, basement, price, and distance filters; qualifying-sales and median-price summaries; a responsive city chart; data-and-methods notes; and locally bundled Liberation Sans. The work was merged through PR #8, “Round 1: Explore filters and methods.”
- **Checked or changed:** The merged PR records independent checks for three combined-filter cases (124 sales with a $995,000 median; 804 sales with a $407,500 median; and a no-results case), wider-price clipping, slider/input synchronization, invalid and reset behavior, desktop and 390px layouts, and unchanged Q1–Q10 results and Insights. This entry was added retrospectively from the verifiable PR #8 record because the original log entry was missing.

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

## 2026-12-13 — Round 3: Charts, theme, and final design

- **Asked:**

  ```text
  Round 3: Complete question charts, theme, and final design.

  Read AGENTS.md and docs/data_description_sheet.md first. Start from the latest main on a new feature branch.

  1. Add a real, responsive chart to each of Q7–Q10, updating with that question's controls:
  - Q7: city median-price bar chart.
  - Q8: city median days-on-market dot plot.
  - Q9: monthly sales line chart showing all 12 months, including zeros.
  - Q10: histogram of qualifying sales' miles_to_campus, with the exact median marked.

  Keep the written answers and accessible data tables. Preserve all existing calculation rules, numeric results, ties, and empty/error states. Ensure at least three distinct chart types across Q1–Q10. Label axes, units, and legends clearly.

  2. Add a visible, accessible light/dark theme toggle with saved preference. Both themes must keep charts, tables, controls, map markers, popups, and attribution readable.

  3. Apply the bundled open-source Liberation Sans font throughout the site. Create a consistent palette, spacing, headings, styled controls, and a distinct accent for answer winners, including ties. Improve section navigation and phone layouts. Keep content readable without page-level horizontal scrolling; make wide tables adapt appropriately.

  4. Update README with the project title, live website URL, features, data/methods, and accurate tool/model information. Do not invent information. Preserve Insights, the source CSV, and existing Explore functionality.

  Verify representative Q7–Q10 inputs independently against the CSV, chart/table/answer agreement, all 12 Q9 months, Q10 histogram totals and median, both themes, keyboard controls, and desktop/phone layouts. Check that Explore filters do not change the graded question results. Clearly distinguish actual browser checks from simulated checks.

  Do not start an HTTP server. Inspect intended changes before committing. Include the required project log, but exclude temporary test files. Push the feature branch and open one PR titled “Round 3: Charts, theme, and final design”. Do not merge. Report the PR URL, verification results, and any remaining limitations.
  ```

- **Also asked:**

  ```text
  Update README.md in place instead of deleting it. Replace the starter content with the requested project documentation, keeping README.md present. Continue the remaining verification and open the requested PR without merging.
  ```

- **Agent produced:** Added responsive SVG charts for Q7–Q10, with chart winners marked and Q9 showing all 12 months. Added the saved, keyboard-operable theme toggle and responsive visual styling in `index.html`; updated `README.md` in place with verified project, data, methodology, tool, and model information. Preserved Insights, Explore, source data, and existing question calculations. Added this project log entry.
- **Checked or changed:** Independent CSV calculations confirmed Q7's 18 cities and Champaign's $215,000 lowest median for exactly 3 bedrooms (1,106 qualifying sales); Q8's 17 cities and Champaign/Madison tie at 6 days (3,914 qualifying sales across tied cities); Q9's Madison 2024 total of 1,674, with August highest at 195, and Ann Arbor 2023's January/February zeros; Q10's 3,169 Purdue-area sales for a $400,000 budget and minimum 3 bedrooms, median 3.8 miles, and histogram bin counts summing to 3,169. A Chromium fixture ran the production page code against the CSV with only its fetch transport replaced: chart/table/answer values agreed, all 12 Q9 points and rows appeared, Q10 bins and median matched, and empty/error states behaved as expected. Changing Explore filters left Q7–Q10 results unchanged. At 375, 390, 768, and 1,366 CSS pixels, no page-level horizontal overflow was found; narrow chart regions scroll locally. Keyboard Space toggled themes, updated `aria-pressed`, saved the preference, and the final style check confirmed contrasting winner accents in both themes. The fixture used the bundled Liberation Sans font. A first smoke-check queried guessed element IDs and found no matches; I inspected the actual markup and reran the check with the correct selectors. An initial README delete/recreate patch was rejected; I then updated the existing README in place, as requested. Direct `file://` loading of the production page cannot fetch the relative CSV in Chromium, so the browser fixture embedded the unchanged CSV and replaced only that fetch; no HTTP server was started. Map colors for markers, popups, and attribution were checked with simulated Leaflet-like elements, not the real Leaflet map: the external CDN did not resolve, so actual Leaflet and tile rendering remain unverified. The source CSV and other dataset files were not edited.

## 2026-12-13 — PR #10 corrections: responsive charts and model label

- **Asked:**

  ```text
  Please correct these two issues in the existing PR #10:

  1. README incorrectly says this session used Auto mode. The actual session model selector displays “Copilot Fusion”. Document GitHub Copilot with the displayed label “Copilot Fusion”; do not guess the underlying model. Correct any corresponding inaccurate documentation.

  2. The new question charts have a 45rem minimum width on phones, requiring horizontal scrolling to read them. Make Q7–Q10 charts genuinely fit narrow screens with readable labels, axes, and values. Do not merely hide or clip overflowing content. Verify at 375px and 390px that the full charts can be read without horizontal scrolling.

  Preserve calculations, answers, tables, Insights, and Explore behavior. Update the same PR and the required project log. Clearly report verification limitations. Do not merge.
  ```

- **Agent produced:** Corrected the README to identify GitHub Copilot with the displayed “Copilot Fusion” label without inferring an underlying model. Removed the chart minimum-width scrolling behavior and added width-aware compact layouts for Q7–Q10, with chart redraws on viewport resize. Compact Q7/Q8 place city and value labels above their bars/dots; Q9 and Q10 use mobile-sized axes and tick spacing.
- **Checked or changed:** Actual Chromium fixture checks at 375px and 390px used the production HTML/JavaScript with only CSV fetch replaced by the unchanged local CSV. All four chart SVGs fit their containers exactly (303px at 375 viewport, 318px at 390); each chart's scroll width equaled its visible width, all chart text bounding boxes remained inside the SVG, and the page had no horizontal overflow. At 375px, representative controls still produced Q7's 18-city result and $215,000 Champaign winner; Q8's 17 cities and Champaign/Madison tie at 6 days; Q9's 12 Madison 2024 months and August maximum of 195; and Q10's 3,169 Purdue sales, 14 histogram bins, and exact 3.8-mile median. The browser fixture embeds the unchanged CSV because Chromium blocks the production page's relative CSV fetch under `file://`; it does not verify a hosted production fetch. The real Leaflet map and tiles remain unverified because the CDN could not resolve. No HTTP server was started, and no dataset file was changed.

## 2026-12-13 — Final rubric corrections

- **Asked:** "把这三点全部修正"
- **Agent produced:** Added a Q1 legend and winner styling so the highest-median city is highlighted in the same accent system used by later question charts, including dark-theme styling. Corrected Q7 to use “1 bedroom” and plural wording for other counts, including the accessible chart label and no-results message. Added the missing retrospective Round 1 record above without inventing an unavailable verbatim prompt.
- **Checked or changed:** Confirmed the source CSV blob is unchanged on the repair branch. Source checks confirmed exactly one Q1 winner class, one Q1 chart legend, conditional singular/plural wording in all Q7 output paths, and both light- and dark-theme winner styles. JavaScript syntax was compiled successfully before the files were committed.
