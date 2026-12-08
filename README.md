# Global Electronics Retail | Tableau Dashboard

UneeQ Interns — Task 2

## Project overview
An interactive Tableau dashboard analyzing global electronics retail sales from January 2016 to February 2021. The project explores financial performance, product categories, brands, customer geography and sales channels.

## Dashboard Preview

![Global Electronics Retail Dashboard](screenshots/dashboard.png)

## Tools
- Tableau Public Desktop
- CSV data sources
- Tableau calculated fields, relationships and dashboard filter actions

## Data model
Sales (62,884 order lines) is related to Products (2,517 records), Customers (15,266 records), Stores (67 records), and Exchange Rates (11,215 records). Products, customers and stores are related by their respective keys; exchange rates are related by order date and currency code.

## Data preparation and validation
- Removed currency symbols and thousands separators from product list prices and costs using calculated fields.
- Checked missing and duplicate keys, including the composite sales key (order number and line item) and exchange-rate key (date and currency).
- Checked sales relationships against the lookup tables.
- Retained missing delivery dates because they are not needed for the sales analysis.
- Classified StoreKey 0 as Online, as identified in the Stores dataset.

## Key performance indicators
| KPI | Result |
|---|---:|
| Revenue (USD) | $55,755,479.59 |
| Total Cost (USD) | $23,092,791.21 |
| Gross Profit (USD) | $32,662,688.38 |
| Gross Profit Margin | 58.58% |
| Total Orders | 26,326 |
| Purchasing Customers | 11,887 |
| Units Sold | 197,757 |
| Average Order Value | $2,117.89 |

## Dashboard features
- Six executive KPI cards
- Monthly revenue trend
- Revenue by product category
- Brand performance, with gross profit represented by color
- Online versus physical store revenue
- Revenue by customer country
- Interactive filtering by category, brand, channel and country

## Key insights
- Computers led all product categories with $19.30 million in revenue, followed by Home Appliances at $10.80 million.
- Adventure Works was the highest-revenue brand at $11.85 million.
- Physical stores accounted for approximately 79.55% of revenue, compared with 20.45% online.
- Revenue increased through 2019 before a marked decline during 2020; the dashboard does not establish the cause.

## Methodology and limitations
Revenue is quantity multiplied by USD product list price. Cost is quantity multiplied by USD unit cost. Gross profit is revenue minus cost; gross margin is total gross profit divided by total revenue. Average order value is total revenue divided by distinct order count. These estimates do not incorporate discounts or actual payment amounts. No currency conversion is needed for the list prices already expressed in USD. The 2021 period is incomplete (through February 20). Delivery dates are missing for 49,719 order lines.

## How to view
Open `Global_Electronics_Retail_Dashboard.twbx` in a compatible Tableau desktop application and select the Global Electronics Retail Dashboard tab. Click a chart mark to filter the other views and clear the selection to return to the full dataset.

## Data privacy
The original customer dataset includes names, birthdays and location information. Do not publish raw customer data or a packaged workbook containing those fields unless the dataset's redistribution permissions and privacy suitability have been confirmed. A public portfolio can instead use an appropriately de-identified workbook and aggregate dashboard screenshots.
