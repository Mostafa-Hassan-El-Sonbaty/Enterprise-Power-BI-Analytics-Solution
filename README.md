Enterprise Power BI Analytics Solution
An end-to-end Business Intelligence project built with Microsoft Power BI using the Sample Superstore dataset. The solution is designed to help senior management explore sales performance, profitability, customer behavior, and operational KPIs through a structured data model and a set of interactive dashboards.
Project: Mini-Project 5 — Enterprise Power BI Analytics Solution
Author: Mostafa Hassan
Tools: Power BI Desktop, Power Query (M), DAX, Excel, CSV

Table of Contents
- Business Objective
- Data Sources
- Solution Architecture
- Data Preparation
- Data Model
- DAX and Analytics
- Row-Level Security
- Dashboard Pages
- Interactive Features
- Key Business Insights
- How to Open the Project
- Limitations and Notes
- Repository Contents
Business Objective
Senior management needs a consolidated view of business performance across sales, profit, customers, and operations. This project brings those perspectives together in one Power BI solution, enabling users to:
- Monitor sales, profit, margin, and order KPIs.
- Compare performance across time, regions, categories, and customer segments.
- Identify loss-making products and the impact of discounting.
- Review shipping performance and returned orders.
- Explore performance using interactive filters and drill-through navigation.
Data Sources
Source	Contents
Sample - Superstore 2019.xlsx	Orders, Returns, and People worksheets
Targets.csv	Monthly sales targets from January 2016 through December 2019


The Orders worksheet contains 9,994 rows, Returns contains 800 rows before deduplication, and People contains regional manager information.

Important: The monthly targets are synthetic demonstration data generated from actual monthly sales with an approximate variation of ±10%. They are not actual company targets.
Solution Architecture
The solution follows an end-to-end BI workflow:
1. Connect to the Excel workbook and CSV target file.
2. Prepare and clean source data using Power Query.
3. Build fact and dimension tables using a star-schema approach.
4. Create DAX measures for core KPIs, time intelligence, operations, targets, and rankings.
5. Configure row-level security roles.
6. Build interactive report pages for executive and operational analysis.
7. Validate key measures against independent figures and test report interactions.
Data Preparation
Power Query is organized into Staging, Facts, and Dimensions groups.

Key transformations include:
- Removing blank rows and duplicate returned Order IDs.
- Correcting missing postal codes for Burlington, Vermont.
- Applying appropriate data types and trimming text fields.
- Creating a geographic key and calculating shipping days.
- Merging Returns data to identify returned orders.
- Creating customer, product, geography, and date dimensions.
- Loading monthly targets from the separate CSV source.
A FilePath parameter is used to locate the Excel workbook. The Targets query derives its folder path from this parameter.
Data Model
The model uses a star-schema structure with:
- Fact tables: Fact_Sales and Fact_Targets
- Dimensions: Dim_Date, Dim_Customer, Dim_Product, and Dim_Geography
- Measures table: _Measures
- Security table: Security (disconnected, used by the dynamic RLS role)
The sales fact table connects to the dimensions through customer, product, geography, and date keys. The active date relationship uses Order Date; Ship Date is available through an inactive relationship for ship-date analysis.

DAX and Analytics
The project includes 28 DAX measures, organized into display folders:
Measure group	Examples
Core KPIs	Total Sales, Total Profit, Total Orders, Total Customers, Profit Margin %, Average Order Value
Time Intelligence	Sales YTD, QTD, MTD, Previous Month, YoY %, MoM %, Rolling 3M, Sales by Ship Date
Operations	Average Shipping Days, Average Discount %, Returned Orders, Return Rate %
Targets & Ranking	Sales Target, Sales vs Target %, Customer Rank, Repeat Customers, % of Total Sales


Time-intelligence calculations use the shared date dimension. The model also includes a calculated Discount Band column to support discount analysis.
Row-Level Security
RLS is configured on Dim_Geography, allowing the security filter to flow to the sales fact table.

Configured roles:
- Static regional roles: East Only, West Only, Central Only, and South Only.
- Dynamic Regional Manager role, which uses the signed-in user's email (USERPRINCIPALNAME()) to identify the assigned region through the disconnected Security table.
The roles were tested using Power BI's View as functionality.

Known limitation: Fact_Targets contains company-level targets and is not related to Region. Therefore, regional RLS does not filter target values.
Dashboard Pages
The report contains five main dashboard pages and two hidden supporting pages.
1. Executive Overview
A management-level snapshot of performance, including headline KPIs, sales trends, category and segment performance, profit by state, and a regional Profit/Sales toggle.

2. Sales & Time
Focuses on sales growth and time-based performance through YoY, YTD, rolling-three-month, and target comparisons.

3. Profitability
Explores profit by sub-category, profit margin, discount bands, and the lowest-performing products.

4. Customers
Highlights customer and segment performance, regional customer distribution, and the top customers by sales.

5. Operations
Tracks shipping duration, return rates, discount levels, and operational performance by ship mode, region, and category.

Hidden supporting pages
- Product Detail: A drill-through page for detailed product and sub-category analysis.
- Tooltip Sub-Cat: A report-page tooltip showing sales, profit, margin, and monthly sales trend for a selected sub-category.
Interactive Features
- Synced Year, Region, and Segment slicers.
- Product Detail drill-through with a Back button.
- Custom report-page tooltip for sub-category analysis.
- Bookmarks to switch a regional chart between Profit and Sales.
- Reset button to clear slicers.
- Dynamic chart titles based on selected region.
- Dark custom theme and consistent navigation across report pages.

Key Business Insights
The following findings are based on the project analysis. Unless stated otherwise, figures refer to the full 2016–2019 dataset.
1. Business growth: Sales increased from approximately $484K in 2016 to $733K in 2019, while profit increased from approximately $49.5K to $93.4K.
2. Category profitability: Technology and Office Supplies achieved margins of approximately 17%, while Furniture was around 2%.
3. Loss-making sub-categories: Tables recorded approximately $17.7K in losses across the full period, followed by Bookcases and Supplies.
4. Discount impact: Orders with discounts above 20% were associated with losses of approximately $135K overall, highlighting the need to review discount policies.
5. Regional differences: The West had the highest regional margin at approximately 15%, while Central was the lowest at approximately 8%.
6. Customer profitability: Some high-sales customers had negative margins, showing why revenue should be evaluated alongside profitability.
7. Shipping and returns: Standard Class averaged around five shipping days. The overall return rate was approximately 5.9%, with notable regional variation.
2019 headline figures
KPI	Result
Total Sales	$733,215
Total Profit	$93,439
Profit Margin	12.7%
Total Orders	1,687
Total Customers	693


How to Open the Project
1. Download or clone this repository.
2. Open Enterprise Power BI Analytics Solution.pbix using Power BI Desktop.
3. If Power BI asks for source locations, update the FilePath parameter to the local path of Sample - Superstore 2019.xlsx.
4. Ensure Targets.csv remains in the same project folder as the workbook, because the Targets query derives its location from FilePath.
5. Refresh the data.
The project uses local Excel and CSV files. If publishing to Power BI Service, configure a gateway or move the source files to a supported cloud location such as OneDrive or SharePoint before setting up scheduled refresh.
Limitations and Notes
- Targets.csv contains synthetic targets for demonstration purposes.
- The target fact table is company-level and is not filtered by regional RLS.
- Excel and CSV sources do not support query folding; incremental refresh would therefore not provide the expected query-folding benefit with the current sources.
- Performance Analyzer evidence was still listed as pending in the project documentation.
- The report's default Year selection is 2019.
Repository Contents
File	Description
Enterprise Power BI Analytics Solution.pbix	Main Power BI report
Enterprise Power BI Analytics Solution.docx	Project brief and requirements
Mini_Project_5_Documentation.pdf	Detailed technical documentation
Sample - Superstore 2019.xlsx	Main Excel source workbook
Targets.csv	Monthly demonstration targets
Rocker_Dark_Theme.json	Custom report theme
Data Model.png	Model relationship diagram
Executive Overview Dashboard.png	Executive overview screenshot
Sales & Time Dashboard.png	Sales and time analysis screenshot
Profitability Dashboard.png	Profitability screenshot
Customers Dashboard.png	Customer analysis screenshot
Operations Dashboard.png	Operations screenshot
Drill Through.png	Drill-through page screenshot
ToolTip.png	Report tooltip screenshot

Feedback and suggestions are welcome!
