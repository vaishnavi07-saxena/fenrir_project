# Brewbird 2025 Annual Sales Data Cleaning, Analysis, and Reporting

## Project Context

Brewbird is a direct-to-consumer specialty coffee brand. Its product range covers whole bean coffee, ground coffee, brewing accessories, and gift sets sold through its website and mobile app. The founders want a clear picture of how the business performed across all of 2025 before setting next-quarter plans. All order data for January through December 2025 lives in one raw CSV file supplied with this brief. The analyst cleans that file, computes the metrics that matter, and delivers the story through charts, a workbook, and a short written report. The audience is non-technical. Clarity is more important than complexity at every step.

---

## Input File

You are given one raw file:

| File name | Format | Description |
|---|---|---|
| Brewbird_RawOrders_2025.csv | CSV | Raw order export covering January to December 2025 |

No other data sources are permitted. All analysis must be derived from this file only.

---

## Deliverables

You must deliver exactly nine files across four parts.

| Part | File name | Format |
|---|---|---|
| 1 | Brewbird_Data_CleanedOrders_v1.csv | CSV |
| 2 | Brewbird_Analysis_Workbook_v1.xlsx | XLSX |
| 3 | monthly_revenue_trend.png | PNG |
| 3 | revenue_by_category.png | PNG |
| 3 | new_vs_returning.png | PNG |
| 3 | revenue_by_region.png | PNG |
| 3 | channel_split.png | PNG |
| 3 | top_products.png | PNG |
| 4 | Brewbird_Insights_Report_2025.pdf | PDF |

---

## Technical Specifications

### Part 1: Data Cleaning

Produce one cleaned CSV file named `Brewbird_Data_CleanedOrders_v1.csv` by applying the following steps to the raw input file.

**Step 1: Remove duplicate orders**
Find every row that shares an `order_id` with another row. Keep only the first occurrence of each `order_id`. Remove all subsequent duplicates. The cleaned file must have no repeated `order_id` values.

**Step 2: Standardise order dates**
Convert every value in the `order_date` column to the format `YYYY-MM-DD`. Mixed formats such as `DD/MM/YYYY`, `MM-DD-YYYY`, and written month names must all be converted. Every `order_date` value in the output file must match the pattern `YYYY-MM-DD` exactly.

**Step 3: Collapse customer type labels**
The `customer_type` column must contain only two values after cleaning: `New` and `Returning`. Map all variant spellings, casing differences, or abbreviations to one of these two values. No other value is permitted in the cleaned file.

**Step 4: Recompute blank total amounts**
Any row where `total_amount` is blank must have its `total_amount` filled in by calculation. The calculation method must be documented in the data dictionary sheet of the workbook. No `total_amount` value may be blank in the cleaned file.

**Step 5: Retain all twelve months**
Do not drop any month during cleaning. The cleaned file must contain at least one order dated in each of the twelve months of 2025: January, February, March, April, May, June, July, August, September, October, November, and December.

**Step 6: Preserve column headers**
The column names in the cleaned file must exactly match the column names in the raw input file. Do not rename any column, add any column, or remove any column.

---

### Part 2: Analysis Workbook

Produce one workbook named `Brewbird_Analysis_Workbook_v1.xlsx`. The workbook must open without errors or corruption. It must contain the following sheets.

**KPI Summary section**
One clearly labelled section or sheet that reports these five KPIs:

| KPI | Definition |
|---|---|
| Total Revenue | Sum of `total_amount` across all cleaned orders |
| Total Orders | Count of distinct `order_id` values in the cleaned file |
| Average Order Value | Total Revenue divided by Total Orders |
| Returning Customer Rate | Count of orders where `customer_type` equals Returning divided by Total Orders, expressed as a percentage |
| Subscription Order Share | Count of orders flagged as subscription orders divided by Total Orders, expressed as a percentage |

**Pivot Table: Revenue by Category**
A pivot table built from the cleaned data. Rows show each product category. Values show the sum of `total_amount` for that category. Column headers must be legible.

**Pivot Table: Revenue by Month**
A pivot table built from the cleaned data. Rows show each calendar month of 2025. Values show the sum of `total_amount` for that month. Months must appear in calendar order, January through December.

**Data Dictionary sheet**
A sheet named `Data Dictionary`. It must define every column that appears in the cleaned CSV. For any column whose values were changed during cleaning, the sheet must explain what was changed and why. The method used to recompute blank `total_amount` values must be explained in plain language on this sheet.

**Dashboard sheet**
A sheet named `Dashboard`. It must display a summary of the key findings from the workbook. It must include at least one working slicer or dropdown filter that, when changed, updates what is displayed on the sheet.

---

### Part 3: Chart Files

Produce exactly six PNG chart files. All charts must use the Brewbird brand colours listed in the Assets Document. Each chart must have a visible title, labelled axes where applicable, and a legend where applicable.

**Chart 1: Monthly Revenue Trend**
File name: `monthly_revenue_trend.png`
Show total revenue for each of the twelve months of 2025. Use a line chart or bar chart. Months must appear in calendar order on the x-axis.

**Chart 2: Revenue by Category**
File name: `revenue_by_category.png`
Show total revenue broken down by product category. Any chart type that clearly shows relative size is acceptable.

**Chart 3: New vs Returning**
File name: `new_vs_returning.png`
Compare New customers and Returning customers. Show either order count or revenue for each group. Label both groups clearly.

**Chart 4: Revenue by Region**
File name: `revenue_by_region.png`
Show total revenue broken down by geographic region as recorded in the data.

**Chart 5: Channel Split**
File name: `channel_split.png`
Show the share of orders or revenue by sales channel. Channels are as recorded in the data, for example website and mobile app.

**Chart 6: Top Products**
File name: `top_products.png`
Show the highest-revenue individual products. Include at least the top five products by revenue. Sort in descending order of revenue.

---

### Part 4: Insights Report

Produce one PDF report named `Brewbird_Insights_Report_2025.pdf`.

The report must be two to three pages in length. It must be written in plain language that a non-technical reader can follow without background in data analysis.

The report must contain:

1. A section that names and explains the top revenue months of 2025. State which month produced the highest revenue and how much that revenue was.
2. A section that names the leading product category by total revenue across 2025.
3. A closing section with at least three recommendations. Each recommendation must be followed by the specific data point from the analysis that supports it.

The report must not contain unexplained jargon or statistical terminology.

---

## Scope Boundaries

The following are out of scope and must not be included in the delivery:

- Any live application, web service, or deployed tool
- Any new data collection beyond the supplied raw CSV
- Any connection to an external database, API, or data source
- Any deliverable not listed in the Deliverables table above
- Any forecasting, predictive modelling, or machine learning
- Any social media, marketing, or campaign work

---

## Acceptance Gates

Delivery is accepted only when all of the following are true:

1. `Brewbird_Data_CleanedOrders_v1.csv` is present.
2. No duplicate `order_id` values exist in the cleaned dataset.
3. Every `order_date` value in the cleaned dataset uses the format `YYYY-MM-DD`.
4. The `customer_type` column in the cleaned dataset contains only `New` and `Returning`.
5. No `total_amount` value is blank in the cleaned dataset.
6. The cleaned dataset includes records from all twelve months of 2025.
7. The cleaned dataset preserves all original column headers.
8. The cleaned dataset is provided as a CSV file.
9. `Brewbird_Analysis_Workbook_v1.xlsx` is present.
10. The workbook opens without file corruption or errors.
11. The workbook contains a KPI summary section.
12. The KPI summary reports Total Revenue.
13. The KPI summary reports Total Orders.
14. The KPI summary reports Average Order Value.
15. The KPI summary reports Returning Customer Rate.
16. The KPI summary reports Subscription Order Share.
17. The workbook contains a pivot table summarising revenue by category.
18. The workbook contains a pivot table summarising revenue by month.
19. The workbook contains a data dictionary sheet.
20. The workbook contains a dashboard sheet.
21. The dashboard includes at least one working slicer or filter.
22. Exactly six chart PNG files are provided.
23. The Monthly Revenue Trend chart is present.
24. The Revenue by Category chart is present.
25. The New vs Returning chart is present.
26. The Revenue by Region chart is present.
27. The Channel Split chart is present.
28. The Top Products chart is present.
29. `Brewbird_Insights_Report_2025.pdf` is present.
30. The report is two to three pages long.
31. The report names the top revenue months of 2025.
32. The report names the leading product category by revenue.
33. The report closes with at least three data-backed recommendations.
