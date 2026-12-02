# Signal Studio: paid media performance

Ad spend, conversions and return across Google, Meta and TikTok, by campaign type, country and industry.

## Pages

| Page | What it answers |
|---|---|
| 01 Media pulse | Spend, reported revenue and how investment is split across platforms |
| 02 Conversion economics | Cost per click, conversion rate and cost per conversion by campaign type |
| 03 Market lens | Where investment is concentrated, and which countries and industries show stronger return |
| 04 Performance ledger | Monthly performance and every segment combination, sortable |
| 05 Read me | Source, metric definitions and interpretation limits |

## Worth a look

* **Ratios recalculated from totals.** ROAS, CPA, CPC, CPM, CTR and conversion rate are recalculated from summed spend, clicks, impressions and conversions after every filter. Row-level ratios are never averaged.
* **A screening measure, not a verdict.** Spend on rows where reported revenue is below spend is flagged as low-ROAS spend. The report calls it a screening threshold and makes no budget recommendation from it.
* **Limits stated.** Conversions are events, not unique customers. The source names no currency, so amounts are shown in currency units (CU). December ends on the 30th.

## Model

`Ads` (1,800 rows) with `Date`, `Platform`, `Campaign type`, `Country` and `Industry`. 5 relationships, 16 measures: see [measures.md](measures.md).

## Data

[Global Ads Performance (Google, Meta, TikTok)](https://www.kaggle.com/datasets/nudratabbas/global-ads-performance-google-meta-tiktok), by Nudrat Abbas on Kaggle, licensed CC0 (public domain). The observations are simulated and cover 1 January to 30 December 2024.
