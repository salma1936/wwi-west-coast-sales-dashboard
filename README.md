# wwi-west-coast-sales-dashboard
West Coast Sales Performance Dashboard (Power BI)

An interactive, multi-page Power BI report analyzing 2013–2016 sales performance for the West Coast US region, built on a cleaned, Wide World Importers–style data warehouse. The report combines KPI tracking, product and customer analytics, and geographic sales visualization across four dashboard pages.

📊 Dashboard Pages
Page	Focus	Key Visuals
Sales Dashboard	High-level sales KPIs and trends	Line/clustered column combo chart, donut charts, area chart, KPI cards, slicers
Sales Cont. Dashboard	Deeper sales breakdowns	Decomposition tree, treemap, KPI cards, slicers
Product Dashboard	Product and inventory performance	Top 10 Items by Profit (bar chart), scatter chart, map, pivot table, KPI cards
Region Dashboard	Geographic sales & profitability	Revenue & profit margin by city/state (scatter chart), clustered bar chart, map, KPI cards

Each page includes a consistent slicer panel (5 slicers) for filtering, plus navigation buttons between pages.

🗄️ Data Model

The report is built on a star-schema data model with the following tables:

Sales_fact — the central fact table of sales transactions
Customer_dim — customer dimension
Date_dim — calendar/date dimension
City_dim — geography dimension (includes a binary WKB geography column that must be parsed/extracted before it can drive the map visuals)
Stock_dim — product/stock dimension

Relationships include an active link from Sales_fact[Invoice Date] to Date_dim, with a second, inactive relationship on [Delivery Date] for delivery-based time analysis via USERELATIONSHIP. DAX measures are centralized in a dedicated measures table for maintainability.

🛠️ Tools & Skills Used
Power BI Desktop — data modeling, DAX measures, report design
Power Query — data cleaning and shaping
Python/Jupyter — upstream data profiling and cleaning of the source CSVs (documented separately in the project notebook)
