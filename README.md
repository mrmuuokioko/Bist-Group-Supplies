# Project Background
Bist Group Supplies, established in 2024, is a global B2B e-commerce company that sells various popular products worldwide via its website and mobile app.
The company has significant amounts of data on its sales, marketing efforts, operational efficiency, and product offerings that have previously been underutilized. This project thoroughly analyzes and synthesizes this data to uncover critical insights that will improve Bist Group’s commercial success.
Insights and recommendations are provided in the following key areas:

-	**Sales Trends Analysis:** Evaluation of historical sales patterns, both globally and by region, focusing on Revenue, Order Volume, and Average Order Value (AOV).
-	**Product-Level Performance:** An analysis of Bist Group’s various product lines, understanding their impact on sales and returns.
-	**Profit Margin:** An analysis of the cost of acquiring products and sales.
-	**Campaign Spend Success:** An assessment of marketing efforts on sales, orders, and the company’s ability to achieve its sales targets.
-	**Regional Comparisons:** An evaluation of share of revenue by region.

You can download an interactive Power BI dashboard here.

The documentation for fine-tuning the data model is available here.

# Data Structure and Initial Checks
Bist Group’s data model consists of 12 tables: fact_sales, fact_sales_targets, fact_campaign_spend, fact_promoted_campaign, fact_inventory, fact_order_process, dim_campaign, dim_customer, dim_date, dim_geo, dim_order_flags, dim_product, and security_rls. fact_sales is the main fact table with 200 records.

Below is an entity relationship diagram.

![ERD Diagram](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/ERD%20Diagram/bist_group_supplies_data_model.png)

