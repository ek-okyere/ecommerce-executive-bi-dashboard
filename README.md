# TheLook eCommerce | Executive Business Intelligence Dashboard

**ValueLens Consulting - MSc Business Analytics group project**

We developed an interactive Power BI report to help management monitor sales, profitability, customer behaviour, product performance, order health, and future sales trends.

![Executive overview](dashboards/01-executive-overview.png)

## Business challenge

The aim of the project was to provide management with a single view of commercial and operational performance. We examined the products, customer segments, markets, and acquisition channels that contribute to business performance. We also assessed returns, cancellations, and sales trends to support management decisions.

## Dataset and analytical workflow

The source is **TheLook eCommerce**, a fictional public dataset available through Google BigQuery (`bigquery-public-data.thelook_ecommerce`). Seven source tables were reviewed; four source tables were used in the final analytical model, together with a calculated date dimension.

The data was sourced from Google BigQuery and prepared using Power Query. We assessed data quality, designed the data model, created DAX measures, and developed the interactive Power BI report.

- Reviewed missing values, duplicate identifiers, invalid values, geographic coordinates, date consistency, and referential integrity.
- Corrected data types, merged product distribution-centre information into order items, and standardised missing or inconsistent labels.
- Removed unnecessary personal fields and geometry fields from the analytical preparation, including names, emails, and street addresses.
- Retained records with invalid shipment timestamp sequences for commercial analysis but excluded invalid sequences from fulfilment-duration calculations where applicable.
- Created customer age groups, date attributes, delivery-duration fields, and dedicated audit measures.

## Data model

The analytical model uses a star schema with `order_items` as the central fact table and four dimensions: `users`, `products`, `distribution_centers`, and `dim_date`. Relationships are active, one-to-many, and single-directional from dimension to fact. A disconnected KPI selector supports dynamic reporting.

![Conceptual star schema](data-model/star-schema.png)

The project used eight calculated columns, two calculated tables, and more than 30 business measures. [Selected DAX measures](dax/selected-measures.md) demonstrate profitability, order health, and time intelligence.

## Dashboard highlights

| Page | Business focus |
| --- | --- |
| Executive overview | Sales, gross profit, margin, customers, orders, and trends |
| Product and profitability | Category and brand performance, department profitability, and decomposition tree |
| Customer and geography | Market concentration, age groups, geographic analysis, and traffic sources |
| Operations and order health | Returns, cancellations, delivery times, and order status |
| Outlook and management action | Sales trends, forecasting, moving averages, and dynamic KPI selection |

### Product and profitability

![Product and profitability](dashboards/02-product-profitability.png)

### Customer and geography

![Customer and geography](dashboards/03-customer-geography.png)

### Operations and order health

![Operations and order health](dashboards/04-operations-order-health.png)

The operations page includes a bookmark-controlled [aggregated table view](dashboards/05-operations-table-view.png).

### Outlook and management action

![Outlook and management action](dashboards/06-outlook-management-action.png)

## Key findings

Figures are reported from the captured project snapshot, not from a live business.

| Metric | Reported result |
| --- | ---: |
| Total sales value | $10.77M |
| Gross profit | $5.59M |
| Gross margin | 51.9% |
| Distinct orders | Approximately 125K |
| Customers | Approximately 80K |
| Return rate | 10.06% |
| Cancellation rate | 14.86% |
| Average delivery time | 2.49 days |

- **Product performance:** Outerwear & Coats generated approximately $1.33M in sales and $0.74M in gross profit, followed by Jeans at $1.24M and $0.58M, respectively.
- **Customer and channel concentration:** China, the United States, and Brazil were the largest markets by purchasing customers. Search accounted for approximately $7.6M in sales.
- **Order health:** Clothing Sets recorded a 13.00% return rate, above the reported overall rate of 10.06%. Cancellations and returns warrant further investigation.
- **Delivery performance:** Average delivery durations across distribution centres were approximately 2.46 to 2.52 days.
- **Sales outlook:** Historical trends and the three-month moving average suggest positive sales momentum; forecast estimates remain uncertain.

## Management recommendations

1. Protect availability and margins for high-value product categories, and investigate potential drivers of elevated returns in Clothing Sets.
2. Monitor cancellations and returns by category and distribution centre, alongside profitability and completion rates.
3. Diversify acquisition channels while maintaining Search performance, and use geographic drill-down to inform market decisions.
4. Use sales trends and forecasts to inform inventory and fulfilment planning while maintaining delivery performance.

## Tools and techniques

Google BigQuery, Microsoft Power BI, Power Query, DAX, star schema, data quality auditing, time intelligence, geographic analysis, decomposition trees, bookmarks, slicers, and forecasting.

## Interpretation and limitations

- The dataset is fictional and the figures are illustrative; the project is not a commercial deployment.
- Sales value and gross profit follow the original transaction-level DAX definitions. They are not necessarily realised net revenue or accounting profit after returns and cancellations.
- Distinct order counts by product, status, or distribution centre can be non-additive across groups. The detailed table is not intended to be summed across rows without checking the model grain.
- The reported 100% on-time delivery is based on a five-day threshold for eligible delivered items; the measure and denominator have not been independently recomputed for this showcase.
- The original screenshots retain the reported 68.83% YoY figure and customer department chart, but equivalent-period comparisons and the donut's counts versus percentages have not been independently reconciled. The Outlook moving-average chart also displays a pound currency symbol rather than dollars. These are original report display issues; the screenshots have not been altered to change results.
- The 2026 observation period is partial; forecast estimates are not guaranteed outcomes. No independent forecast backtest is presented.

## Acknowledgement and privacy

We developed this project as **ValueLens Consulting**, a group for the Business Intelligence course in the MSc Business Analytics programme at the University of Ghana Business School. This repository contains selected highlights of our group project for portfolio purposes.

Only aggregate screenshots, a conceptual model diagram, and selected DAX examples are included. Student names and IDs, individual-level records, personal identifiers, original academic submission documents, and the original Power BI file are excluded. The DAX examples contain schema field names, not actual identifier values. This is a static portfolio showcase, not a downloadable or executable Power BI report.
