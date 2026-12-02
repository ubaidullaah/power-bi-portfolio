# DAX measures: Sales CRM

All 16 measures in the model, as written in Sales CRM.pbix.

## Opportunities

### Won Revenue

Source close_value for Won opportunities, filtered by close date. A CRM sales outcome, not audited recognized accounting revenue. USD display convention; see source notes.

```dax
CALCULATE(SUM(Opportunities[Close Amount]), KEEPFILTERS('Stage'[Stage] = "Won"))
```

### Won Deals

```dax
COALESCE(CALCULATE(COUNTROWS(Opportunities), KEEPFILTERS('Stage'[Stage] = "Won")), 0)
```

### Lost Deals

```dax
COALESCE(CALCULATE(COUNTROWS(Opportunities), KEEPFILTERS('Stage'[Stage] = "Lost")), 0)
```

### Closed Deals

```dax
[Won Deals] + [Lost Deals]
```

### Win Rate

Count of Won divided by Won + Lost in selected close period and segment. Open deals excluded. Blank when no closed deals.

```dax
DIVIDE([Won Deals], [Closed Deals])
```

### Average Won Deal

```dax
DIVIDE([Won Revenue], [Won Deals])
```

### Average Sales Cycle

Arithmetic mean calendar days from engage_date to close_date for won deals only.

```dax
CALCULATE(AVERAGE(Opportunities[Cycle Days]), KEEPFILTERS('Stage'[Stage] = "Won"))
```

### Opportunity Count

All source opportunities by current stage. Ignores close-date filters; preserves other segment filters.

```dax
COALESCE(CALCULATE(COUNTROWS(Opportunities), REMOVEFILTERS('Close Date')), 0)
```

### Open Deals

Current snapshot count of Prospecting + Engaging; not a historical point-in-time pipeline reconstruction.

```dax
COALESCE(CALCULATE(COUNTROWS(Opportunities), REMOVEFILTERS('Close Date'), KEEPFILTERS('Stage'[Stage] IN {"Prospecting", "Engaging"})), 0)
```

### Engaging Deals

```dax
CALCULATE([Open Deals], KEEPFILTERS('Stage'[Stage] = "Engaging"))
```

### Prospecting Deals

```dax
CALCULATE([Open Deals], KEEPFILTERS('Stage'[Stage] = "Prospecting"))
```

### Open Unassigned

```dax
CALCULATE([Open Deals], KEEPFILTERS('Account'[Account] = "Unassigned account"))
```

### Aged Open Deals

Open engaging deals aged more than 90 days since engagement at the explicit analytical anchor 31 Dec 2017. Prospecting has no date and is excluded.

```dax
CALCULATE([Open Deals], KEEPFILTERS(Opportunities[Open Age Days] > 90))
```

### Average Open Age

```dax
CALCULATE(AVERAGE(Opportunities[Open Age Days]), REMOVEFILTERS('Close Date'), KEEPFILTERS('Stage'[Stage] IN {"Prospecting", "Engaging"}))
```

### Open Account Coverage

```dax
DIVIDE([Open Deals]-[Open Unassigned], [Open Deals])
```

### Won Accounts

```dax
CALCULATE(DISTINCTCOUNT(Opportunities[Account]), KEEPFILTERS('Stage'[Stage] = "Won"))
```
