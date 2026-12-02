# Power BI Portfolio

Seven Power BI reports across logistics, distribution, finance, inventory, retail, sales and marketing. Each one is built on public or synthetic data, so the `.pbix` files can be shared and opened by anyone.

| Report | Area | Data | What it shows |
|---|---|---|---|
| [Dispatch Atlas](dispatch-atlas/) | Logistics | DataCo supply chain, 65,752 orders | On-time shipping, delay hotspots by region and mode, average vs P90 lead time |
| [Distribution Performance](distribution-performance/) | Distribution | Synthetic, 4 fact tables | Sales vs target, margin, inventory turns, line OTIF, regional security |
| [Finance Performance](finance-performance/) | Finance | Kaggle finance sample, 1,200 records | Budget attainment, variance, gross margin, year-on-year on matching dates |
| [Inventory Command Center](inventory-command-center/) | Inventory | Kaggle supply chain, 91,250 daily rows | Inventory value, low-cover and reorder risk, supplier lead times |
| [Retail Atelier](retail-atelier/) | Retail | UCI Online Retail, 531,208 lines | Net sales, baskets, products, repeat buyers, cancellation credits |
| [Sales CRM](sales-crm/) | Sales | Maven CRM, 8,800 opportunities | Won revenue, win rate, pipeline age, rep performance |
| [Signal Studio](signal-studio/) | Marketing | Kaggle ads sample, 1,800 rows | Spend, ROAS, CPA and conversion economics by platform and market |

| Distribution Performance | Inventory Command Center | Retail Atelier |
|---|---|---|
| [![Distribution Performance](distribution-performance/screenshots/business-overview.jpeg)](distribution-performance/) | [![Inventory Command Center](inventory-command-center/screenshots/control-tower.jpeg)](inventory-command-center/) | [![Retail Atelier](retail-atelier/screenshots/trading-overview.jpeg)](retail-atelier/) |

Each folder has the report file, a README with its pages and design choices, and `measures.md` with every DAX measure, so the logic can be read without opening Power BI.

## How the reports are built

* **Star schemas.** Fact tables at a clear grain, with dimensions that filter one way and a proper date table.
* **Explicit measures.** Every number comes from a named DAX measure. Ratios are recalculated from totals at every level instead of averaging percentages.
* **Stated definitions and limits.** Every report ends with a read-me page: where the data comes from, how each metric is defined, which records are left out, and what the data can't support.
* **Built to be explored.** Synced slicers, drill-through pages that keep the incoming filters, and tooltips that show the denominator behind a number.

## Open a report

Download a `.pbix` file and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), which is free. The data is embedded in each file, so no database or sign-in is needed.

## Data and licenses

The data belongs to its publishers and keeps its own license: CC BY 4.0, CC0, Apache 2.0 or public domain, depending on the dataset. The source and license of each are in that report's README and on its read-me page. Distribution Performance uses synthetic data. The report designs and DAX are under the MIT license.

---

Muhammad Ubaid, Senior Data Engineer · [LinkedIn](https://linkedin.com/in/ubaidusman)
