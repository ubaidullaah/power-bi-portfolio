# Finance Performance: revenue, budget and gross profit

Revenue against budget and gross profit by region, product and channel, for 2024 and 2025.

## Pages

| Page | What it answers |
|---|---|
| 01 Executive overview | Budget attainment, revenue against budget, gross margin and gross profit by product, with a written summary |
| 02 Budget performance | Regional budget scorecard, variance by channel and monthly revenue variance |
| 03 Profitability | Cost of sales, gross margin and a gross profit statement by product |
| 04 Performance detail | Exact monthly values and region, product and channel combinations |
| 05 Read me & methodology | Source, definitions, comparisons and limits |

## Worth a look

* **Year-on-year on matching dates.** The YoY measures use `TREATAS` with `EDATE(..., -12)` to compare the selected dates with the same dates a year earlier. A partial year is compared with the same partial period, not with the whole of the previous year.
* **Margins that add up.** Gross margin is total gross profit divided by total revenue at every level, never an average of percentages. Margin change is shown in percentage points.
* **A written summary.** A DAX measure writes the headline in words (revenue, budget and variance) for whatever is filtered.
* **Honest scope.** The report stops at gross profit. There are no operating expenses, tax or cash flow in the source, and the read-me page says so.

## Model

`Finance` (1,200 records) with `Date`, `Region`, `Product` and `Channel`. 4 relationships, 25 measures: see [measures.md](measures.md).

## Data

[Global Finance & Sales Performance](https://www.kaggle.com/datasets/benioktopiansah/global-finance-and-sales-performance), by beni oktopiansah on Kaggle, licensed CC0 (public domain). The records are synthetic: 4 regions, 4 products and 3 channels, from 1 January 2024 to 30 December 2025, in USD. The data is embedded in the report, so it opens without any connection.

The checks behind the read-me page (no missing values, no duplicates, no negative amounts, COGS never above revenue) and the reference totals for reconciling the report are in [audit.md](audit.md).
