# Retail Atelier: online retail trading

A year of trading for a real UK online retailer: sales, baskets, products, customers, markets and cancellations.

![Trading overview page](screenshots/trading-overview.jpeg)

## Pages

| Page | What it answers |
|---|---|
| Trading overview | Net sales, sale invoices, average basket and market contribution by month |
| Merchandise | A product contribution ledger, with credits shown as deductions |
| Customers & markets | Repeat purchasing, sales by country, and how much of sales has a customer ID |
| Cancellation credits | Credit invoices and credit value against sales, by month |
| Read me | Source, transaction rules, denominators and limits |

## Worth a look

* **Clear transaction rules.** Of 541,909 source rows, 5,268 exact duplicates are removed, and the report says this is an assumption. Merchandise sales and cancellation credits are kept. Postage, fees, manual adjustments, samples and vouchers are left out. That leaves 531,208 modeled lines.
* **Credits handled honestly.** Credits are dated when they were posted and can't be reliably matched to the original order. So the report shows credit value as a share of sales, and doesn't call it a return rate.
* **Missing customer IDs measured, not hidden.** Many sales have no customer ID. The report shows identity coverage, keeps anonymous sales for reconciliation, and measures repeat purchasing only among known buyers.

## Model

`Transactions` (531,208 lines) with `Date`, `Product` (3,813) and `Geography` (38). 3 relationships, 15 measures: see [measures.md](measures.md).

## Data

UCI Online Retail, by Daqing Chen (2015), DOI [10.24432/C5BW33](https://doi.org/10.24432/C5BW33), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), downloaded from Kaggle ([carrie1/ecommerce-data](https://www.kaggle.com/datasets/carrie1/ecommerce-data)). It covers 1 December 2010 to 9 December 2011, in GBP. The data was cleaned as described above, and the snapshot is embedded in Power Query, so the report opens without any connection.
