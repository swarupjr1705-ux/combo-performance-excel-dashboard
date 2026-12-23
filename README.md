
# Combo Performance & Profitability Dashboard

## Project Overview

The Combo Performance & Profitability Dashboard is an Excel-based business analytics solution designed to evaluate restaurant sales performance, combo-order adoption, revenue contribution, and profitability across different branches and shifts.

The project integrates order-level, menu, inventory, and operational data to provide a consolidated view of business performance. Through data integration, KPI calculations, profitability analysis, and interactive reporting, the dashboard helps analyse customer purchasing patterns, compare combo and single-order performance, and evaluate the financial impact of different discount scenarios.

The primary objective is to transform raw operational data into meaningful business metrics and actionable insights that support performance monitoring and informed business decision-making.

## Business Objectives

- Evaluate combo-order adoption and its contribution to total orders.
- Compare Combo and Single orders based on average ticket size, total cost, gross profit, and gross margin.
- Identify branches and shifts with higher combo-order adoption.
- Analyse frequently ordered item-category combinations to understand customer purchasing patterns.
- Evaluate the impact of assumed discounts on selling price and profitability.
- Monitor revenue, inventory levels, customer feedback, and waste-related operational risks.
- Provide a consolidated reporting view to support business performance evaluation.

## Tools & Technologies

- Microsoft Excel
- Excel Tables and Structured References
- XLOOKUP
- SUMIFS and COUNTIFS
- SUMPRODUCT
- AVERAGEIFS
- IF, AND, and IFERROR
- SORT and UNIQUE
- PivotTables and GETPIVOTDATA
- Excel Charts
- Slicers
- Data Validation
- Conditional Formatting

## Project Workflow & Analysis

### 1. Data Integration and Preparation

- Retrieved UnitPrice into the OrderLines dataset.
- Integrated UnitCost and Category information from the Menu dataset.
- Retrieved OrderDate and Branch information from Orders using OrderID.
- Combined relevant information to create a reliable line-level analytical dataset.
- Performed lookup quality checks to ensure retrieved information was suitable for subsequent calculations.

### 2. KPI Calculations

- Calculated LineNetAmount using Quantity, UnitPrice, and DiscountPct.
- Analysed total revenue for July and August 2025.
- Calculated August 2025 lunch-shift revenue for Head Office.
- Counted unique orders containing Beverage items and paid through UPI.
- Calculated average ticket size for July and August combined.

### 3. Order-Level Classification

- Created ComboFlag to identify orders containing at least one Hot Meal and one Beverage.
- Created DiscountFlag to classify orders based on total order discount value.
- Applied order-level classification logic without relying on additional helper columns.

### 4. Gross Margin and Revenue Analysis

- Analysed revenue by Category and Branch for July and August.
- Calculated each branch's percentage contribution towards total category revenue.
- Identified the Top 10 SKUs by August revenue, including quantity sold and revenue generated.
- Calculated gross margin percentage by branch using revenue and food cost.
- Applied conditional formatting to highlight branches with gross margin below 55%.

### 5. Inventory and Daily Performance Monitoring

- Highlighted inventory items where OnHandQty was below ReorderPoint.
- Created a formula-driven daily summary table containing Date, Revenue, Average Feedback Rating, and Average Waste Cost.
- Identified days with revenue below ₹1,500.
- Highlighted days with average feedback ratings below 3.2.
- Monitored waste cost exceeding 4% of daily revenue.
- Incorporated handling for zero or blank daily revenue to avoid divide-by-zero errors.

### 6. Dynamic Value Retrieval

- Developed a selection-based SKU lookup system.
- Enabled users to select a SKU and choose between UnitPrice and UnitCost.
- Retrieved the corresponding value dynamically based on user selections without changing the underlying formula.

### 7. Combo Performance & Profitability Dashboard

Developed a consolidated management dashboard containing the following analytical components:

#### A. Combo Order Performance

- Total combo orders.
- Combo orders as a percentage of total orders.
- Average ticket size of combo orders.
- Average gross profit per combo order.

#### B. Combo vs Single Order Comparison

- Average ticket size.
- Average total cost.
- Average gross profit.
- Gross margin percentage.

#### C. Branch and Shift Analysis

- Percentage of combo orders across individual branches.
- Percentage of combo orders across different shifts.
- Identification of branches and shifts with stronger combo adoption.

#### D. Item-Category Combination Analysis

- Ranked frequently ordered item-category combinations from the most common to the least common.

#### E. Interactive Filtering

- Branch-based dashboard filtering.
- Shift-based dashboard filtering.
- Consistent updating of dashboard elements when filters change.

#### F. Profitability Simulator

- Selection of a Hot Meal SKU and a Beverage SKU.
- Input of an assumed discount percentage.
- Calculation of resulting net selling price.
- Display of food cost, gross profit, and gross margin percentage.
- Retrieval of current beverage stock information.

## Key Performance Indicators (KPIs)

| KPI | Purpose |
|---|---|
| Total Combo Orders | Measures the number of combo orders. |
| Combo Order Percentage | Measures combo adoption relative to total orders. |
| Average Ticket Size | Evaluates average order value. |
| Average Gross Profit | Measures average gross profit per combo order. |
| Gross Margin Percentage | Evaluates profitability relative to revenue. |
| Branch-wise Combo Adoption | Compares combo adoption across branches. |
| Shift-wise Combo Adoption | Compares combo adoption across shifts. |
| Revenue Contribution | Measures branch contribution to category revenue. |
| Waste Cost Percentage | Monitors waste cost relative to daily revenue. |

## Dashboard Preview

![Combo Performance & Profitability Dashboard](IMG_9206.png)

## Project Files

- **Excel Workbook:** Contains the complete dashboard and supporting worksheets.
- **Dashboard Screenshot:** Provides a visual preview of the final dashboard.

## Business Value

The dashboard provides a consolidated view of sales performance, combo-order adoption, and profitability.

It supports business performance evaluation by enabling users to:

- Compare the financial performance of Combo and Single orders.
- Understand differences in combo adoption across branches and shifts.
- Identify frequently purchased item-category combinations.
- Monitor gross margin and revenue contribution.
- Evaluate hypothetical discount scenarios and their effect on profitability.
- Monitor inventory levels and operational performance indicators.

These analytical views help translate operational data into structured information for business monitoring and decision-making.

## Key Learning Outcomes

- Integrating multiple datasets using lookup techniques.
- Applying advanced Excel formulas to calculate business KPIs.
- Understanding order-level classification and aggregation logic.
- Analysing revenue, gross profit, and gross margin.
- Evaluating business performance across categories, branches, and shifts.
- Using PivotTables and interactive slicers for reporting.
- Developing dynamic lookup systems and scenario-based profitability calculations.
- Translating business requirements into structured analytical reports.

## Conclusion

The Combo Performance & Profitability Dashboard demonstrates the application of Microsoft Excel in business analytics and performance reporting.

By combining data preparation, KPI calculations, revenue analysis, profitability evaluation, and interactive dashboard components, the project provides a structured approach to understanding combo-order performance and operational trends.

The resulting dashboard supports data-driven evaluation of sales performance, profitability, and business operations.
