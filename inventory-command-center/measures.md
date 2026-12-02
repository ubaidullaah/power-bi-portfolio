# DAX measures: Inventory Command Center

All 18 measures in the model, as written in Inventory Command Center.pbix.

## Inventory

### Records

Daily SKU-warehouse records.

```dax
COUNTROWS(Inventory)
```

### Units Sold

Total units sold in the selected view.

```dax
SUM(Inventory[Units_Sold])
```

### Inventory Units

```dax
SUM(Inventory[Inventory_Level])
```

### Inventory Value

```dax
SUM(Inventory[Inventory Value Source])
```

### Sales Value

```dax
SUM(Inventory[Sales Value Source])
```

### Gross Profit

```dax
SUM(Inventory[Gross Profit Source])
```

### Gross Margin

```dax
DIVIDE([Gross Profit],[Sales Value])
```

### Low Cover Records

```dax
SUM(Inventory[Low Cover Flag])
```

### Low Cover Rate

```dax
DIVIDE([Low Cover Records],[Records])
```

### Below Reorder Records

```dax
SUM(Inventory[Below Reorder Flag])
```

### Below Reorder Rate

```dax
DIVIDE([Below Reorder Records],[Records])
```

### Average Lead Time

```dax
AVERAGE(Inventory[Supplier_Lead_Time_Days])
```

### Average Supply Days

```dax
AVERAGE(Inventory[Supply Days])
```

### Forecast Accuracy

```dax
1 - DIVIDE(SUM(Inventory[Abs Forecast Error]), SUM(Inventory[Demand_Forecast]))
```

### Order Quantity

```dax
SUM(Inventory[Order_Quantity])
```

### Open Procurement Value

```dax
SUMX(Inventory, Inventory[Order_Quantity] * Inventory[Unit_Cost])
```

### Average Reorder Gap

```dax
AVERAGE(Inventory[Reorder Gap Units])
```

### Risk Color

Color bands are descriptive source rates, not operating targets.

```dax
VAR R=[Below Reorder Rate] RETURN IF(ISBLANK(R),"#FFFFFF",IF(R<0.05,"#D8F0E8",IF(R<0.12,"#F7D8A8","#E9A098")))
```
