# Inventory Command Center: stock, reorder risk and suppliers

Where inventory value sits, which SKUs are close to running out, and which suppliers drive the reorder pressure. Built for an inventory or replenishment team.

![Control tower page](screenshots/control-tower.jpeg)

## Pages

| Page | What it answers |
|---|---|
| 01 / Control tower | Inventory value, low-cover rate, below-reorder rate and forecast accuracy, with value by region and a watchlist |
| 02 / Low-cover risk | Reorder gap, supply cover and open orders, with an SKU exposure scatter |
| 03 / Supplier lens | Lead time, procurement value and reorder exposure by supplier |
| 04 / SKU detail | Drill-through with the exact daily movement for an SKU and warehouse |
| 05 / Read me | Source, metric definitions and limits |

## Worth a look

* **Risk measures with stated denominators.** Low cover means supply of 7 days or less (inventory divided by forecast demand). The low-cover and below-reorder rates use daily SKU-warehouse records as the denominator.
* **Forecast accuracy** is 1 minus the absolute forecast error divided by forecast demand.
* **Navigation for a working team.** Month, region, warehouse and supplier slicers stay in sync across the analysis pages. Right-click an SKU in a risk table or the scatter to drill through to its daily detail.

## Model

`Inventory` (91,250 daily SKU-warehouse rows) with `Date`, `SKU` (50), `Warehouse` (5), `Supplier` (10) and `Region` (4). 5 relationships, 18 measures: see [measures.md](measures.md).

## Data

[High-Dimensional Supply Chain Inventory Dataset](https://www.kaggle.com/datasets/ziya07/high-dimensional-supply-chain-inventory-dataset), by ziya07 on Kaggle, licensed CC0 (public domain). It is simulated data covering calendar year 2024. The data is embedded in the report, so it opens without any connection.
