# Data quality and interpretation

## Snapshot checks

The supplied CSV snapshot contains 138,116 order rows, 397,569 order-item rows, 25,000 customer-master rows, and 1,175 product rows. There are 24,911 customers represented in the orders and 15 product categories.

## Separate source totals

The sums below are direct numeric sums across all rows and statuses. They are **not currency-converted consolidated revenue** and are not a claim about the saved PBIX's filter context.

| Source | Net-sales numeric sum | Profit numeric sum |
| --- | ---: | ---: |
| Order-level CSV | 177,134,263.74 | 76,146,395.76 |
| Order-item CSV | 192,398,877.29 | 82,698,038.55 |

The supplied `dataset_statistics.csv` matches the order-level sums. The report's visual bindings reference measures on the `order_items` table. The discrepancy is present in the supplied source files and should be reconciled before financial use.

`Total Products Used` in the supplied statistics file is 138,116. It should not be interpreted as a distinct-product count: the catalog and order items contain 1,175 distinct product IDs.

## Currency

The order data labels seven currencies, but each product has the same unit price under every currency label and matches the product catalog. Amounts are therefore treated as one common price scale and are not converted.

## Order status

| Status | Order rows |
| --- | ---: |
| Completed | 113,559 |
| Pending | 6,697 |
| Cancelled | 8,398 |
| Returned | 9,462 |

The raw totals include all these statuses. The report measures include completed orders only: 156,796,214.63 net sales and 65,164,085.25 profit at order-item level.

## Static margin benchmark

The scatter plot's reference line is stored as `0.4156` (41.56%, completed orders) and labeled `Overall Margin`. It is a constant in the report definition, so its value does not automatically recompute under category or date filters.

## Files and reproducibility

The CSV files retain the supplied file bytes; only their filenames were normalized. In the report, the sales, profit, and order measures were updated to count completed orders only, and the margin reference line was updated to match. Checksums are recorded in `release-checksums.sha256`.
