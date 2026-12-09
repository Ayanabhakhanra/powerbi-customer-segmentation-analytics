# Customer Segmentation & Product Portfolio Analytics (Power BI)

## Executive Summary
An online gift-ware retailer sells to a mix of retail and wholesale customers but treats them all the same. This project answers four business questions: (1) which customer segments generate most of the revenue, (2) which customers are slipping away and can still be won back, (3) which products drive the business, and (4) when and where growth comes from.

Using 1.07M raw transaction records, I built an end-to-end Power BI solution: cleaning in Power Query, a star-schema model, DAX measures, RFM customer segmentation, cohort retention analysis and a 4-page interactive dashboard.

Headline result: 20.5% of customers (Champions) generate 70.3% of revenue, and 737 At Risk customers hold ₹1.65M of past revenue that can be targeted with win-back campaigns.

## Tech Stack
Power BI Desktop | Power Query (M) | DAX | Excel (source data) | GitHub

## Data Source
Online Retail II, UCI Machine Learning Repository (1 Dec 2009 to 9 Dec 2011), UK-based online gift-ware retailer. Link: https://archive.ics.uci.edu/dataset/502/online+retail+ii
Credit: Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D (CC BY 4.0)
Currency note: amounts are the dataset's original values, shown with the ₹ symbol in the dashboard. No currency conversion was applied.

## Data Cleaning (Power Query)
- Combined the two yearly sheets into one Sales table
- Removed cancelled invoices (invoice numbers starting with C)
- Removed rows with no Customer ID, and rows with zero or negative quantity or price
- Removed non-product codes (postage, fees, discounts)
- Fixed data types, trimmed text and created a Revenue column (Quantity x Unit Price)

## Data Architecture & Modeling
![Data Model](assets/Data-Model-View_.png)

A star schema: Sales is the fact table; Customer, Products, Countries and Dates are dimension tables. All relationships are one-to-many (1:*) with single-direction filtering, and Dates is marked as the date table to enable time intelligence.

## Key DAX Formulas Used
**1. Total Revenue** - the headline KPI that every page builds on.
`Total Revenue = SUM(Sales[Revenue])`

**2. Average Order Value** - shows how much a typical order is worth; useful for pricing and bundling decisions.
`Average Order Value = DIVIDE([Total Revenue], DISTINCTCOUNT(Sales[Invoice]))`

**3. Revenue YoY %** - tracks growth against the same period last year.
`Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dates[Date]))`
`Revenue YoY % = DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY])`

**4. Repeat Purchase Rate and RFM Segments** - customers are scored 1 to 5 on Recency, Frequency and Monetary value, then grouped with SWITCH logic into Champions, Loyal, New / Promising, At Risk, Need Attention and Lost / Low Value, so marketing can target each group differently.
`Repeat Purchase Rate = DIVIDE([Repeat Customers], [Total Customers])`

## Dashboard Preview
**Page 1 - Executive Overview**
![Overview](assets/Overview.png)

**Page 2 - Customer Segments (RFM)**
![Customer Segments](assets/Customer-Segment.png)

**Page 3 - Product Portfolio**
![Product Portfolio](assets/Product-Portfolio.png)

**Page 4 - Retention & Cohorts**
![Retention and Cohorts](assets/Retention_Cohort.png)

**Drill-through page - Segment Details**
![Segment Details](assets/Segment-Details.png)

**Custom tooltip**
![Tooltip](assets/Tooltip.png)

## Business Insights
- Revenue is ₹17.43M from 37K orders and 5,852 customers; average order value is ₹476.43.
- 20.5% of customers (Champions) generate 70.3% of revenue. Champions and Loyal together are 43.6% of customers but 82.6% of revenue.
- At Risk customers (737, 12.6% of customers) hold ₹1.65M, about 9.4% of revenue. Lost / Low Value customers are 28% of customers but only 4.1% of revenue.
- The UK contributes roughly 83 to 84% of revenue.
- Revenue peaks in October and November at about 1.7 to 1.9 times a normal month. December 2010 revenue was ₹877K against ₹681K in December 2009 (+29%).
- The top 10 products make up only 8.1% of revenue, so sales are spread across a long tail of products.
- The overall Repeat Purchase Rate is 72.35%, but only about 17 to 23% of new customers in 2010 bought again in the following month.

## Recommendations
1. **Protect Champions:** they are 20.5% of customers and 70.3% of revenue (about ₹10,200 each). Offer early access to new ranges, bulk-order pricing and a named contact. A 5% fall in their spend would cost about ₹0.6M.
2. **Win back At Risk customers:** 737 customers hold ₹1.65M of past revenue. Run a targeted win-back email with a reorder offer before they become Lost. Recovering 20% would secure about ₹0.33M.
3. **Plan for Q4:** October and November run at about 1.7 to 1.9 times a normal month. Lock in stock and start campaigns in August and September to avoid stock-outs at peak.
4. **Fix early repeat buying:** 72% of customers eventually reorder, but only about 1 in 5 buys again in the first month. Add a post-purchase email journey and reorder reminders within 30 days, especially for wholesale buyers.
5. **Review the product range:** the top 10 products are only 8.1% of revenue. Promote true hero products (Regency Cakestand, White Hanging Heart T-Light Holder) and review the weakest tail items before reordering.

## Limitations
- Guest purchases (no Customer ID) are excluded, so segmentation covers identified customers only.
- December 2009 and December 2011 are partial months, so year-on-year comparisons should be read with care.
- A few very large bulk orders that were later cancelled may still be included in revenue (about 1 to 2% of the total). A future refinement would net these off.
- The RFM score thresholds are fixed rules chosen for simplicity, not statistically derived.

## Author
[Ayanabha Khanra] | MBA (Marketing & Operations) | [https://www.linkedin.com/in/ayanabha-khanra/]
