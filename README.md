# Sales & Customer Analytics Dashboard – Power BI

## Project Overview

Developed an interactive **Power BI Dashboard** connected to the Gold layer of my **MySQL Data Warehouse** to analyze sales performance, customer behavior, and product insights.

Built a unified dashboard featuring **45+ DAX measures, Star Schema data modeling, interactive bookmarks, custom tooltips, and dynamic KPIs** to support business analysis and data-driven decision-making.

## Dashboard Architecture

**MySQL Gold Layer → Power BI Star Schema → Interactive Dashboard**

- **Data Source:** Connected MySQL Gold layer fact and dimension tables.
- **Data Modeling:** Implemented a Star Schema with sales, customer, product, and date tables.
- **Data Analysis:** Created 45+ DAX measures for KPIs, percentages, growth calculations, and dynamic filtering.
- **Visualization:** Designed interactive Sales, Customer, and Product dashboards.

## Dashboard Analytics

**1. Sales Analysis**

- Analyzed total revenue, orders, and average order value (AOV).
- Evaluated monthly sales trends and category-wise revenue contribution.
- Identified top-performing products and product lines.

**2. Customer Analysis**

- Analyzed total customers and new customer acquisition.
- Explored customer demographics by country, gender, and marital status.
- Evaluated monthly customer acquisition trends.

**3. Product Analysis**

- Analyzed product counts and average product costs.
- Evaluated product categories, product lines, and maintenance distribution.

## Interactive Features

- **Bookmarks & Selection Pane:** Switch between Sales, Customer, and Product views, including Chart and Table layouts.
- **Dynamic DAX Measures:** Created filter-responsive KPIs and dynamic titles using `SELECTEDVALUE()`.
- **Custom Tooltips:** Designed report-page tooltips with dynamic metrics and SVG-based country flags.
- **User Interactions:** Implemented slicers, visual filtering, and one-click filter reset controls.

## Technologies & Tools

| **Technology**   | **Purpose**                             |
| ---------------- | --------------------------------------- |
| Power BI Desktop | Data modeling and dashboard development |
| DAX              | KPI calculations and dynamic measures   |
| MySQL            | Gold layer data source                  |
| Git & GitHub     | Version control and project hosting     |

## Key Outcomes

- Developed a unified Sales, Customer, and Product analytics dashboard.
- Implemented a Star Schema data model with 45+ DAX measures.
- Created interactive visualizations with dynamic KPIs and custom tooltips.
- Connected Power BI with the MySQL Data Warehouse for business-ready reporting.

## Repository Structure

```text
Sales-And-Customer-Dashboard-Power-BI/
├── 1.projects files/
│   └── Sales_Analytics_Dashboard.pbix
├── 2. Projects_Files_Pdf/
│   └── Sales_Analytics_Dashboard.pdf
├── 3.P.N.G.Files/
│   ├── 01_Sales_Overview.png
│   ├── 02_Sales_Table_View.png
│   ├── 03_Customer_Overview.png
│   ├── 04_Customer_Table_View.png
│   ├── 05_Product_Overview.png
│   ├── 06_Product_Table_View.png
│   └── 07.Data_Modeling.png
├── 4.Vidoes/
│   ├── 01.Full Dashboard Walkthrough.mp4
│   ├── 02.Sales Analytics.mp4
│   ├── 03.Customer Analytics.mp4
│   └── 04. Product Analytics.mp4
├── LICENSE
└── README.md
```

## Author

**Prithivi Raja**

GitHub: [@PrithiviRaja2003](https://github.com/PrithiviRaja2003)

LinkedIn: [Prithivi Raja](https://linkedin.com/in/prithiviraja234)

**Upstream Warehouse Project:** [SQL Data Warehouse](https://github.com/PrithiviRaja2003/sql-data-warehouse)
