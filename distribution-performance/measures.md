# DAX measures: Distribution Performance

All 36 measures in the model, as written in Distribution Performance.pbix.

## Sales

### Net Sales

```dax
SUM(Sales[NetSales])
```

### Gross Sales

```dax
SUM(Sales[GrossSales])
```

### Discounts

```dax
SUM(Sales[DiscountAmount])
```

### COGS

```dax
SUM(Sales[COGSAmount])
```

### Gross Profit

```dax
[Net Sales] - [COGS]
```

### Gross Margin

Ratio of total gross profit to total net sales; never average line margins.

```dax
DIVIDE([Gross Profit], [Net Sales])
```

### Units Sold

```dax
SUM(Sales[Units])
```

### Sales Orders

Orders with at least one shipped/invoiced line in the selected shipment-date/product/location scope.

```dax
DISTINCTCOUNT(Sales[OrderID])
```

### Sales PY

```dax
CALCULATE([Net Sales], SAMEPERIODLASTYEAR('Date'[Date]))
```

### Sales YoY %

Blank when previous-year data is unavailable.

```dax
DIVIDE([Net Sales] - [Sales PY], [Sales PY])
```

### Sales YTD

```dax
TOTALYTD([Net Sales], 'Date'[Date])
```

### Revenue Target

Monthly Excel target allocated equally to each calendar day; partial months get proportional targets.

```dax
SUM(Targets[RevenueTarget])
```

### Gross Profit Target

```dax
SUM(Targets[GrossProfitTarget])
```

### Sales Variance

```dax
[Net Sales] - [Revenue Target]
```

### Target Attainment

Explicit double numerator avoids fixed-decimal rounding when dividing currency by daily allocated targets.

```dax
DIVIDE(CONVERT([Net Sales], DOUBLE), [Revenue Target])
```

### GP Variance

```dax
[Gross Profit] - [Gross Profit Target]
```

### Snapshot Value

Internal measure; meaningful for one snapshot day only.

```dax
SUM(Inventory[InventoryValue])
```

### Ending Inventory

Value at latest available snapshot date in the selection, not a sum of daily values.

```dax
VAR AsOfDate = MAX(Inventory[Date]) RETURN IF(NOT ISBLANK(AsOfDate), CALCULATE([Snapshot Value], KEEPFILTERS('Date'[Date] = AsOfDate)))
```

### Average Inventory

Arithmetic mean of each selected day's total stock value. Complete daily snapshots in demo.

```dax
AVERAGEX(VALUES('Date'[Date]), CALCULATE([Snapshot Value]))
```

### Inventory Turns

Selected-period COGS divided by average daily inventory at cost; not annualized. Double numerator preserves ratio precision.

```dax
DIVIDE(CONVERT([COGS], DOUBLE), [Average Inventory])
```

### Days in Scope

```dax
COUNTROWS(VALUES('Date'[Date]))
```

### Inventory Days

Average inventory / selected-period COGS × selected calendar days.

```dax
DIVIDE([Average Inventory], [COGS]) * [Days in Scope]
```

### Stockout Rate

Zero-closing-stock SKU-location-days / all selected SKU-location-days.

```dax
DIVIDE(SUM(Inventory[StockoutFlag]), COUNTROWS(Inventory))
```

### Below Reorder Rate

```dax
DIVIDE(SUM(Inventory[BelowReorderFlag]), COUNTROWS(Inventory))
```

### Ending Units

```dax
VAR AsOfDate = MAX(Inventory[Date]) RETURN CALCULATE(SUM(Inventory[ClosingUnits]), KEEPFILTERS('Date'[Date] = AsOfDate))
```

### Requested Units

```dax
SUM(Fulfillment[OrderedUnits])
```

### Shipped Units

```dax
SUM(Fulfillment[ShippedUnits])
```

### Unfilled Units

```dax
[Requested Units] - [Shipped Units]
```

### Unit Fill Rate

```dax
DIVIDE([Shipped Units], [Requested Units])
```

### Processed Lines

```dax
COUNTROWS(Fulfillment)
```

### OTIF Lines

```dax
SUM(Fulfillment[OTIFFlag])
```

### Line OTIF

Lines shipped on/before promise AND in full / all processed lines, including unfilled lines. Not whole-order OTIF.

```dax
DIVIDE([OTIF Lines], [Processed Lines])
```

### On Time Line Rate

```dax
DIVIDE(SUM(Fulfillment[OnTimeFlag]), [Processed Lines])
```

### Average Processing Days

```dax
AVERAGE(Fulfillment[ProcessingDays])
```

### Location Scope

```dax
SELECTEDVALUE(Location[Location], "All selected locations")
```

### Reporting Period

```dax
FORMAT(MIN('Date'[Date]), "dd MMM yyyy") & " – " & FORMAT(MAX('Date'[Date]), "dd MMM yyyy")
```

## Row-level security

### Role RegionalManager, table Location

```dax
VAR Login = LOWER(USERPRINCIPALNAME()) RETURN COUNTROWS(FILTER(UserRegion, LOWER(UserRegion[UPN]) = Login && UserRegion[Region] = Location[Region])) > 0
```

### Role RegionalManager, table UserRegion

```dax
LOWER(UserRegion[UPN]) = LOWER(USERPRINCIPALNAME())
```
