# shop-expenses-excel

Monthly expense analysis for a small restaurant, built in Excel.

**Note: the data in this project is made-up sample data for practice, not from a real business.**

## What It Does

- Records 10 expenses for one month (date, category, item, amount)
- Calculates total, average, largest and smallest expense (SUM, AVERAGE, MAX, MIN)
- Totals spending by category with SUMIF
- Labels each expense as Large (over 500) or Normal with IF
- Sorts expenses from largest to smallest
- Pivot table (Sheet2): spending by category and by size
- Pie chart: November Expenses by Category

## Result

| Category | Total | Share |
|---|---|---|
| Rent | 2500 | 51% |
| Food | 1980 | 40% |
| Utilities | 295 | 6% |
| Supplies | 155 | 3% |
| **Total** | **4930** | 100% |

Rent takes about half of all spending. Two large expenses (rent and meat) make up about two-thirds of the month's costs.

## What I Practiced

- Excel formulas and absolute references ($)
- Data cleaning (fixing a misspelled category so SUMIF counts it correctly)
- Cross-checking totals (the SUMIF total matches the SUM total)
- Sorting, filtering, pivot tables and pie charts

## Budget vs Actual (Sheet3)

Uses XLOOKUP to pull each category's actual spending from Sheet1, then compares it with the budget.

| Category | Budget | Actual | Difference | Status |
|---|---|---|---|---|
| Food | 2000 | 1980 | 20 | OK |
| Rent | 2500 | 2500 | 0 | OK |
| Utilities | 250 | 295 | -45 | Over |
| Supplies | 200 | 155 | 45 | OK |

Only Utilities went over budget this month (by 45).

## Files

- shop_expenses.xlsx: the Excel workbook (Sheet1: data, formulas and chart; Sheet2: pivot table; Sheet3: budget vs actual)

Made with free Excel for the web.
