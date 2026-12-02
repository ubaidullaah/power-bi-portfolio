# Dispatch Atlas: shipping reliability

How reliably does a supply chain ship on time, where are the delays, and how late are late orders? Built on the public DataCo supply chain dataset.

## Pages

| Page | What it answers |
|---|---|
| 01 / Shipping pulse | Eligible orders, late orders, on-time rate, average delay when late, and the distribution of actual shipping days |
| 02 / Reliability lab | Late rate by destination region and shipping mode as a heatmap, and promised vs actual days by region |
| 03 / Explore delays | Late-order volume broken down by segment in a decomposition tree |
| 04 / Region detail | Drill-through from any region, keeping every incoming filter, with monthly shipping performance |
| 05 / Read me | Source, definitions and limits |

A hidden tooltip page shows the denominators behind any hovered point.

## Worth a look

* **Order grain, not item grain.** The source has 180,519 item rows. Shipping dates, mode, status and region are the same for every item in an order, so the model collapses them to 65,752 orders. Delivery rates are per order, not weighted by item count.
* **Clear denominators.** Orders labelled *Shipping canceled* are kept and shown, but left out of the on-time denominator. Late means actual days greater than scheduled days, and it reconciles to the source's own late-risk flag.
* **Average or P90.** A disconnected table drives a selector, and `SWITCH(SELECTEDVALUE(...))` swaps the lead-time measure between the average and the 90th percentile (`PERCENTILEX.INC`).
* **Color from a measure.** Heatmap bands (under 40%, 40 to 70%, 70% and over) come from a DAX measure, and the report says they describe what was observed. They are not service targets.

## Model

`Shipments` (65,752 orders) with `Date`, `Geography`, `Shipping`, `Outcome`, `Duration` and the `Lead metric` selector table. 5 relationships, 15 measures: see [measures.md](measures.md).

## Data

[DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis), from Kaggle (Shashwat Tiwari). Original: Constante, Silva and Pereira (2019), Mendeley Data v5, DOI [10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data was cleaned and reduced to order level for this report. No names, emails, passwords, street addresses or precise coordinates are included. The cleaned snapshot is embedded in Power Query, so the report opens without any connection.
