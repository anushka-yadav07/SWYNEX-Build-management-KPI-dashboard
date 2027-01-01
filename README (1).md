# SWYNEX Task 3: Management KPI dashboard (retail profitability, synthetic data)

## Files
- `retail-sales-raw.csv`: original input, unchanged
- `dashboard.xlsx`: sheets Dashboard, Data (cleaned), Raw, Validation, Tests

## Tools
Microsoft Excel (formulas, data validation, charts). The workbook was generated with Python (pandas, openpyxl) with AI assistance and recalculated in LibreOffice.

## Steps
1. Removed 25 exact duplicate rows (525 to 500).
2. Added helper columns: month, valid, net_sales, profit, category_clean (trims spaces, fixes capitals).
3. Excluded from KPIs the rows with an invalid date or missing unit price (17 rows, leaving 483 valid orders).
4. Built KPI cards, Region and Month filters, monthly trend, category margin and regional comparison.

## Definitions and assumptions
- Net sales = quantity x unit_price, returned orders excluded
- Gross profit = quantity x (unit_price - unit_cost), returned orders excluded
- Margin % = gross profit / net sales
- Return rate = returned valid orders / all valid orders
- Amounts are currency units; the data gives no currency

## How to use
Pick Region and Month in the yellow cells. Reset by setting both to All.

## Validation
See the Validation and Tests sheets. Task 02 reconciliation: pending.

## Limitations
- Filters are drop-downs, not pivot slicers.
- Data covers 1 Jan to 30 May 2026 only.
- New rows need the helper formulas in columns I to M copied down; the category and month lists are fixed.
