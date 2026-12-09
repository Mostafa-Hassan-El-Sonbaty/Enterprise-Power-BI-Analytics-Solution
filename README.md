# 🏢 Enterprise Power BI Analytics Solution

<p align="center">
  <strong>An End-to-End Business Intelligence Solution for Enterprise Performance Analysis</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-28%20Measures-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema-0A9396?style=for-the-badge" />
</p>

---

## 📌 Project Overview

**Enterprise Power BI Analytics Solution** is an end-to-end Business Intelligence project developed using Microsoft Power BI Desktop and the Sample Superstore dataset.

The solution transforms raw sales and operational data into an integrated analytical environment designed to support senior management in monitoring business performance, evaluating profitability, understanding customer behavior, and identifying operational opportunities.

The project covers the complete BI development lifecycle, from data extraction and transformation to dimensional modeling, DAX development, Row-Level Security, and interactive dashboard design.

**Project:** Mini-Project 5 — Enterprise Power BI Analytics Solution  
**Author:** Mostafa Hassan El-Sonbaty  
**Tools:** Power BI Desktop, Power Query (M), DAX, Excel, CSV  
**Dataset:** Sample Superstore 2019  
**Report Period:** 2016–2019

---

## 📑 Table of Contents

1. [Business Objectives](#-business-objectives)
2. [Technology Stack](#-technology-stack)
3. [Data Sources](#-data-sources)
4. [Solution Architecture](#-solution-architecture)
5. [Data Preparation & ETL](#-data-preparation--etl)
6. [Data Model](#-data-model)
7. [DAX & Analytical Measures](#-dax--analytical-measures)
8. [Row-Level Security](#-row-level-security-rls)
9. [Dashboard Showcase](#-dashboard-showcase)
10. [Interactive Features](#-interactive-features)
11. [Key Business Insights](#-key-business-insights)
12. [Performance & Optimization](#-performance--optimization)
13. [How to Run the Project](#-how-to-run-the-project)
14. [Limitations & Notes](#-limitations--notes)
15. [Repository Structure](#-repository-structure)

---

## 🎯 Business Objectives

The primary objective was to develop a consolidated BI solution that enables management to:

- Monitor key business KPIs, including Sales, Profit, Profit Margin, and Orders.
- Analyze sales trends and year-over-year performance.
- Evaluate profitability across categories, sub-categories, products, and regions.
- Understand customer purchasing behavior and segment performance.
- Identify the financial impact of discounting strategies.
- Monitor shipping efficiency and returned orders.
- Compare actual sales performance against monthly targets.
- Provide secure, region-specific access to business information.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and reporting |
| Power Query (M) | Data extraction, transformation, and cleaning |
| DAX | Measures, KPIs, and time intelligence |
| Microsoft Excel | Primary data source |
| CSV | Monthly sales targets |
| Star Schema | Dimensional data modeling |
| Power BI RLS | Data access security |

---

## 📂 Data Sources

The project integrates two main data sources:

| Source | Contents | Records |
|---|---|---:|
| Sample - Superstore 2019.xlsx | Orders | 9,994 |
| Sample - Superstore 2019.xlsx | Returns | 800 |
| Sample - Superstore 2019.xlsx | People | 4 |
| Targets.csv | Monthly Sales Targets | 48 |

**Important Note:** The monthly sales targets are synthetic demonstration data generated from actual monthly sales with approximately ±10% variation. They do not represent actual company targets.

---

## 🏗️ Solution Architecture

The project follows a structured end-to-end Business Intelligence workflow.

```mermaid
flowchart TD
    A["Excel: Orders, Returns, People"] --> B["Power Query: Staging"]
    C["Targets.csv"] --> D["Power Query: Target Transformation"]
    B --> E["Data Cleaning & Transformation"]
    E --> F["Fact & Dimension Tables"]
    D --> G["Fact_Targets"]
    F --> H["Star Schema Data Model"]
    G --> H
    H --> I["DAX Measures & Analytics"]
    I --> J["Row-Level Security"]
    J --> K["Interactive Power BI Dashboards"]
    K --> L["Business Insights & Decision Support"]
```

The architecture includes:

1. Connecting to multiple data sources.
2. Preparing and cleaning raw datasets using Power Query.
3. Building fact and dimension tables.
4. Creating a star-schema data model.
5. Developing 28 DAX measures.
6. Configuring static and dynamic RLS roles.
7. Designing five interactive dashboard pages.
8. Validating analytical results and report interactions.

---

## 🧹 Data Preparation & ETL

Power Query transformations are organized into three main groups:

- **Staging:** Initial data extraction and preparation.
- **Facts:** Transactional and target fact tables.
- **Dimensions:** Customer, product, geography, and date dimensions.

### Key Transformations

- Removed blank rows and duplicate returned Order IDs.
- Corrected missing postal codes for Burlington, Vermont.
- Applied appropriate data types and trimmed text fields.
- Created geographic keys for relationship management.
- Calculated shipping duration in days.
- Merged Returns data to identify returned orders.
- Created customer, product, geography, and date dimensions.
- Imported monthly sales targets from a separate CSV source.

A parameterized `FilePath` was implemented to manage the main Excel workbook location and support easier source-path configuration.

---

## 🧩 Data Model

The solution uses a **Star Schema** to organize transactional data and analytical dimensions.

### Model Components

| Table | Type | Description |
|---|---|---|
| Fact_Sales | Fact | Sales transactions and operational metrics |
| Fact_Targets | Fact | Monthly sales targets |
| Dim_Date | Dimension | Calendar and time intelligence |
| Dim_Customer | Dimension | Customer information |
| Dim_Product | Dimension | Product and category information |
| Dim_Geography | Dimension | Geographic and regional information |
| _Measures | Measures | Centralized DAX measures |
| Security | Security | Dynamic RLS user-region mapping |

### Data Model Diagram

![Data Model](Photos/Data%20Model.png)

**Modeling Highlights:**
- Active relationship between Order Date and Dim_Date.
- Inactive Ship Date relationship for alternative date analysis.
- One-to-many relationships between dimensions and Fact_Sales.
- Single-direction filtering.
- Shared date dimension marked as the official date table.
- Centralized measures table.

---

## 📐 DAX & Analytical Measures

The project includes **28 DAX measures**, organized into four display folders.

| Measure Group | Key Measures |
|---|---|
| Core KPIs | Total Sales, Total Profit, Total Orders, Total Customers, Profit Margin %, Average Order Value |
| Time Intelligence | Sales YTD, QTD, MTD, Previous Month, YoY %, MoM %, Rolling 3M, Sales by Ship Date |
| Operations | Average Shipping Days, Average Discount %, Returned Orders, Return Rate % |
| Targets & Ranking | Sales Target, Sales vs Target %, Customer Rank, Repeat Customers, % of Total Sales |

Additional calculations include:
- Dynamic chart titles.
- Discount Band calculated column.
- Customer ranking using `RANKX`.
- Date-based calculations using `CALCULATE`, `DATEADD`, and `SAMEPERIODLASTYEAR`.
- Rolling-period calculations using `DATESINPERIOD`.
- Alternative date analysis using `USERELATIONSHIP`.

---

## 🔐 Row-Level Security (RLS)

To simulate an enterprise reporting environment, Row-Level Security was implemented on the `Dim_Geography` table.

### Configured Roles

| Role | Security Type | Access |
|---|---|---|
| East Only | Static | East Region |
| West Only | Static | West Region |
| Central Only | Static | Central Region |
| South Only | Static | South Region |
| Regional Manager | Dynamic | Assigned Region based on user email |

The dynamic role uses:

```dax
USERPRINCIPALNAME()
```

The disconnected `Security` table maps user email addresses to their assigned regions.

**Testing:** All configured roles were tested using Power BI's `View as` functionality.

![RLS and Data Model](Photos/Data%20Model.png)

---

## 📊 Dashboard Showcase

The final report includes five main dashboard pages and two hidden supporting pages, all designed using a custom dark theme.

### 1. Executive Overview

<details>
<summary><strong>View Executive Overview Dashboard</strong></summary>

![Executive Overview](Photos/Executive%20Overview%20Dashboard.png)

Provides a management-level overview of:
- Total Sales, Profit, Orders, and Customers.
- Sales trends compared with the previous year.
- Sales and Profit by Category.
- Customer Segment contribution.
- Profit distribution by State.
- Regional performance with a Sales/Profit toggle.

</details>

### 2. Sales & Time Analysis

<details>
<summary><strong>View Sales & Time Dashboard</strong></summary>

![Sales & Time](Photos/Sales%20%26%20Time%20Dashboard.png)

Focuses on:
- Year-over-Year sales growth.
- Year-to-Date and Rolling 3-Month performance.
- Actual Sales vs. Monthly Targets.
- Quarterly and monthly performance.
- Historical sales and profit trends.

</details>

### 3. Profitability Analysis

<details>
<summary><strong>View Profitability Dashboard</strong></summary>

![Profitability](Photos/Profitability%20Dashboard.png)

Explores:
- Profit Margin by Category and Sub-Category.
- Profit distribution using waterfall analysis.
- Discount impact on profitability.
- Lowest-performing products.
- Loss-making product identification.

</details>

### 4. Customer Analysis

<details>
<summary><strong>View Customers Dashboard</strong></summary>

![Customers](Photos/Customers%20Dashboard.png)

Highlights:
- Customer and Segment performance.
- Customer distribution by Region.
- Top 10 customers by Sales.
- Customer profitability.
- Customer ranking and purchasing behavior.

</details>

### 5. Operations Analysis

<details>
<summary><strong>View Operations Dashboard</strong></summary>

![Operations](Photos/Operations%20Dashboard.png)

Monitors:
- Average Shipping Days.
- Return Rate.
- Average Discount.
- Shipping performance by Ship Mode.
- Return Rate by Category and Region.
- Operational performance indicators.

</details>

### Supporting Pages

The report also includes two hidden supporting pages:

- **Product Detail:** A drill-through page for detailed product and sub-category analysis.
- **Tooltip Sub-Cat:** A custom report-page tooltip displaying Sales, Profit, Profit Margin, and monthly trends.

---

## ⚡ Interactive Features

The report was designed to provide an interactive analytical experience rather than static visualizations.

| Feature | Functionality |
|---|---|
| Synced Slicers | Year, Region, and Segment filters |
| Drill-Through | Navigate to detailed product analysis |
| Custom Tooltips | Display contextual sub-category insights |
| Bookmarks | Switch between Regional Sales and Profit |
| Reset Button | Clear report filters |
| Dynamic Titles | Update chart titles based on selected regions |
| Navigation | Consistent navigation across report pages |

---

## 💡 Key Business Insights

The analysis revealed several important findings across the 2016–2019 dataset.

### 1. Business Growth
- Sales increased from approximately $484K in 2016 to $733K in 2019.
- Profit increased from approximately $49.5K to $93.4K.

### 2. Category Profitability
- Technology and Office Supplies achieved profit margins of approximately 17%.
- Furniture recorded a significantly lower margin of approximately 2%.

### 3. Loss-Making Sub-Categories
- Tables generated approximately $17.7K in losses.
- Bookcases and Supplies also recorded negative profitability.

### 4. Discount Impact
- Orders with discounts above 20% were associated with approximately $135K in total losses.
- This highlights the importance of reviewing discounting policies.

### 5. Regional Performance
- West recorded the highest regional profit margin at approximately 15%.
- Central recorded the lowest at approximately 8%.

### 6. Customer Profitability
- Some high-revenue customers generated negative profit margins.
- Revenue alone is not sufficient to evaluate customer value.

### 7. Shipping & Returns
- Standard Class averaged approximately 5 shipping days.
- The overall return rate was approximately 5.9%.
- Regional variations highlighted opportunities for further operational investigation.

### 2019 Executive KPI Snapshot

| KPI | Result |
|---|---:|
| Total Sales | $733,215 |
| Total Profit | $93,439 |
| Profit Margin | 12.7% |
| Total Orders | 1,687 |
| Total Customers | 693 |

---

## 🚀 Performance & Optimization

Several practices were implemented to improve the report's structure and maintainability:

- Star-schema modeling with dedicated dimension tables.
- Removed unused columns before loading data.
- Disabled loading for intermediate staging queries.
- Disabled Auto Date/Time.
- Used a shared date dimension.
- Centralized DAX measures.
- Used `DIVIDE()` and variables (`VAR`) in calculations.
- Applied single-direction relationships.
- Kept visual counts controlled across report pages.

**Performance Analyzer:** Detailed Performance Analyzer evidence remains pending capture from Power BI Desktop.

---

## 💻 How to Run the Project

### Requirements

- Microsoft Power BI Desktop.
- Project source files.
- Excel and CSV support.

### Setup Instructions

1. Clone or download this repository.
2. Extract the project folder.
3. Open `Enterprise Power BI Analytics Solution.pbix` using Power BI Desktop.
4. If prompted, update the `FilePath` parameter to the local location of `Sample - Superstore 2019.xlsx`.
5. Ensure `Targets.csv` remains in the same folder as the Excel workbook.
6. Refresh the data.
7. Explore the five dashboard pages and interactive features.

**Note:** The `Targets.csv` query derives its location from the folder containing the workbook, so keeping both source files together is important.

### Publishing to Power BI Service

To enable scheduled refresh after publishing:
- Configure an appropriate data gateway for local sources, or
- Move the source files to a supported cloud location such as OneDrive or SharePoint.

---

## ⚠️ Limitations & Notes

- Monthly targets are synthetic demonstration data, not actual business targets.
- Regional RLS filters Fact_Sales but does not filter Fact_Targets because targets are company-level.
- Excel and CSV sources do not support query folding.
- Incremental refresh would require a more suitable foldable source to provide its expected performance benefits.
- The default report Year selection is 2019.
- Performance Analyzer evidence is not yet included in the documentation.

---

## 📁 Repository Structure

```text
Enterprise Power BI Analytics Solution/
│
├── Enterprise Power BI Analytics Solution.pbix
├── Enterprise Power BI Analytics Solution.docx
├── Mini_Project_5_Documentation.pdf
│
├── Sample - Superstore 2019.xlsx
├── Targets.csv
├── Rocker_Dark_Theme.json
│
├── 1208.mp4
│
├── Icons/
│   ├── growth.png
│   ├── handshake.png
│   ├── logistic.png
│   ├── money-bag.png
│   └── pie-chart.png
│
└── Photos/
    ├── Data Model.png
    ├── Executive Overview Dashboard.png
    ├── Sales & Time Dashboard.png
    ├── Profitability Dashboard.png
    ├── Customers Dashboard.png
    ├── Operations Dashboard.png
    ├── Drill Through.png
    ├── ToolTip.png
    └── Data pane screenshots...
```

---

## 👨‍💻 Author

**Mostafa Hassan El-Sonbaty**

Aspiring Data & Business Analyst | SQL | Power BI | Python | Excel

- GitHub: [Mostafa-Hassan-El-Sonbaty](https://github.com/Mostafa-Hassan-El-Sonbaty)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/mostafa-hassan-el-sonbaty/)

---

## 🙌 Acknowledgments

This project was completed as part of **Mini-Project 5** in the Professional Data Analyst track at the Digital Egypt Pioneers Initiative (DEPI).

Special thanks to everyone who contributed to the learning experience and helped make this project possible.

Dataset: Microsoft Sample Superstore.

Navigation icons: Flaticon (free plan; attribution requirements apply).

---

<p align="center">
  <strong>Turning Data into Insights, and Insights into Better Decisions. 📊</strong>
</p>

<p align="center">
  ⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
</p>
