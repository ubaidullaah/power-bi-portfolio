# Distribution Performance: sales, margin, inventory and service

A fictional distribution business, reported across sales, inventory and order fulfillment, with targets and regional security. All data is synthetic.

![Business overview page](screenshots/business-overview.jpeg)

## Pages

| Page | What it answers |
|---|---|
| Business overview | Net sales against target, gross margin, stock, inventory turns, on time and in full, and unit fill rate |
| Sales & margin | Sales against last year and against target, with a location scorecard |
| Inventory & service | Ending inventory, turns, line OTIF and stockout exposure |
| Location detail | Drill-through for one location and category, with a monthly reconciliation |
| Model & methods | How the model is built and how each number is defined |

## Worth a look

* **Four fact tables, one shared model.** Sales lines, daily inventory snapshots, fulfillment lines and daily targets share `Date`, `Product` and `Location`. Relationships filter one way from the dimensions, and no fact table joins another.
* **Targets at the right grain.** Monthly targets from an Excel sheet are spread evenly across the days of the month, so they compare fairly with partial months.
* **Definitions that reconcile.** Sales are gross sales less line discounts. Inventory turns are period COGS divided by average daily stock value, and are not annualized. Line OTIF counts lines that were on time and complete, unfilled lines included.
* **Time intelligence.** Prior year with `SAMEPERIODLASTYEAR`, year-on-year change, and year to date with `TOTALYTD`.
* **Dynamic row-level security.** A `RegionalManager` role filters locations through a `UserRegion` mapping table using `USERPRINCIPALNAME()`, so one manager can see more than one region. The mapping uses example.com accounts.
* **Two source modes.** A parameter switches between the embedded data, which opens anywhere, and SQL Server views plus an Excel targets file. The published file uses the embedded data.

## Model

`Sales` (83,492 lines), `Inventory` (93,568 daily snapshots), `Fulfillment` (90,021 lines) and `Targets` (93,568 daily rows), with `Date`, `Product`, `Location` and `UserRegion`. 12 relationships, 36 measures: see [measures.md](measures.md).

## Data

Synthetic, generated for 2024 and 2025. No real company, customer or employee is represented.
