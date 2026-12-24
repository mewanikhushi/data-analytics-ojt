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
