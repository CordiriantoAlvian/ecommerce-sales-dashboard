# Data model and measure references

## Table grain and join keys

The PBIX diagram lists four model tables: `customer_master`, `orders`, `order_items`, and `product_catalog`. The following relationships describe the source join keys and expected grain; all are active, many-to-one, with single-direction filtering.

| Parent | Key | Child | Child key | Expected relationship |
| --- | --- | --- | --- | --- |
| `customer_master` | `customer_id` | `orders` | `customer_id` | One customer to many orders |
| `orders` | `order_id` | `order_items` | `order_id` | One order to many order lines |
| `product_catalog` | `product_id` | `order_items` | `product_id` | One product to many order lines |

Joining order totals to line items repeats an order's totals across its lines. Aggregate each financial measure at its intended grain before comparing results.

## Fields used in the report

| Model table | Referenced fields |
| --- | --- |
| `orders` | `order_date`, `Month Start` |
| `product_catalog` | `product_category` |
| `order_items` | `Total Net Sales`, `Total Orders`, `Total Profit`, `Average Order Value`, `Profit Margin` |

## Measures

```dax
Total Net Sales = CALCULATE(SUM(order_items[net_sales]), orders[order_status] = "Completed")
Total Profit = CALCULATE(SUM(order_items[profit]), orders[order_status] = "Completed")
Total Orders = CALCULATE(DISTINCTCOUNT(order_items[order_id]), orders[order_status] = "Completed")
Average Order Value = DIVIDE([Total Net Sales], [Total Orders])
Profit Margin = DIVIDE([Total Profit], [Total Net Sales])
```

## Validation scope

The measure results were recalculated in Python from the tables stored in the PBIX. Source CSV checks are reproducible with `scripts/profile_data.py`.
