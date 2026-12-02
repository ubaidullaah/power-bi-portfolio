# DAX measures: Signal Studio

All 16 measures in the model, as written in Signal Studio.pbix.

## Ads

### Ad Spend

Sum of source Spend amount. Monetary amounts are in unspecified source currency units.

```dax
SUM(Ads[Spend amount])
```

### Reported Revenue

Sum of source Revenue amount. Monetary amounts are in unspecified source currency units.

```dax
SUM(Ads[Revenue amount])
```

### Impressions

Sum of source Impression count; not distinct people.

```dax
SUM(Ads[Impression count])
```

### Clicks

Sum of source Click count; not distinct people.

```dax
SUM(Ads[Click count])
```

### Conversions

Sum of source Conversion count; not distinct people.

```dax
SUM(Ads[Conversion count])
```

### ROAS

Reported revenue / spend, ratio of totals. Not incrementality or profit.

```dax
DIVIDE([Reported Revenue],[Ad Spend])
```

### CPA

Spend / recorded conversions; conversions are not verified new customers.

```dax
DIVIDE([Ad Spend],[Conversions])
```

### CTR

Clicks / impressions, weighted by impressions.

```dax
DIVIDE([Clicks],[Impressions])
```

### Conversion Rate

Recorded conversions / clicks, weighted by clicks.

```dax
DIVIDE([Conversions],[Clicks])
```

### CPC

Spend / clicks.

```dax
DIVIDE([Ad Spend],[Clicks])
```

### CPM

Spend per thousand impressions.

```dax
1000 * DIVIDE([Ad Spend],[Impressions])
```

### Records

Source observations, not distinct campaigns.

```dax
COUNTROWS(Ads)
```

### Spend Share

Platform share of spend within current slicer selection.

```dax
DIVIDE([Ad Spend],CALCULATE([Ad Spend],ALLSELECTED('Platform')))
```

### Revenue Share

Platform share of reported revenue within current slicer selection.

```dax
DIVIDE([Reported Revenue],CALCULATE([Reported Revenue],ALLSELECTED('Platform')))
```

### Low ROAS Spend

Spend on observations with reported revenue below spend. Screening rule, not profitability.

```dax
CALCULATE([Ad Spend],FILTER(Ads,Ads[Revenue amount] < Ads[Spend amount]))
```

### Low ROAS Spend Share

Share of spend in source observations below 1x ROAS; not platform-level share.

```dax
DIVIDE([Low ROAS Spend],[Ad Spend])
```
