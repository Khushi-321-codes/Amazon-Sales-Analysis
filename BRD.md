# Business Requirements Document (BRD)
## Amazon Sales Analysis – Excel-Based Data Analytics Project

**Project Name:** Amazon Sales Analysis  
**Project Type:** Data Analytics / Exploratory Data Analysis (EDA)  
**Tool Used:** Microsoft Excel  
**Dataset Size:** 128,975 Records  
**Currency:** Indian Rupee (INR)  
**Project Status:** Completed

---

## 1. Executive Summary

The Amazon Sales Analysis project focuses on analyzing e-commerce order and sales data using Microsoft Excel.

The primary objective is to transform raw sales data into meaningful business insights through data cleaning, data analysis, PivotTables, PivotCharts, and an interactive-style dashboard.

The project helps understand sales performance, order distribution, product category performance, monthly sales trends, and geographical order distribution across Indian states.

## 2. Business Problem

E-commerce businesses generate large amounts of transactional data. However, raw data alone does not provide meaningful insights for business decision-making.

The business needs a structured analytical solution to:

- Monitor overall sales performance.
- Identify high-performing product categories.
- Understand order status distribution.
- Analyze monthly sales trends.
- Identify states generating the highest order volumes.
- Monitor fulfilment and sales channel performance.

## 3. Business Objectives

The key objectives of this project are:

1. Analyze total sales and order volume.
2. Calculate the Average Order Value (AOV).
3. Identify cancelled orders.
4. Evaluate product category-wise sales performance.
5. Analyze monthly sales trends.
6. Identify the top 10 states by order volume.
7. Present findings through a centralized Excel dashboard.

## 4. Project Scope

### In Scope

- Data inspection and cleaning.
- Handling inconsistent date formats.
- Identifying missing and invalid values.
- Exploratory Data Analysis (EDA).
- PivotTable-based analysis.
- KPI calculations.
- Data visualization.
- Dashboard development.
- Business insights and recommendations.

### Out of Scope

- Real-time sales monitoring.
- Predictive sales forecasting.
- Machine learning models.
- Live integration with Amazon systems.
- Customer-level behavioral analysis.

## 5. Dataset Overview

The project uses an Amazon e-commerce sales dataset containing approximately 128,975 records.

Key data fields include:

| Field | Description |
|---|---|
| Order ID | Unique order identifier |
| Date | Order date |
| Status | Current order status |
| Fulfilment | Fulfilment method |
| Sales Channel | Sales platform |
| Category | Product category |
| Amount | Order amount |
| Courier Status | Shipment status |
| Qty | Product quantity |
| ship-city | Customer shipping city |
| ship-state | Customer shipping state |
| B2B | Business-to-business indicator |

## 6. Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

| KPI | Result |
|---|---:|
| Total Orders | 128,975 |
| Total Sales | ₹7,85,92,090.30 |
| Average Order Value | ₹648.56 |
| Cancelled Orders | 18,332 |

**Calculation definitions:**

- Total Orders: Count of order records.
- Total Sales: Sum of valid numeric Amount values.
- Average Order Value: Average of valid numeric Amount values.
- Cancelled Orders: Count of records with cancelled status.

**Data note:** The dataset contains 7,795 missing or non-numeric Amount records. AOV is calculated over the 121,180 valid numeric Amount records, not all order records.

## 7. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Import and inspect the raw Amazon sales dataset. |
| FR-02 | Identify and handle inconsistent date formats. |
| FR-03 | Analyze total sales and order volume. |
| FR-04 | Calculate important business KPIs. |
| FR-05 | Analyze order status distribution. |
| FR-06 | Analyze product category-wise sales. |
| FR-07 | Generate monthly sales analysis. |
| FR-08 | Identify the top 10 states by order volume. |
| FR-09 | Create charts and visual reports. |
| FR-10 | Develop a centralized Excel dashboard. |

## 8. Data Analysis and Business Findings

### 8.1 Product Category Analysis

The major revenue-generating categories are:

| Category | Sales |
|---|---:|
| Set | ₹3.92 Crore |
| Kurta | ₹2.13 Crore |
| Western Dress | ₹1.12 Crore |
| Top | ₹53.48 Lakh |

**Business Insight:** Set, Kurta, and Western Dress contribute the majority of recorded sales.

### 8.2 Order Status Analysis

- Total orders: 128,975
- Cancelled orders: 18,332
- Shipped orders: 77,804
- Delivered orders: 28,769

**Business Insight:** The order status distribution helps identify order fulfilment patterns and cancellation levels.

### 8.3 Monthly Sales Analysis

The highest recorded monthly sales were:

| Month | Sales |
|---|---:|
| April | ₹2.05 Crore |
| May | ₹1.78 Crore |
| June | ₹1.53 Crore |

**Business Insight:** April recorded the highest sales among the months analyzed. The sharp decline after June is worth investigating further.

### 8.4 State-wise Order Analysis

The highest order-volume states include:

- Maharashtra – 22,260
- Karnataka – 17,326
- Tamil Nadu – 11,483
- Telangana – 11,330
- Uttar Pradesh – 10,638

**Business Insight:** Maharashtra and Karnataka represent the largest order volumes in the dataset.

## 9. Dashboard Requirements

The final Excel dashboard includes:

1. Total Orders KPI Card.
2. Total Sales KPI Card.
3. Average Order Value KPI Card.
4. Cancelled Orders KPI Card.
5. Order Status Distribution Chart.
6. Sales by Product Category Chart.
7. Monthly Sales Trend Chart.
8. Top 10 States by Order Volume Chart.

The dashboard is designed to provide a consolidated view of business performance.

## 10. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and reporting |
| Excel Formulas | KPI calculations |
| PivotTables | Data summarization |
| PivotCharts | Data visualization |
| Excel Dashboard | Business reporting |

## 11. Expected Business Benefits

- Better visibility into sales performance.
- Identification of high-performing product categories.
- Improved understanding of order status distribution.
- Identification of high-order-volume geographical regions.
- Support for data-driven business decisions.
- Simplified reporting through a centralized dashboard.

## 12. Assumptions and Limitations

- The analysis is based on the supplied dataset.
- The dataset represents historical records, not live transactions.
- Missing Amount values are excluded from numeric sales and average calculations.
- Thirty-three records have missing state information.
- The analysis describes observed patterns and does not establish causal relationships.
- Monthly trends are descriptive and do not represent future forecasts.

## 13. Project Deliverables

- Cleaned and analyzed Excel dataset.
- PivotTables for business analysis.
- KPI calculations.
- Sales and order analysis charts.
- Monthly sales trend visualization.
- State-wise order analysis.
- Final Amazon Sales Dashboard.

## 14. Conclusion

The Amazon Sales Analysis project demonstrates how Microsoft Excel can be used to convert raw e-commerce transactional data into meaningful business insights.

Through data cleaning, exploratory analysis, KPI calculations, PivotTables, PivotCharts, and dashboard development, the project provides a structured understanding of sales performance, product categories, order distribution, and geographical trends.

The project demonstrates practical skills in data analysis, business reporting, data visualization, and analytical problem-solving.

---

**Project Category:** Data Analytics  
**Prepared Using:** Microsoft Excel  
**Document Type:** Business Requirements Document (BRD)
