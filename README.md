# Power BI Portfolio

Power BI reports built on public data, so the `.pbix` files can be shared and opened by anyone.

| Report | Area | Data | What it shows |
|---|---|---|---|
| [Finance Performance](finance-performance/) | Finance | Kaggle finance sample, 1,200 records | Budget attainment, variance, gross margin, year-on-year on matching dates |
| [Inventory Command Center](inventory-command-center/) | Inventory | Kaggle supply chain, 91,250 daily rows | Inventory value, low-cover and reorder risk, supplier lead times |

[![Inventory Command Center](inventory-command-center/screenshots/control-tower.jpeg)](inventory-command-center/)

Each folder has the report file, a README with its pages and design choices, and `measures.md` with every DAX measure, so the logic can be read without opening Power BI.

## How the reports are built

* **Star schemas.** A fact table at a clear grain, with dimensions that filter one way and a proper date table.
* **Explicit measures.** Every number comes from a named DAX measure. Ratios are recalculated from totals at every level instead of averaging percentages.
* **Stated definitions and limits.** Each report ends with a read-me page: where the data comes from, how each metric is defined, and what the data can't support.
* **Built to be explored.** Synced slicers across pages, drill-through to detail, and cross-filtering between visuals.

## Open a report

Download a `.pbix` file and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), which is free. The data is embedded in each file, so no database or sign-in is needed.

## Data and licenses

The data belongs to its publishers and keeps its own license. Both datasets used here are CC0 (public domain). The source of each is linked in that report's README and named on its read-me page. The report designs and DAX are under the MIT license.

---

Muhammad Ubaid, Senior Data Engineer · [LinkedIn](https://linkedin.com/in/ubaidusman)
