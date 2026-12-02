# DAX measures: Finance Performance

All 25 measures in the model, as written in Finance Performance.pbix.

## Finance

### Revenue

Sum of Kaggle Revenue_USD. USD. No additional discount adjustment is applied.

```dax
SUM(Finance[Revenue Amount])
```

### Revenue Budget

Sum of row-level Kaggle Budget_Target; treated as additive revenue targets per the dataset card.

```dax
SUM(Finance[Budget])
```

### Cost of Sales

Sum of source COGS_USD; excludes operating expenses, interest and tax.

```dax
SUM(Finance[COGS])
```

### Gross Profit

Revenue less cost of goods sold. This is not operating or net profit.

```dax
[Revenue] - [Cost of Sales]
```

### Gross Margin

Weighted gross margin: aggregate gross profit divided by aggregate revenue.

```dax
DIVIDE([Gross Profit], [Revenue])
```

### COGS Ratio

```dax
DIVIDE([Cost of Sales], [Revenue])
```

### Budget Variance

Positive means revenue above target; negative means revenue below target.

```dax
[Revenue] - [Revenue Budget]
```

### Budget Variance %

```dax
DIVIDE([Budget Variance], [Revenue Budget])
```

### Budget Attainment

```dax
DIVIDE([Revenue], [Revenue Budget])
```

### Revenue PY

Same calendar dates one year earlier. Blank for multiple years or unavailable 2023 data.

```dax
IF(HASONEVALUE('Date'[Year]), CALCULATE([Revenue], SAMEPERIODLASTYEAR('Date'[Date])))
```

### Revenue YoY %

Latest selected calendar year versus matching prior-year dates, retaining region/product/channel filters. Blank when either comparable revenue period is unavailable.

```dax
VAR ComparisonYear = MAX('Date'[Year])
VAR CurrentDates = FILTER(VALUES('Date'[Date]), YEAR('Date'[Date]) = ComparisonYear)
VAR PreviousDates = SELECTCOLUMNS(CurrentDates, "PriorDate", EDATE('Date'[Date], -12))
VAR CurrentRevenue = CALCULATE([Revenue], REMOVEFILTERS('Date'), TREATAS(CurrentDates, 'Date'[Date]))
VAR PreviousRevenue = CALCULATE([Revenue], REMOVEFILTERS('Date'), TREATAS(PreviousDates, 'Date'[Date]))
RETURN IF(NOT ISBLANK(CurrentRevenue) && NOT ISBLANK(PreviousRevenue), DIVIDE(CurrentRevenue - PreviousRevenue, PreviousRevenue))
```

### Gross Profit PY

```dax
IF(HASONEVALUE('Date'[Year]), CALCULATE([Gross Profit], SAMEPERIODLASTYEAR('Date'[Date])))
```

### Gross Margin PY

```dax
DIVIDE([Gross Profit PY], [Revenue PY])
```

### Margin Change pp

Latest selected calendar year versus matching prior-year dates, retaining region/product/channel filters. Blank when either comparable revenue period is unavailable.

```dax
VAR ComparisonYear = MAX('Date'[Year])
VAR CurrentDates = FILTER(VALUES('Date'[Date]), YEAR('Date'[Date]) = ComparisonYear)
VAR PreviousDates = SELECTCOLUMNS(CurrentDates, "PriorDate", EDATE('Date'[Date], -12))
VAR CurrentRevenue = CALCULATE([Revenue], REMOVEFILTERS('Date'), TREATAS(CurrentDates, 'Date'[Date]))
VAR PreviousRevenue = CALCULATE([Revenue], REMOVEFILTERS('Date'), TREATAS(PreviousDates, 'Date'[Date]))
VAR CurrentProfit = CALCULATE([Gross Profit], REMOVEFILTERS('Date'), TREATAS(CurrentDates, 'Date'[Date]))
VAR PreviousProfit = CALCULATE([Gross Profit], REMOVEFILTERS('Date'), TREATAS(PreviousDates, 'Date'[Date]))
RETURN IF(CurrentRevenue <> 0 && PreviousRevenue <> 0, 100 * (DIVIDE(CurrentProfit, CurrentRevenue) - DIVIDE(PreviousProfit, PreviousRevenue)))
```

### Revenue YTD

```dax
IF(HASONEVALUE('Date'[Year]), TOTALYTD([Revenue], 'Date'[Date]))
```

### Budget YTD

```dax
IF(HASONEVALUE('Date'[Year]), TOTALYTD([Revenue Budget], 'Date'[Date]))
```

### Records

Number of source rows. The dataset does not define these as orders or invoices.

```dax
COUNTROWS(Finance)
```

### Period

```dax
IF(HASONEVALUE('Date'[Year]), FORMAT(SELECTEDVALUE('Date'[Year]), "0"), "2024–2025")
```

### Performance Summary

```dax
VAR R = [Revenue] VAR B = [Revenue Budget] VAR V = [Budget Variance] RETURN IF(ISBLANK(R), "No records match these filters", FORMAT(R / 1000000, "$0.00") & "M revenue | " & FORMAT(ABS(V) / 1000, "$0.0") & "K " & IF(V >= 0, "above", "below") & " target | " & FORMAT([Gross Margin], "0.0%") & " gross margin")
```

### Variance Color

```dax
IF([Budget Variance] >= 0, "#2864B4", "#BE8725")
```

### Over Target

```dax
MAX([Budget Variance], 0)
```

### Under Target

```dax
MIN([Budget Variance], 0)
```

### Revenue Growth Display

Comparison card display; N/A means comparable source data is unavailable.

```dax
IF(ISBLANK([Revenue YoY %]), "N/A", FORMAT([Revenue YoY %], "+0.0%;-0.0%;0.0%"))
```

### Margin Change Display

Comparison card display; N/A means comparable source data is unavailable.

```dax
IF(ISBLANK([Margin Change pp]), "N/A", FORMAT([Margin Change pp], "+0.00;-0.00;0.00") & " pp")
```

### Comparison Caption

Comparison card display; N/A means comparable source data is unavailable.

```dax
VAR Y = MAX('Date'[Year]) RETURN FORMAT(Y, "0") & " vs " & FORMAT(Y - 1, "0") & " | Latest selected year"
```
