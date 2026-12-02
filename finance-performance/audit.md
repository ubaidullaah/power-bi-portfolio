# Data audit: Finance Performance

The checks behind the statements on the report's read-me page, run on the data embedded in `Finance Performance.pbix`.

| Check | Result |
|---|---|
| Records | 1,200 |
| Regions | 4: APAC, EMEA, LATAM, North America |
| Products | 4: Cloud Services, Consulting, Enterprise Software, Hardware |
| Channels | 3: Direct, Online, Partner |
| Dates | 1 Jan 2024 to 30 Dec 2025, with all 24 calendar months present |
| Missing values | none, in any column |
| Exact duplicate rows (ignoring the generated Record ID) | none |
| Record IDs | unique |
| Negative revenue, COGS or budget | none |
| Rows where COGS is higher than revenue | none |

## Reference totals

Use these to check that the report reconciles. All amounts in USD.

| Year | Revenue | COGS | Gross profit | Budget | Gross margin | Budget attainment |
|---|---:|---:|---:|---:|---:|---:|
| 2024 | 153,869,299 | 72,249,867 | 81,619,432 | 153,252,651 | 53.04% | 100.40% |
| 2025 | 164,096,597 | 76,473,904 | 87,622,693 | 164,480,841 | 53.40% | 99.77% |
| Total | 317,965,896 | 148,723,771 | 169,242,125 | 317,733,492 | 53.23% | 100.07% |

## Source

[Global Finance & Sales Performance](https://www.kaggle.com/datasets/benioktopiansah/global-finance-and-sales-performance), by beni oktopiansah on Kaggle, licensed CC0 (public domain). The records are synthetic.
