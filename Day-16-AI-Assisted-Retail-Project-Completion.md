# Day 16 – AI-Assisted Retail Project Completion & GitHub Documentation

## Overview
Day 16 documents the completion of the Retail Store Performance & Sales Intelligence Power BI project that began during the AI learning journey. The work brought together relational database design, SQL analysis, Power BI data modelling, DAX measures, dashboard design and validation.

The Day 15 record is intentionally preserved as the earlier milestone when the dashboard was still being completed. This Day 16 entry records the finished six-page dashboard.

## Project
**Project title:** AI-Assisted Retail Store Performance & Sales Intelligence  
**Database:** `retail_sales_intelligence`  
**Tools:** MySQL Workbench, Power BI Desktop  
**Coverage:** Bengaluru, Chennai and Hyderabad  
**Data model:** Nine relational tables, plus a Power BI date table.

### Database tables
- `stores`
- `customers`
- `categories`
- `products`
- `orders`
- `order_items`
- `sales_returns`
- `sales_return_items`
- `store_monthly_targets`

## Completed Power BI dashboard – six pages
1. **Home** – project landing page and navigation.
2. **Executive Command Center** – high-level business KPIs.
3. **Regional & Store Intelligence** – city and store performance.
4. **Product & Category Intelligence** – product and category analysis.
5. **Revenue & Target Performance** – revenue trends and target tracking.
6. **Profitability & Returns** – profit, margin and returns analysis.

## Dashboard design and usability
- Applied a consistent dark navy dashboard theme.
- Added page titles and subtitles and refined visual alignment and spacing.
- Added navigation buttons across all six pages and tested page navigation.
- Added City and Month slicers and synchronized them across the five analytical pages; the Home page is excluded.
- Tested slicer interactions and navigation.

## Key KPI results
The following figures reflect the sample dataset and the completed analysis:

| KPI | Result |
|---|---:|
| Total Revenue | ₹186,268.00 |
| Completed Orders | 10 |
| Average Order Value | ₹18,626.80 |
| Quantity Sold | 27 |
| Distinct Products Sold | 10 |
| Gross Profit | ₹42,843 |
| Gross Profit Margin | 23.00% |
| Refunded Amount | ₹53,000 |
| Net Revenue After Returns | ₹133,268 |

## Calculation approach
- Revenue is calculated at order-item level using selling price multiplied by quantity, less the line-level discount.
- Completed orders are used for the sales KPIs.
- Gross profit is calculated from selling price less unit cost, multiplied by quantity, with the line-level discount deducted.
- Refunds are analysed separately using return records with a `Refunded` status. Net revenue after returns is total revenue less the refunded amount.

## Selected business observations
- Bengaluru contributes the largest share of revenue among the three cities in this sample.
- Electronics is the leading category by revenue.
- Laptop is the leading product by revenue and gross profit.
- Men's T-Shirt has the highest product-level gross profit margin in the recorded sample.
- Store-level overall gross profit margin should be interpreted as a weighted margin, not a simple average of store percentages.

## Data limitation
There are no recorded sales for March in the sample data. A -100% month-over-month result for March therefore reflects the absence of March sales records in this dataset; it should not be presented as evidence of a confirmed real-world business decline.

## Learning outcomes
- Designed and populated a relational MySQL database using primary and foreign keys.
- Practised SQL joins, aggregations and business-focused queries.
- Loaded and modelled multiple related tables in Power BI.
- Built and validated DAX measures for revenue, orders, AOV, profit, margin and returns.
- Designed a multi-page dashboard with synchronized slicers and page navigation.
- Translated sample retail data into business-facing observations and KPIs.

## Day 16 completion checklist
- [x] Reviewed the Day 12–15 project learning records.
- [x] Preserved the original Day 15 progress record.
- [x] Documented the completed six-page dashboard.
- [x] Recorded the main KPIs, calculation approach and data limitation.
- [ ] Add final dashboard screenshots.
- [ ] Add supporting project assets (Power BI file and SQL scripts, where appropriate).
- [ ] Complete the repository's main README with project navigation.

## Reflection
This project provided an end-to-end practical exercise connecting database design, SQL, data modelling, DAX and dashboard storytelling. It also strengthened the habit of validating calculations and explaining the limitations of sample data before drawing business conclusions.

## Related learning records
- [Day 12 – Retail project planning and database design](Day-12-AI-Assisted-Retail-Store-Performance-Sales-Intelligence.md)
- [Day 13 – SQL JOINs and aggregations](Day-13-AI-Assisted-SQL-JOINs-and-Aggregations.md)
- [Day 14 – SQL business analysis](Day-14-AI-Assisted-SQL-Business-Analysis.md)
- [Day 15 – Retail dashboard development milestone](Day-15-Retail-Store-Performance-Intelligence.md)
