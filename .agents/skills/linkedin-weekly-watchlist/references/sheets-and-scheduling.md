# Google Sheets and scheduling

## Workbook layout

Use the existing workbook's headings and naming conventions when they already serve the same purpose. For a new watchlist or an authorized layout change, use a **Follow List** tab with Expert, Coverage, Why follow, and LinkedIn profile. For a rolling view, keep the two weekly tabs visible in chronological order. Honor any explicitly requested reporting ranges and visibility. Sort posts newest first within each tab.

| Column | Header | What to write |
| --- | --- | --- |
| A | Week | The same plain-text date span used in the tab name |
| B | Post date | The actual sortable date, displayed as a short date such as Nov 25 |
| C | Author | The LinkedIn author |
| D | Topic | A short description of the post |
| E | Takeaway | The core point, including any evidence limit that matters |
| F | Reactions | The observed count, or blank if unavailable |
| G | Comments | The observed count, or blank if unavailable |
| H | LinkedIn post | A clickable direct link to the original post |
| I | Content ideas | An angle to write about, test, or research |
| J | Comment highlights | A useful point from the discussion and something the reader could add |

Label the tabs **Weekly Posts [Nov 23-29]** and **Weekly Posts [Nov 30-Dec 6]**, for example. Repeat the span in the Week column and include the year in the subtitle. For a week that crosses New Year, include the year on both dates in the subtitle, such as **Dec 28, 2026 through Jan 3, 2027**. Use a heading row that stays in view, filter across all populated columns, and wrap the Takeaway, Content ideas, and Comment highlights columns. Label engagement counts as snapshots. Follow the user's specified brand or template.

## Update a workbook

- For a hand-picked set of posts, use their publication dates to find the right tabs. Apply an explicit date filter when given and report any excluded links. Keep unrelated weeks visible as configured.
- Read the live tab names, IDs, headings, populated ranges, and filter scope. Match the complete start and end dates, including the year for each, before writing. Reuse an existing tab for the same dates.
- Deduplicate by normalized direct LinkedIn URL or verified post identity, including equivalent LinkedIn URLs that point to the same post. Remove tracking parameters from new links. Keep the original link and associated editorial cells together when sorting or moving rows.
- When copying a populated tab to create a new edition, clear only the copied data below the header in the new tab. Clear copied cell-level hyperlink styles and rich-text runs before writing fresh content. Preserve useful widths, filters, title blocks, and formatting.
- On a retry, read the live rows again and add missing posts only. Preserve existing content ideas, discussion highlights, and manual edits. Backfill blank cells when the reader requests it and the evidence supports the entry.
- Verify the populated date range, dates on individual posts, direct links, wrapped text, filter coverage, and row counts. Once both intended weekly tabs are present and verified, hide superseded weekly tabs if the reader wants a rolling two-week view. Keep their data and sheet IDs. If an archived tab has the same short title from another year, add that year to its archived title before using the short title for the current week. Leave unrelated tabs alone.

## Schedule a refresh

Use the requested cadence, local time, and timezone. When the reader asks for a weekly Monday refresh and leaves the time open, use a reasonable local morning time and state it. Update a matching automation if one already exists. A Monday refresh fills the week that ended on Sunday and keeps the week before it visible.

Include the workbook, the current Follow List as the source of authors, and the profile preference in the private schedule context. Carry over any access constraints when updating an existing automation. A scheduled browser review depends on an available authorized browser session. Use public sources if the run can proceed without it and state what coverage you lost. Verify the saved schedule and distinguish that verification from a successful scheduled run.
