# DAX measures: Retail Atelier

All 15 measures in the model, as written in Retail Atelier.pbix.

## Transactions

### Gross Sales

Positive merchandise invoice value; excludes service and accounting lines. GBP.

```dax
CALCULATE(SUM(Transactions[Line Amount]), Transactions[Flow] = "Sale")
```

### Credit Value

Absolute merchandise cancellation credit value dated when posted; not matched to original sale.

```dax
-CALCULATE(SUM(Transactions[Line Amount]), Transactions[Flow] = "Cancellation credit")
```

### Net Sales

Merchandise sales less cancellation credits; not company accounting revenue.

```dax
[Gross Sales] - COALESCE([Credit Value],0)
```

### Orders

```dax
CALCULATE(DISTINCTCOUNT(Transactions[Invoice]), Transactions[Flow] = "Sale")
```

### Basket Value

Gross merchandise value divided by distinct positive sale invoices in filter context. Product filters give selected-product value per containing invoice.

```dax
DIVIDE([Gross Sales],[Orders])
```

### Units Sold

```dax
CALCULATE(SUM(Transactions[Units]), Transactions[Flow] = "Sale")
```

### Units Per Order

```dax
DIVIDE([Units Sold],[Orders])
```

### Credit Share

Posted credit value / positive sales in same selection; not a cohort return rate.

```dax
DIVIDE([Credit Value],[Gross Sales])
```

### Known Buyers

```dax
CALCULATE(DISTINCTCOUNT(Transactions[Customer]), Transactions[Flow] = "Sale", Transactions[Customer] <> "Unidentified")
```

### Identified Sales

```dax
CALCULATE([Gross Sales],Transactions[Customer] <> "Unidentified")
```

### Identity Coverage

Share of positive merchandise sales associated with a supplied customer ID.

```dax
DIVIDE([Identified Sales],[Gross Sales])
```

### Repeat Buyers

```dax
COUNTROWS(FILTER(FILTER(VALUES(Transactions[Customer]),Transactions[Customer] <> "Unidentified"),[Orders] >= 2))
```

### Repeat Buyer Share

Known buyers with at least two sale invoices within selected period and product/geography context / known buyers. Not retention.

```dax
DIVIDE([Repeat Buyers],[Known Buyers])
```

### Product Sales Share

```dax
DIVIDE([Gross Sales],CALCULATE([Gross Sales],ALLSELECTED(Product)))
```

### Credit Invoices

```dax
CALCULATE(DISTINCTCOUNT(Transactions[Invoice]),Transactions[Flow] = "Cancellation credit")
```
