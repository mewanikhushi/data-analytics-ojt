# Data Analytics OJT · Daily Log
Name: Khushi Mewani
Course (B.Com CA / BSc CA / BCA / other): TY B.Com CA
Batch / group:

## Day 1 · Analytics types and first data cleaning
Date: 21 December 2026

### What I already know (answer honestly, "no idea" is fine)
1. Have you used Excel? Which formulas do you already know?
   Yes, I know basic Excel formulas like SUM, MIN, MAX, and AVERAGE.
2. Have you made a pivot table or a chart in Excel?
   No idea.
3. Have you heard of SQL, Power BI or Python? Used any of them?
   Yes, I have heard of them. I have used MySQL and Python in my college coursework, but I have not used Power BI yet.
4. Had you used Git or GitHub before today?
   No, today is my first time using GitHub and GitHub Desktop.
5. In your own words, what does a data analyst do?
   A data analyst cleans messy raw data, organizes it, and finds useful patterns or answers to help businesses make better decisions.
6. Which business or app's data would you like to analyse, and why?
   Not sure yet.

### My three business questions
| # | Question | Type |
|---|----------|------|
| 1 | What were the total sales and how many large orders did we get? | Descriptive |
| 2 | Why did sales drop in a particular city or category? | Diagnostic |
| 3 | Which category is most likely to have the highest sales next month? | Predictive |

### What I did today
- [ ] Created and published data-analytics-ojt
- [ ] Inspected sales_raw_day1 and listed its problems
- [ ] Cleaned names, cities and categories with TRIM and PROPER
- [ ] Turned text dates into real dates with DATE
- [ ] Labelled orders with IF (Large orders I counted: ___ )

### Problems I found in the raw data
- 

### Questions for tomorrow
-
Day 2 · Data types, data quality and cleaning
Date: 22 December 2026
What I did today
 * [✅] Sorted columns into dimensions and measures
 * [✅] Ran 9 checks on the raw data
 * [✅] Logged the problems (kinds of problem I found by [type/column])
 * [✅] Cleaned the file. Rows before: 40  after: _37_
 * [✅] Final total: Rs _74461__
In my own words
 * Dimension and measure, the difference: Dimensions are labels/categories (like City or Category), and measures are numbers we calculate (like Quantity or Amount).
 * Why I didn't guess the missing city: Guessing would corrupt the data and give wrong analysis.
 * The problem that was hardest to find: Mixed date formats, text quantities like "3 pcs", and hidden blanks/duplicates.
Questions for tomorrow
-
Day 3 · Tables, references, sort, filter and PivotTables
Date: 23 December 2026
What I did today
 * [✅] Turned the report into a list. Rows: 92 Pieces: 288
 * [✅] Made the table Sales with Amount and With GST
 * [✅] Built a PivotTable. Grand Total: Rs 3,47,650
 * [✅] Made a chart and answered the four questions
In my own words
 * What makes a sheet a proper list: One header row at the top, no blank rows or subtotals in between, and every row filled with complete data.
 * The difference between B1 and B1: B1 changes when I drag the formula down, while $B$1 stays locked on the exact same cell (like the 12% GST rate in Settings).
 * When I'd use a filter, and when a PivotTable: I use a filter to quickly view or hide specific rows in my table, and a PivotTable to summarize and compare totals across categories like Hub and Vehicle.
 * The most interesting thing I found in the data: Royal Enfield Classic earned the most overall (₹1,52,600), and Himalayan 450 did really well in Manali (₹66,600) but had zero bookings in Jaipur.
Questions for tomorrow
 -
Day 4 · KPI sheet and management summary
Date: 24 December 2026
What I did today
 * ✅ KPI sheet: Sales Rs 7,46,000 Orders 96 Average order Rs 7,771 (exact: 7,770.83)
 * ✅ Region table with target, achieved % and status. Check shows: Rs 7,46,000 (97% of Rs 7,70,000 target)
 * ✅ Colour rules for the status, tested by changing a target
 * ✅ One-page Summary with four numbers, a table and three sentences
One KPI, defined properly
 * Name: Average Order Value (AOV)
 * Formula in words: Total Sales divided by Total Number of Orders
 * Period: 1 October to 20 December 2026
 * Target: Not given separately (depends on the total sales target of Rs 7,70,000)
 * Who should look at it, and how often: Branch managers and the sales manager, every week or month
In my own words
 * The difference between COUNT and COUNTA: COUNT only counts cells that have numbers. COUNTA counts all cells that are not empty (numbers, text, dates, etc.).
 * Why the average of averages is wrong: Because every region has a different number of orders. Adding the four region averages gives 30,241 (and dividing by 4 gives 7,560), which is wrong. The true overall average is Total Sales ÷ Total Orders = 7,46,000 ÷ 96 = Rs 7,771.
 * My three sentences for the manager:
   * We are at 97% of the target (Rs 7,46,000 out of Rs 7,70,000), and Pune and Beed are above theirs.
   * Nashik is at 84%, and its sales already fell in November from Rs 74,050 to Rs 47,000.
   * I suggest calling the Nashik branch this week to ask what happened and how we can help them recover.
Questions for next session
 -
## Day 5 · Lookups, profit and both projects
Date: 26 December 2026

### What I did today
- [✅] Two datasets combined with XLOOKUP / VLOOKUP (used `INDEX/MATCH` in Excel 2016 as the `XLOOKUP` workaround)
- [✅] #N/A before the fix: Not recorded after: 0 (on visible rows)
- [✅] Gross profit: Rs 2,14,960 Margin: 29 %
- [✅] Search sheet with 3 drop-down lists
- [✅] Project 2: sales_performance_workbook.xlsx
- [✅] Project 1: data-audit-report.md
- [✅] Both presented

### In my own words
- What a key is: A shared value (like Product name or Invoice ID) used to match rows between two tables.
- The two reasons why my lookup failed: Excel 2016 did not support `XLOOKUP` (`#NAME?`), and text mismatches like `Book Shelf` vs `Bookshelf` plus extra spaces on `Desk Fan`.
- My suggestion to the shop owner: Use dropdown lists for product names to stop typos, keep pre-cleaning totals, and track rent, salaries, and transport to see net profit.

### Week 1 in three lines
- I'm proud of: Finishing `sales_performance_workbook.xlsx` with the `Pivot` sheet and chart, plus `data-audit-report.md`.
- Still unclear: Adding the 3 drop-down lists on the `Search` sheet and making `XLOOKUP` work natively in Excel 2016.
- Next week I want to: Learn clean Data Validation dropdowns and automated refresh workflows for new orders.

### Questions for next session
- 
## Day 6 · Mean, median, mode and percentiles
Date: 28 December 2026

### Stand-up
- Yesterday: Finished the Day 5 sales performance workbook (`sales_performance_workbook.xlsx`) with the PivotTable, PivotChart, and `data-audit-report.md`.
- Today: Analyzed `deliveries_day6.xlsx` using mean, median, mode, and percentiles (P25, P75, P90), built the `Stats`, `Groups`, and `Promise` sheets for both hours and ratings, and drafted Project 3 (`performance-report.md`).
- Blockers: On the Ratings `Groups` sheet, using the old `0 to 12` hour buckets grouped all 20 ratings into one bar, so I know to use `1–5` star buckets for any future revision.

### What I did today
- [✅] performance_day6.xlsx with Stats, Groups and Promise
- [✅] Chart: same average, different deliveries
- [✅] Ratings analysed on my own (Mean: Ahilyanagar `4.3`, Beed `3.35`, Nashik `3.15`, Pune `3.25`; Median: `4`, `4.5`, `3`, `3`; Mode: `5`, `5`, `3`, `3`; P90: `5`, `5`, `5`, `4`)
- [✅] Draft of performance-report.md

### In my own words
- When I'd use the median instead of the mean: When there are a few extreme high or low numbers (outliers), like Beed's 81-hour delivery, because they pull the mean up while the median still shows the true middle.
- What P90 means, explained to my family: It means 9 out of 10 deliveries arrive within that time—only 1 out of 10 takes longer.
- An average I've heard that probably misleads: "Average delivery time is 30 hours" across branches, because it hides that Ahilyanagar is much faster (12–23 hrs) while Beed can take up to 81 hours.

### Questions for the next session
- 
## Day 7 · Spread and outliers
Date: 2026-12-29

### Stand-up
- Yesterday: Finished Project 3 variance/spread setup and started the performance report.
- Today: Compared Rule 1 (2 SD) and Rule 2 (IQR) outlier fences, highlighted outliers with conditional formatting, checked the `Types` breakdown, and continued `performance-report.md`.
- Blockers: `Sales` does not have a `Ready stock` / `Made to order` column, and copying `COUNTIF` into `Outliers!B4` kept landing in `C4` until cleared/re-entered cleanly.

### What I did today
- ✅ SD of Pune by hand and with STDEV.S: [copy Pune SD from Spread] hours
- ✅ Two rules for outliers, compared
- ✅ Four unusual deliveries explained
- ✅ November sales checked on my own, days outside: 1 before, 3 after
- ✅ performance-report.md continued

### In my own words
- What a standard deviation says: How far values usually sit from the average—a small number means steady results, and a big number means wide swings.
- Why rule 1 missed the 60 hours in Beed: Extreme values stretch the mean and standard deviation, making the ±2 SD fences too wide to flag every unusual delivery.
- When I would delete a value: Only if it is a confirmed duplicate, test/blank row, or proven data-entry mistake that cannot be verified from the source—never just because it looks high or low.

### Questions for the next session
- 
## Day 8 · Correlation and causation
Date: 2026-12-30

### Stand-up
- Yesterday: Finished Day 7 spread and outlier detection (Rule 1 vs Rule 2 IQR fences), conditional formatting, `Types` breakdown, and updated `performance-report.md` and `README.md`.
- Today: Checked correlation (`r` and `R²`) for km vs. hours across all 80 deliveries and each branch, built the `Normal` sheet for the shop, compared visitors/leaflets vs. sales and weekend averages, and continued `performance-report.md`.
- Blockers: None.

### What I did today
- ✅ Scatter chart of km and hours, my guess r = ___, real r = 0.35
- ✅ r for each branch, and the third thing found
- ✅ Shop: visitors 0.97 , leaflets 0.52 (normal days)
- ✅ Weekend averages compared
- ✅ performance-report.md continued

### In my own words
- What r says: How strongly two numbers move together, from -1 (opposite) to 0 (no link) to +1 (move up together).
- Why a link isn’t always a cause: A third hidden factor can drive both numbers at the same time—like weekends bringing both leaflets and higher sales, or branch/order type affecting both distance and delivery hours.
- A test I would run for the leaflets: Hand out leaflets on random weekdays (or half the weekends) and compare sales with similar days that did not get leaflets.

### Questions for the next session
- No
