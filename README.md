<<<<<<< HEAD
\# Superstore Sales Analysis Dashboard



\## Project Overview



The Superstore Sales Analysis Dashboard is an interactive business intelligence project developed using Microsoft Power BI. It analyzes retail sales data to understand business performance, identify sales trends, and explore profitability across different regions, categories, and customer segments.



The dashboard presents important business information through KPI cards, charts, and interactive slicers, helping users explore the data and understand key business insights.



\## Objectives



\- Analyze overall sales and profit performance.

\- Track sales trends over time.

\- Compare sales across different regions.

\- Understand category-wise sales and profit.

\- Analyze customer segment contributions.

\- Present business insights through interactive visualizations.



\## Tools and Technologies



\- \*\*Microsoft Power BI Desktop\*\* – Dashboard creation and data visualization.

\- \*\*Microsoft Power Query\*\* – Data cleaning and transformation.

\- \*\*DAX (Data Analysis Expressions)\*\* – Calculated measures and business metrics.

\- \*\*Microsoft Excel / CSV\*\* – Dataset handling.

\- \*\*Microsoft PowerPoint\*\* – Project presentation and summary.



\## Dataset



The project uses the Sample Superstore dataset, which contains retail sales information.



The dataset includes details such as:



\- Order Date

\- Ship Date

\- Region

\- Category

\- Sub-Category

\- Segment

\- Sales

\- Quantity

\- Discount

\- Profit



\## Dashboard Features



\### 1. Key Performance Indicators (KPIs)



The dashboard displays the following important metrics:



\- Total Sales

\- Total Profit

\- Total Orders

\- Sales Growth



\### 2. Interactive Filters



Users can filter the dashboard using:



\- Year

\- Region

\- Category



\### 3. Visualizations



The dashboard includes:



\- Monthly Sales Trend – Displays sales performance over time.

\- Sales by Region – Compares sales across different geographical regions.

\- Sales by Category – Shows the contribution of each product category.

\- Profit by Category – Compares profitability across product categories.

\- Sales and Profit by Year – Displays yearly sales and profit performance.

\- Profit Distribution by Segment – Shows how different customer segments contribute to profit.



\## DAX Measures



The following DAX measure is used to calculate total sales:



```dax

Total Sales =

SUM('Sample - Superstore'\[Sales])

```



Other measures are used to calculate total profit, total orders, and sales growth.



\## Dashboard Preview



The Power BI dashboard provides an interactive view of Superstore sales performance through KPI cards, charts, and slicers.



\## Project Structure



```text

Superstore-Sales-Analysis-Dashboard/

│

├── Dataset/

│   └── Superstore.csv

│

├── Dashboard/

│   └── Task3\_Sales\_Dashboard.pbix

│

├── Presentation/

│   └── Superstore\_Sales\_Analysis\_Dashboard\_Presentation.pptx

│

├── Screenshots/

│   └── Dashboard.png

│

└── README.md

```



\## How to Use



1\. Download or clone this repository.

2\. Open the `Dashboard` folder.

3\. Open `Task3\_Sales\_Dashboard.pbix` using Microsoft Power BI Desktop.

4\. If required, update the dataset file path.

5\. Explore the dashboard using the available slicers and visualizations.



\## Key Learnings



\- Data cleaning and transformation using Power Query.

\- Creating calculated measures using DAX.

\- Designing interactive dashboards in Power BI.

\- Using different charts to represent business data.

\- Analyzing sales trends and profitability.

\- Presenting business insights through data visualization.



\## Conclusion



The Superstore Sales Analysis Dashboard provides an interactive way to explore retail business performance. By combining KPI cards, charts, and slicers, it helps users understand sales trends, profitability, regional performance, and customer segment contributions.



This project demonstrates practical skills in data visualization, business intelligence, and analytical reporting.

=======
# Superstore-Sales-Analysis-Dashboard
Interactive Superstore Sales Analysis Dashboard built using Microsoft Power BI to analyze sales performance, profitability, regional trends, and customer segments through KPIs, charts, and interactive filters. Includes the dashboard, dataset, and PowerPoint presentation.
>>>>>>> 7d2bbe751ab3a1f2ebca62118b490342d17dcfe2
