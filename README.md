# Olist E-Commerce Sales & Delivery Performance (Power BI)

Sales and delivery dashboard built in Power BI on the public Olist Brazilian e-commerce dataset (September 2016 - August 2018): revenue trend, product categories, customer geography, review scores and delivery performance on one page.

## Tools
- Power BI, Power Query, DAX, star-schema data modeling

## Data model
Star schema with `olist_orders_dataset` as the fact table and six dimension tables around it: customers, order items, order payments, order reviews, products and sellers. Orders link to customers, payments and reviews; order items link to products and sellers.

DAX measures: Total Revenue, Total Order, AOV Order Revenue, AOV Delivery Days, AOV Review Score, Late %, Product Revenue.

## Dashboard highlights
- Total revenue: 16.01M | Orders: 99K | Average order value: 160.99 | Average delivery: 12.50 days | Average review score: 4 | Late: 8.11%
- Views: monthly revenue trend (Sep 2016 - Aug 2018), order count by review score, orders by customer state, product revenue by category, and a state table with average delivery days and order counts
- 2016 / 2017 / 2018 slicers filter the whole page

## Key findings
- Revenue builds steadily through 2017, peaks at 1.19M in November 2017, and then holds around 1.0M - 1.2M a month through 2018.
- 8.11% of orders are late, and delivery speed varies widely by state: 8.70 days in SP against 23.73 days in PA. SP alone carries 41,748 of the 99,441 orders.
- Health & beauty (1.28M) and watches & gifts (1.21M) are the top two categories by product revenue; bed & bath table follows at 1.04M.
- 5-star reviews dominate at 57K, with 11K one-star reviews behind them.

## Screenshots
![Dashboard](images/dashboard.png)
![Star-schema model](images/model.png)

## Note
The data is the public Olist Brazilian e-commerce dataset, used here as a practice dataset. It is not a client store.
