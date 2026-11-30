# Day 15 – Retail Store Performance & Sales Intelligence

## Project overview
A hands-on retail analytics project using **MySQL, Power BI and AI-assisted learning** to analyse sales performance across Bengaluru, Chennai and Hyderabad.

- **Database:** `retail_sales_intelligence`
- **Tools:** MySQL Workbench and Power BI Desktop
- **Data model:** 9 relational tables
- **Dashboard direction:** Premium Dark theme
- **Status:** 15 planned KPI/analysis milestones completed; five-page dashboard and final portfolio packaging remain in progress.

## Business objectives
- Monitor revenue, orders and average order value.
- Compare store and city performance.
- Analyse product and category revenue and profitability.
- Track monthly revenue trends and target performance.
- Understand discounts, refunds and returns.

## Data model
Tables: `stores`, `customers`, `categories`, `products`, `orders`, `order_items`, `sales_returns`, `sales_return_items`, `store_monthly_targets`.

### Metric and modelling notes
- Sales KPIs use completed orders.
- Revenue = `(unit_selling_price × quantity) − discount_amount`.
- Gross profit uses historical `unit_cost_at_sale`.
- `discount_amount` is treated as the total discount for each order-item row.
- Category analysis follows `categories → products → order_items`.
- Refunds are kept separate from gross sales; illustrative net revenue = Total Revenue less refunded amount.
- The dataset does not contain inventory-on-hand, vendor-cost or customer-feedback data.

## KPI results

| KPI | Result |
|---|---:|
| Total Revenue | ₹186,268.00 |
| Total Orders | 10 |
| Average Order Value | ₹18,626.80 |
| Total Quantity Sold | 27 |
| Distinct Products Sold | 10 |
| Total Discount Amount | Approximately ₹6,880 |
| Total Refund Amount | ₹53,000 |
| Net Revenue After Returns | ₹133,268 |
| Gross Profit | ₹42,843 |
| Gross Profit Margin | 23.00% |

Total Revenue, Gross Profit and Total Refund Amount were validated against MySQL.

## Business analysis

### Store-wise revenue

| Store | Revenue |
|---|---:|
| Bangalore Central | ₹112,698 |
| Bangalore South | ₹33,398 |
| Chennai Central | ₹28,772 |
| Hyderabad Central | ₹11,400 |
| **Total** | **₹186,268** |

### Store-wise gross profit and margin

| Store | Gross Profit | Margin |
|---|---:|---:|
| Bangalore Central | ₹24,598 | 21.83% |
| Bangalore South | ₹8,498 | 25.44% |
| Chennai Central | ₹6,547 | 22.75% |
| Hyderabad Central | ₹3,200 | 28.07% |
| **Total** | **₹42,843** | **23.00%** |

The total margin is a weighted overall margin, not a simple average of store margins.

### Category-wise revenue and profitability

| Category | Revenue | Gross Profit | Margin |
|---|---:|---:|---:|
| Electronics | ₹155,000 | ₹33,000 | 21.29% |
| Furniture | ₹14,000 | ₹3,800 | 27.14% |
| Home Appliances | ₹8,100 | ₹2,600 | 32.10% |
| Clothing | ₹6,643 | ₹2,943 | 44.30% |
| Grocery | ₹2,525 | ₹500 | 19.80% |
| **Total** | **₹186,268** | **₹42,843** | **23.00%** |

Electronics accounts for approximately 83.2% of revenue in this sample. Laptop revenue is ₹106,500 and Smartphone revenue is ₹48,500. Clothing has the highest category margin in this sample.

### Monthly revenue trend

| Month | Revenue | Previous month revenue | MoM growth |
|---|---:|---:|---:|
| Jan 2026 | ₹92,621 | — | 0.00% |
| Feb 2026 | ₹93,647 | ₹92,621 | 1.11% |
| Mar 2026 | No recorded sales | ₹93,647 | -100% shown in current visual |

**Data caveat:** March has no recorded sales transactions in this sample. The -100% visual result reflects missing March sales records and must not be interpreted as a confirmed business decline.

### Product-wise revenue and profitability

| Product | Revenue | Gross Profit | Margin |
|---|---:|---:|---:|
| Laptop | ₹106,500 | ₹22,500 | 21.13% |
| Smartphone | ₹48,500 | ₹10,500 | 21.65% |
| Study Table | ₹8,000 | ₹2,000 | 25.00% |
| Office Chair | ₹6,000 | ₹1,800 | 30.00% |
| Electric Kettle | ₹5,100 | ₹1,800 | 35.29% |
| Men's T-Shirt | ₹3,745 | ₹1,745 | 46.60% |
| Mixer Grinder | ₹3,000 | ₹800 | 26.67% |
| Women's Jeans | ₹2,898 | ₹1,198 | 41.34% |

**Key findings**
- Laptop generates the highest revenue and gross profit.
- Men's T-Shirt has the highest gross profit margin at 46.60%.
- The product with the highest revenue is not necessarily the product with the highest margin.

## Planned five-page dashboard
1. Executive Command Center
2. Regional & Store Intelligence
3. Product & Category Intelligence
4. Revenue & Target Performance
5. Profitability & Returns

### Visual design direction
Premium Dark palette:
- Deep navy `#101C2B`
- Slate navy `#1B2B3D`
- Muted teal `#46B8A9`
- Soft amber `#E6A34A`
- Muted lavender `#8C83D9`
- Soft blue `#5C9ED6`
- Off-white `#E8EEF5`

Each page will have its own composition while retaining consistent navigation and visual language.

## Learning outcomes
- Translated business questions into KPIs and Power BI visuals.
- Practised DAX with `CALCULATE`, `SUMX`, `DISTINCTCOUNT`, `DIVIDE`, `DATEADD` and `ISINSCOPE`.
- Validated Power BI calculations against MySQL.
- Analysed revenue, gross profit and margin separately.
- Used a Date table for month-based analysis.
- Interpreted data limitations before making business recommendations.

## Remaining work
- Build and refine all five dashboard pages.
- Validate monthly target data and target-achievement calculations.
- Add navigation, slicers and useful interactions.
- Test calculations, filters, date behaviour and return logic.
- Capture final screenshots and complete portfolio documentation.

---
*This README documents the Day 15 KPI and analysis milestone. The five-page dashboard is not yet finished.*
