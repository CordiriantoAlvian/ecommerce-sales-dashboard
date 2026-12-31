# E-Commerce Sales Dashboard

**A Power BI view of sales performance, profitability, and product-category trends.**

Built by **Cordirianto Alvian** to turn an e-commerce dataset into an interactive sales reporting experience.

**[Download the Power BI report](dashboard/E-Commerce-Sales-Dashboard.pbix)** · **[Browse the source data](data/)**

## Overview

This project brings together sales KPIs, monthly trends, and product-category comparisons on one dashboard. It supports an initial commercial performance review: how much is sold, how much profit is recorded, which categories contribute sales, and how category sales compare with profit margin.

The supplied report contains a single **1920 × 1080** page with a consistent sales-and-profitability layout, four KPI cards, three analytical charts, and two slicers.

## Business questions

- How do net sales, order volume, profit, and average order value compare within a selected period?
- How do recorded sales and profit change month by month?
- Which product categories contribute the most net sales?
- Which categories combine higher sales with stronger margins?
- How does the picture change when a product category or date range is selected?

## Headline results

Completed orders, 2021–2025, with no filters applied (calculated from the source data):

| Net sales | Profit | Orders | Average order value | Profit margin |
| ---: | ---: | ---: | ---: | ---: |
| $156.8M | $65.2M | 113,559 | $1,381 | 41.6% |

## Dashboard features

| Component | What it shows |
| --- | --- |
| KPI cards | Total Net Sales, Total Orders, Total Profit, Average Order Value |
| Monthly line chart | Total Net Sales and Total Profit by Month Start |
| Category bar chart | Total Net Sales by product category |
| Sales vs. margin scatter plot | Category-level Total Net Sales and Profit Margin, with profit and order-count tooltips |
| Product Category filter | Dropdown slicer for category selection |
| Date Range filter | Between-date slicer using order date |

The scatter plot includes an **Overall Margin** reference line set at **41.56%**, the margin across all completed orders. This is a fixed value; see the interpretation notes below.

## Dataset

**Source:** Shair Khan (`datascikhan`), *E-Commerce Sales Analytics Dataset*, Kaggle.  
**[Open the original Kaggle dataset](https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics)**  
The Kaggle listing identifies the dataset license as **CC0: Public Domain**. The source data is credited to its publisher; the dashboard is this portfolio's contribution.

The snapshot supplied for this project covers **1 January 2021–31 December 2025**:

| Source file | Rows | Role |
| --- | ---: | --- |
| `ecommerce_sales_customer_analytics_150k.csv` | 138,116 | Order-level sales and customer attributes; imported as `orders` in the report |
| `order_items.csv` | 397,569 | Product-level order lines and financial fields |
| `customer_master.csv` | 25,000 | Customer dimension |
| `product_catalog.csv` | 1,175 | Product dimension, covering 15 categories |
| `dataset_statistics.csv` | 1 | Publisher-supplied summary for the dataset snapshot |

The order file contains **138,116 unique orders** and **24,911 customers with orders**. Its filename includes `150k`, but the supplied snapshot contains the row count shown above.

## Tools and skills

- **Power BI:** report layout, KPI cards, charts, tooltips, and interactive slicers.
- **Power Query / data preparation:** loading and preparing source tables for analysis.
- **Data modeling:** working with customer, order, order-item, and product tables.
- **DAX measures:** sales, orders, profit, average order value, and profit-margin measures referenced by the report.
- **Validation:** a reproducible Python profiling script for table grain, keys, coverage, and numeric reconciliation.

## Open the dashboard

1. Download [`E-Commerce-Sales-Dashboard.pbix`](dashboard/E-Commerce-Sales-Dashboard.pbix) (use **Download raw file** on GitHub).
2. Open it in a current compatible version of **Power BI Desktop**.
3. Use the Product Category dropdown and Date Range slicer to explore the report.
4. To refresh the data, download the CSVs in [`data/`](data/), then use **Transform data → Data source settings** or the query Source steps to point the queries to your local CSV files.
5. Keep the model table names `orders`, `order_items`, `customer_master`, and `product_catalog` when changing source paths, and check that the relationships still filter the charts as intended.

The `data/` folder holds the five source CSVs under their original dataset filenames.

This repository does not yet include a published Power BI Service report link.

## Model and metric documentation

- [Data model and measure references](docs/data-model.md)
- [Data quality and interpretation notes](docs/data-quality.md)
- [Visual inventory extracted from the PBIX](docs/visual-inventory.json)

### Interpretation notes

- **Currency:** the order data labels seven currencies, but each product has the same unit price under every currency label and matches the product catalog. Amounts are therefore treated as one common price scale and are not converted.
- **Different source totals:** order-level and order-item sales/profit totals differ. The report visuals reference measures on `order_items`; the supplied statistics file aligns with the order-level source. Compare totals at the same grain.
- **Order status:** sales, profit, and order measures count **completed orders only**. Pending, cancelled, and returned orders are excluded; together they are 18.5% of raw line-level net sales.
- **Reference line:** the fixed 41.56% scatter benchmark does not recalculate as an overall-margin measure when slicers change.

See [Data model and measures](docs/data-model.md) for the DAX formulas.

## Reproduce the data checks

Run with Python 3 (standard library only):

```bash
python scripts/profile_data.py data > data_profile.json
```

The script reports row counts, distinct keys, relationship coverage, currencies, order statuses, and separate order/line-level numeric totals. It does not export customer names or individual records.

## Repository contents

| Location | Contents |
| --- | --- |
| `README.md` | Project overview, dataset attribution, and usage instructions |
| `docs/` | Model references, interpretation notes, visual inventory, and file checksums |
| `scripts/profile_data.py` | Reproducible source-data profiling |
| `dashboard/` | Power BI report (`.pbix`) |
| `data/` | Five source CSV files |
| [Published files](docs/release-plan.md) | File sizes, sources, and checksums |

## Author

**Cordirianto Alvian**  
[Portfolio](https://cordiriantoalvian.github.io/cordirianto-alvian-portfolio/) · [GitHub](https://github.com/CordiriantoAlvian)
