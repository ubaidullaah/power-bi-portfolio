# Sales CRM: pipeline and sales performance

Won revenue, win rates, pipeline health and rep performance for a B2B sales team.

## Pages

| Page | What it answers |
|---|---|
| 01 Sales performance | Won revenue, average won deal, sales cycle, wins and losses by quarter, and revenue by product |
| 02 Pipeline health | Open opportunities, their age since engagement, and account coverage |
| 03 Rep performance | Revenue and win rate by manager, with a rep scorecard |
| 04 Revenue detail | A monthly sales ledger by account and product |
| 05 Methodology & source | Source, definitions, data quality and limits |

## Worth a look

* **Win rate done properly.** Win rate is won deals divided by won plus lost. Open opportunities are left out of the denominator.
* **Nothing invented.** Open deals have no value in the source, so there is no dollar pipeline, weighted forecast or target. Pipeline health shows counts and age instead.
* **Data gaps kept visible.** 1,425 opportunities without an account are kept as *Unassigned account*. 500 prospects without an engagement date are kept in a *Not dated* age band. Pipeline age is measured to 31 December 2017, an assumed reference date at the end of the data.
* **Clean joins.** The product name `GTXPro` is normalized to `GTX Pro` so it matches the product table.

## Model

`Opportunities` (8,800) with `Close Date`, `Account`, `Product`, `Team`, `Stage` and `Age`. 6 relationships, 16 measures: see [measures.md](measures.md).

## Data

[CRM Sales Opportunities](https://mavenanalytics.io/data-playground/crm-sales-opportunities) from Maven Analytics (labelled Public Domain on Maven's Data Playground), downloaded from Kaggle ([innocentmfa/crm-sales-opportunities](https://www.kaggle.com/datasets/innocentmfa/crm-sales-opportunities), published there under Apache 2.0). It describes a fictional B2B computer-hardware company: 8,800 opportunities from October 2016, with deals closing from March to December 2017.
