# Porter Delivery Time Analysis using Excel

## About the Project

This project was done as part of the Jobaaj Placement Assistance Program (case study DACS09). Porter is a food delivery company that has been growing fast, but customer satisfaction related to delivery time has started going down in some markets. In this project I worked as a data analyst to find out what affects delivery time and what Porter can do to improve it.

I did the complete project in Microsoft Excel, starting from importing the raw data, cleaning it, answering the business questions and finally building a dashboard.

## Problem Statement

The main goal was to analyse the factors that affect delivery time and find areas where Porter can improve to keep customers happy. For this I had to look at:

* How orders are spread across markets, hours and days
* Which stores, categories and order protocols are slow
* How the number of delivery partners affects delivery time
* What drives the order value

## Project Requirements

The case study asked for the following:

* Clean the data by handling missing values
* Convert the date columns into proper date and time format
* Simplify the store category column as it has too many values
* Create new columns like delivery duration, hour of the day and day of the week
* Answer 10 basic level and 10 medium level business questions
* Share insights and recommendations for the stakeholders

## Dataset

* Source: Porter Delivery Time Estimation dataset on Kaggle (https://www.kaggle.com/datasets/ranitsarkar01/porter-delivery-time-estimation)
* Time period: January to February 2015
* Size: 197,421 orders and 14 columns
* Main columns: market_id, created_at, actual_delivery_time, store_id, store_primary_category, order_protocol, total_items, subtotal, num_distinct_items, min_item_price, max_item_price, total_onshift_partners, total_busy_partners, total_outstanding_orders

## Tools and Technologies Used

* Microsoft Excel
* Power Query for importing the CSV file
* Excel Tables and structured references
* Formulas like COUNTIFS, AVERAGEIFS, INDEX and MATCH, XLOOKUP, FILTER, MINIFS, MAXIFS, LARGE and SMALL
* Statistical functions like CORREL, SLOPE, INTERCEPT, RSQ, STDEV, MEDIAN and QUARTILE
* Pivot Tables
* Excel Charts and a Dashboard

## Process I Followed

### 1. Importing the Data
I loaded the CSV file using Power Query. While importing, I trimmed extra spaces, fixed the text in the category column and removed 7 orders which had no delivery time, because delivery duration cannot be calculated for them.

### 2. Data Cleaning
I tried to keep the cleaning light so that no real information is lost.

* Duplicates: I checked the raw data and found no exact duplicate rows, so nothing was removed. I found 134 orders which were the same in everything except the partner columns. These are only 0.07% of the data, so I kept them.
* Missing market_id (987 rows): filled with the most common market (mode).
* Missing order_protocol (995 rows): filled with the mode.
* Missing store category (4,760 rows): filled with "Unknown".
* Missing partner columns (16,262 rows): filled with the rounded average and marked in a new column called partners_imputed, so these rows can be checked separately.
* Negative values in partner counts and minimum price (around 100 rows): changed to 0 because counts and prices cannot be negative.
* Minimum and maximum price swapped (800 rows): I used the absolute difference for price range so it is never negative.
* Very long deliveries: 35 orders took more than 300 minutes, and one of them showed 98 days. These are clearly data errors, so I marked them in a column called extreme_delivery and did not use them in delivery time averages. I did not delete them.
* Outliers: I used the IQR method and found 6,244 slow deliveries. I marked them but kept them, as they are real orders.
* Store categories: there were 74 categories and many of them had very few orders, so categories with less than 200 orders were grouped as "OtherCategories" in a new column.

### 3. New Columns Created
Delivery duration in minutes, order hour, day of the week, price range, above average order flag, busy to on shift partner ratio, outstanding orders per partner, extreme delivery flag and category group.

### 4. Analysis
I answered 20 business questions in two sheets.

Basic level questions:
1. Order volume across markets
2. Average delivery time by store category
3. Peak hours for orders
4. Busiest days of the week
5. Relation between number of items and order value
6. Distribution of delivery times and outliers
7. Percentage of orders delivered within 30 minutes
8. Order volume compared with busy partners
9. Effect of the day of the week on delivery time
10. Top 5 stores with the longest delivery time

Medium level questions:
1. Delivery time for each order protocol
2. Average order value by market
3. On shift partners and delivery time during peak hours
4. Effect of total items and distinct items on delivery time using regression
5. Delivery time trend through the week
6. Item price range compared with order value
7. Store category and the chance of an order being above average value
8. Variation in delivery time within markets and categories
9. Busy and on shift partner ratio compared with delivery time in each market
10. First time and repeat orders (the dataset has no customer ID, so I used the first order of each store as a proxy and mentioned this limitation)

### 5. Dashboard
Finally I made a dashboard with KPI cards, six charts, a table of the slowest stores and my key findings.

![Porter Dashboard](images/dashboard.png)

## Key Insights

* Total orders: 197,421. Average delivery time is 47.6 minutes and the median is 44.3 minutes.
* Market 2 and Market 4 together get more than half of all the orders. Market 6 has the least orders.
* Almost 47% of all orders come between hour 1 and hour 3. The time in the data is probably in UTC, so this looks like the dinner rush.
* Only 13.2% of orders are delivered within 30 minutes. About half are delivered within 45 minutes and 80% within one hour.
* Monday (51.4 min) is the slowest day and Wednesday (44.1 min) is the fastest. Weekends are about 2.5 minutes slower than weekdays.
* Market 1 is the slowest market (51.3 min) and also the least consistent.
* Protocol 6 is the slowest order protocol at around 60 minutes. Protocol 5 is the fastest among the main protocols.
* Caribbean and Brazilian food take the longest to deliver (around 56 min), while fast food is the quickest (around 44 min).
* During peak hours the number of partners on shift does not really change delivery time (correlation of about 0.06). What matters more is how many orders each partner has to handle (correlation of about 0.39).
* Orders with more different dishes take slightly longer, but order size explains only about 2% of delivery time.
* Each extra item adds around $3.80 to the order value. Burmese, Italian and Steak orders are most often above average value, while convenience store and fast food orders rarely are.

## Recommendations

1. Add more delivery partners between hour 1 and hour 3, as almost half of the orders come in this time.
2. Instead of only increasing the number of partners, balance the number of orders given to each partner, as workload per partner affects delivery time the most.
3. Plan extra staff on Mondays and Saturdays, which are the slowest days.
4. Look into Market 1 to understand why it is slower and less consistent than the other markets.
5. Review Protocol 6 and see if those orders can be moved to faster protocols like Protocol 5.
6. Talk with the slowest stores and slow categories like Caribbean and Brazilian about their preparation time.
7. Avoid promising 30 minute delivery, as only 13% of orders meet it today. Showing a realistic estimate of around 45 minutes would set better customer expectations.
8. Run offers on quieter days like Tuesday and Wednesday, and use combo offers in low value categories to increase the order size.
9. Improve data collection by adding a customer ID, fixing wrong delivery time entries and recording partner details properly, especially in Market 6 where most partner data was missing.

## Files in this Repository

* Porter_Delivery_Analysis.xlsx: the complete Excel workbook with raw data, cleaned data, analysis sheets and dashboard
* images/dashboard.png: screenshot of the dashboard
* README.md: project explanation

## What I Learned

This project helped me practise the complete analysis process in Excel. I learned how to clean a large dataset without losing useful data, how to handle missing values and outliers in a sensible way, and how to use formulas like AVERAGEIFS and FILTER to answer business questions. I also learned that a few wrong values can change the results a lot, so checking the data carefully is very important before sharing any insight.

## Author

**Manisha Mali**

LinkedIn: https://www.linkedin.com/in/manisha-mali-970b44129/

Thank you for reading. Feel free to connect with me on LinkedIn for any feedback or questions about this project.
