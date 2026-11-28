# Selected DAX measures

These examples are transcribed from the project's documented DAX measures, with formatting normalised. They demonstrate the analytical approach rather than providing the entire academic submission or a runnable model. References to order and user identifier columns are schema field names only; no identifier values are included.

## Commercial performance

```dax
total_sales_value =
SUM(order_items[sale_price])
```

```dax
total_orders =
DISTINCTCOUNT(order_items[order_id])
```

```dax
total_customers =
DISTINCTCOUNT(order_items[user_id])
```

## Profitability

```dax
total_cogs =
SUMX(
    order_items,
    RELATED(products[cost])
)
```

```dax
gross_profit =
[total_sales_value] - [total_cogs]
```

```dax
gross_margin_pct =
DIVIDE([gross_profit], [total_sales_value], 0)
```

## Order health

```dax
returned_orders =
CALCULATE(
    [total_orders],
    order_items[Status] = "Returned"
)
```

```dax
return_rate_pct =
DIVIDE([returned_orders], [total_orders], 0)
```

## Time intelligence

```dax
previous_year_sales =
CALCULATE(
    [total_sales_value],
    SAMEPERIODLASTYEAR(dim_date[Date])
)
```

```dax
sales_yoy_pct =
VAR PreviousSales = [previous_year_sales]
RETURN
IF(
    ISBLANK(PreviousSales) || PreviousSales = 0,
    BLANK(),
    DIVIDE([total_sales_value] - PreviousSales, PreviousSales)
)
```

The date dimension must be configured correctly and the reporting period must be comparable when interpreting YoY growth. Sales and profitability use the original model definitions; they do not automatically exclude cancelled or returned transactions.
