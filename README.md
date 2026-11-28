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

# Executive Summary
### Overview of Findings
After peaking in April 2025, there has been a rollercoaster in sales performance with significant peaks in December 2025 and July 2026. Significant declines were recorded in September 2025, March 2026, and June 2026. June 2026 is the only month that managed to beat its target, with revenue of $6,132.94 and a target revenue of $6,000.  No sales were made in August 2025. Key performance indicators have shown a year-on-year decline in revenue and average order value (AOV) of -2.47%, while order volume remained at a constant rate of 0.00%. While the revenue generated never fell far from its targets, the following sections will explore additional contributing factors and highlight key areas for improvement.

Below is the overview page from the Power BI dashboard, and more examples are included throughout the report. 
The entire interactive dashboard can be downloaded [here.](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Power%20BI%20Report/bist_group_supplies.pbix)

![Dashboard Overview](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Overview_Bist%20Group%20Supplies.png)
