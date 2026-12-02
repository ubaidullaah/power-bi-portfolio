# DAX measures: Dispatch Atlas

All 15 measures in the model, as written in Dispatch Atlas.pbix.

## Shipments

### Orders

Unique order rows, not line items. Includes source shipping-canceled orders.

```dax
COUNTROWS(Shipments)
```

### Eligible Orders

Orders not labeled Shipping canceled; source-reported duration, not proof of physical receipt.

```dax
SUM(Shipments[Eligible flag])
```

### Late Orders

Eligible orders with actual shipping days greater than scheduled days.

```dax
SUM(Shipments[Late flag])
```

### Within Promise

Eligible orders on or before their source scheduled duration.

```dax
[Eligible Orders] - [Late Orders]
```

### On-Time Rate

```dax
DIVIDE([Within Promise],[Eligible Orders])
```

### Late Rate

```dax
DIVIDE([Late Orders],[Eligible Orders])
```

### Canceled Orders

```dax
[Orders] - [Eligible Orders]
```

### Canceled Share

```dax
DIVIDE([Canceled Orders],[Orders])
```

### Average Days

```dax
CALCULATE(AVERAGE(Shipments[Actual days]),Shipments[Eligible flag] = 1)
```

### P90 Days

```dax
PERCENTILEX.INC(FILTER(Shipments,Shipments[Eligible flag] = 1),Shipments[Actual days],0.9)
```

### Promised Days

```dax
CALCULATE(AVERAGE(Shipments[Scheduled days]),Shipments[Eligible flag] = 1)
```

### Mean Late Gap

Average days beyond the promise among late orders only.

```dax
CALCULATE(AVERAGE(Shipments[Gap days]),Shipments[Late flag] = 1)
```

### Selected Lead Time

Lead-time metric slicer controls this measure only; Average is default.

```dax
SWITCH(SELECTEDVALUE('Lead metric'[Lead-time metric],"Average"),"P90",[P90 Days],[Average Days])
```

### Late Heat Color

Descriptive color bins: below 40%, 40–70%, 70% and above; not SLA targets.

```dax
VAR R = [Late Rate] RETURN IF(ISBLANK(R),"#F4F5FA",IF(R < 0.4,"#E4E1F6",IF(R < 0.7,"#F7D9B8","#EAAF74")))
```

### Scope Label

Current selected region or aggregate scope.

```dax
SELECTEDVALUE(Geography[Region],"All selected regions")
```
