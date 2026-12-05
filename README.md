# Project Background
Bist Group Supplies, established in 2024, is a global B2B e-commerce company that sells various popular products worldwide via its website and mobile app.
The company has significant amounts of data on its sales, marketing efforts, operational efficiency, and product offerings that have previously been underutilized. This project thoroughly analyzes and synthesizes this data to uncover critical insights that will improve Bist Group’s commercial success.
Insights and recommendations are provided in the following key areas:

-	**Sales Trends Analysis:** Evaluation of historical sales patterns, both globally and by region, focusing on Revenue, Order Volume, and Average Order Value (AOV).
-	**Product-Level Performance:** An analysis of Bist Group’s various product lines, understanding their impact on sales and returns.
-	**Profit Margin:** An analysis of the cost of acquiring products and sales.
-	**Campaign Spend Success:** An assessment of marketing efforts on sales, orders, and the company’s ability to achieve its sales targets.
-	**Regional Comparisons:** An evaluation of share of revenue by region.

You can download an interactive Power BI dashboard [**here.**](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Power%20BI%20Report/bist_group_supplies.pbix)

The DAX Expressions used in this project can be downloaded [**here.**](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/DAX%20Expressions/DAX%20Expressions%20(Bist%20Group%20Supplies).pdf)

The documentation for transforming the data model is available [**here.**](https://github.com/mrmuuokioko/Bist-Group-Supplies-Data-Model/blob/main/README.md)

You can download the raw dataset [**here.**](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Dataset/bist_group_supplies.xlsx)

# Data Structure and Initial Checks
Bist Group’s data model consists of 12 tables: fact_sales, fact_sales_targets, fact_campaign_spend, fact_promoted_campaign, fact_inventory, fact_order_process, dim_campaign, dim_customer, dim_date, dim_geo, dim_order_flags, dim_product, and security_rls. fact_sales is the main fact table with 200 records.

Below is an entity relationship diagram.

![ERD Diagram](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/ERD%20Diagram/bist_group_supplies_data_model.png)

# Executive Summary
### Overview of Findings
After peaking in April 2025, there has been a rollercoaster in sales performance with significant peaks in December 2025 and July 2026. Significant declines were recorded in September 2025, March 2026, and June 2026. June 2026 is the only month that managed to beat its target, with revenue of $6,132.94 and a target revenue of $6,000.  No sales were made in August 2025. Key performance indicators have shown a year-on-year decline in revenue and average order value (AOV) of -2.47%, while order volume remained at a constant rate of 0.00%. While the revenue generated never fell far from its targets, the following sections will explore additional contributing factors and highlight key areas for improvement.

Below is the overview page from the Power BI dashboard, and more examples are included throughout the report. 

The entire interactive dashboard can be downloaded [**here.**](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Power%20BI%20Report/bist_group_supplies.pbix)

![Dashboard Overview](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Overview_Bist%20Group%20Supplies.png)

### Sales Trends
**The company started with a gradual increase in sales from the initial month of February 2025 to its highest peak of $47,073.49 in revenue in April 2025**. The growth is attributed to the Spring Launch marketing campaign that ran through March 2025. The peak in April is due to the holiday sales.

At the beginning of May 2025, **revenue dropped drastically for two consecutive months, and it slightly recovered in July 2025 with revenue of $22,915.12**. This slight recovery is due to the Summer Sale campaign that ran from 15th June to 15th July. 
No sales were made in August 2025 since the company’s website had gone down. Restructuring of the website and mobile app was ongoing during this period.

With the website and mobile app running, **September 2025 started on a low note, generating the least amount of revenue among the active months of 2025**. The revenue generated was $7,556.28. **Sales increased gradually year-on-year till the end of the year**, with December 2025 generating revenue of $43,332.68. Two marketing campaigns ran through this period in 2025, i.e., Back to School (from 20th August to 10th September) and Black Friday (from 25th to 30th November). No campaign ran during this period in 2026. Therefore, the surge in sales during this period can be attributed to seasonal impact rather than effective marketing.

**January 2026 marked a slow start with a revenue of $17,664.33**. The New Year Clearance campaign was running during this period.
The month of February peaked on a year-on-year basis. 2026 generated a revenue of $36,068.44 which is an increase from $30,035.25 in 2025. No marketing campaign ran in either year during this period, making it a good month for the business.
**Sales dropped drastically in March 2026 to a low of $6,742.06**. The Spring Launch 2026 campaign ran from the first day of the month to the last, making it a poor-performing marketing campaign. This is the last campaign in the data model. The subsequent sales were generated organically.

**Sales increased consecutively in April and May and later dropped in June by 52% to $6,132.94**. June performed poorly on a year-on-year basis. No marketing campaigns ran during this month in both years. This is a poor-performing month for the business.
July 2026 recorded an increase in sales, generating revenue of $44,633.84, **which is a 49% increase from the previous year**. Sales then dropped by 51% in August 2026 to $21,200.92 and continued to increase in the following months.

Below is an illustration of revenue performance on a year-on-year basis.

![Revenue YoY](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Revenue%20YoY.png)

### Product-Level Performance
**Electronics account for the majority share of sales at 24.89%**, with revenue of $130,897.58. Order volume is also the highest in both years, at 18 and 19, respectively.  In terms of average order value (AOV), electronics are second to apparel with an AOV of $3,537.77.

**Beauty products are high in demand**, with an order volume of 28. They contributed a low share of revenue (14.22%) and an AOV of $2,670.28, the lowest among product categories.

**Sports products have the least number of orders at 22, producing a percentage share of revenue of 14.67%**. The average order value (AOV) is decent at $3,507.70, making it the third-highest.

Below is the products insights page from the Power BI dashboard.

![Products](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Products_Bist%20Group%20Supplies.png)

### Profits
**The company experienced losses during the months of August 2025, November 2025, and March 2026**.
The loss in August 2025 of -$4,934.90 is as a result of the company not making any sales in this period, while there is an active campaign running.

**November 2025 recorded a loss of -$2,252.86**, attributed to the Black Friday campaign running during that period, which was more costly than the revenue generated.

**March 2026 recorded a loss of -$6,157.24** because the company made less in sales than it spent to run the Spring Launch 2026 campaign.
**The highest profit was recorded in April 2025, amounting to $41,597.16**, followed by July 2026 and December 2025 at $39,650.83 and $38,261.18, respectively. None of these can be directly attributed to marketing campaigns since none were running during these periods.

This is the performance of the company's operating profit on a year-on-year basis.

![Operating Profit](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Operating%20Profit%20YoY.png)

Electronics are the overall greatest contributors of profit at $114,469.98 followed by apparel and home products both at $89,661.12 and $69,571.71 respectively.

Below is the profits page from the Power BI dashboard.

![Profits](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Profits_Bist%20Group%20Supplies.png)


### Campaign Spend
**Spring Launch 2026 performed poorly by contributing to only one order in the whole campaign**. Surprisingly, it is 50% more expensive than the Spring Launch campaign in 2025 and has a higher Click-Through Rate (CTR). The campaign changed its marketing channel from Email to Social. This means that the Social channel attracted more visibility but did not turn leads into sales as Email did.

**Spring Launch campaign was the highest contributor**, with revenue of $38,840.06 and a Click-Through Rate (CTR) of 2.94%.
The campaigns with the highest Click-Through Rate (CTR) and lowest revenue are: Back to School, Black Friday, and Spring Launch 2026.

**Back to School campaign has the highest Click-Through Rate (CTR) of 4.19% and the lowest conversions**, producing a revenue of $3,181.20. It is closely followed by Black Friday with a 4.16% Click-Through Rate (CTR) and revenue of $10,298.68. Spring Launch is third with a CTR of 3.08% and a revenue of $6,742.06.

Black Friday had the highest Cost Per Click (CPC)of $1.84 and Earnings Per Click (EPC) of $0.67, **making it the worst campaign**. The campaigns with a higher CPC than EPC are: Summer Sale at CPC of $0.32 and EPC of $0.25, Back to School at CPC of $0.24 and EPC of $0.08, and Spring Launch 2026 at CPC of $0.23 and EPC of $0.13.

**The campaigns that generated more Earnings Per Click (EPC) than Cost Per Click (CPC) are**: Spring Launch at EPC of $0.86 and CPC of $0.17, and New Year Clearance at EPC of $0.69 and CPC of $0.28.

Below is the marketing insights page from the Power BI dashboard.

![Campaigns](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Marketing_Bist%20Group%20Supplies.png)

### Regional Comparison
**Middle East is the biggest contributor to overall revenue at a 24.71% share**, and an amount of $129,988.83. The region recorded a year-on-year drop of 40% in order volume, -42.87% in revenue, and -4.47% in average order value (AOV).

**Europe made the largest improvement on a year-on-year basis by 0.00% in order volume, 170.37% in revenue, and 170.37% in AOV**. This increase was greatly contributed to by an increase in apparel sales by 100% in order volume, 1,247.43% in revenue, and 573.71% in AOV.

**Latin America improved in sales on a year-on-year basis by 40% in order volume, 70.25% in revenue, and 21.61% in AOV**. This is attributed to an increase in the purchase of home and industrial products. Both categories increased by 33.33% and 50% in order volume, 255.97% and 188.36% in revenue, and 166.98% and 92.24% in AOV.

**Asia Pacific recorded the most significant drop in sales on a year-on-year basis**. Sales dropped by 0.00% in order volume, -42.61% in revenue, and -42.61% in AOV. This was largely driven by a drop in home products: -50% in order volume, -96.16% in revenue, and -92.32% in AOV.

![Regions](https://github.com/mrmuuokioko/Bist-Group-Supplies/blob/main/Report%20Pages/Region_Bist%20Group%20Supplies.png)


### Recommendations
With Spring Launch 2026 contributing to the company making a loss while its counterpart in 2025 led to profits;  **change the marketing channel in Spring Launch 2026 from Social to Email to match the Spring Launch campaign**.

For the marketing campaigns that use the Social channel; **ensure that the link goes directly to the exact products you described rather than the company’s homepage**. Make sure you state who the product is not for. Honest reviews send fewer, better buyers.

With only two marketing campaigns having more Earnings Per Click (EPC) than Cost Per Click (CPC), i.e., Spring Launch and New Year Clearance; **drop or restructure all marketing campaigns that have a higher CPC than EPC**.

For the marketing campaigns that have a high Click-Through Rate and low sales; **restructure the campaign to make sure that the products you are marketing align with the readers’ needs**.

**Run campaigns in April, May, July, and December**. These are the best-performing months on a year-on-year basis without the help of marketing campaigns.


