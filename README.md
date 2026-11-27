# retail-store-sales-ssmssql-analysis

## Project Overview
End-to-end relational Database analysis of a retail store dataset using **Microsoft SQL Server Management Studio (SSMS)**.The Project explores Customers Loyalty program Performance, Regional sales Trends, and Product Category Revenue Across 3 relationsl tables
(' Customers ',' Orders ',and ' Products') to answers 20 core business questions.

## Database Schema & Relationship
The Database is Structured into three normalize tables with Primary Key And Foreign Key Constrints:

**customers** (customer_id PK, Gender, age, city, signup_date, loyalty_member)

**Orders** (order_id PK, customer_id FK, product_id FK, Order_date, Quantity, payment_method)

**Products** (product_id PK, product_name, category,price )

## Business Questions Answerd (20 Queries)
1. Total Count Of Customers, Orders, And Products in the dataset.
2. customer Distribution across cities.
3. customers count split by gender.
4. comparison of loyalty_members V/s Non-Loyalty_members.
5. Average, minimum, maximum Price by Category
6. Top 5 Most expensive Products.
7. Order Volume by PaymentMethod.
8. Total Revenue Generate per product category.
9. total Quantity Sold per product.
10. Top 5 Highest-revenue Cities.
11. Yearly Revenue By Orders.
12. Repeat Customers With More Than 3 Orders.
13. Top 10 Highest Spending Customers.
14. Total Revenue And Average Order Value : Loyalty V/s. Non_loyalty.
15. Total  Revenue breakdown across customer's Age Group (18-25,26-35,35-50,50+).
16. Customers Who have Never Placed Orders.
17. Total Revenue by gender across across each product Category.
18. High-performing product Category exceeding 10000 in Total revenue.
19. Order_size_distribution by  (Small, Medium,Large).
20. Top 5 Cities ranked by Average Order Value.
-----
## Key Business Insights
**Database Scale:** Analyzed [Total Customers] customers,[Total Orders] orders,[Total Products] products

**Top Revenue Category:** [Home category] generated the highest revenue at [473002.14]

**Loyalty Program Performance:** Loyalty members generated the highest Revenue At 797019.72 with AOV of 418

**Customer Demographics:** The Customers(26-35) Age-Group Generated Highest Revenue 

**Order & Payment Method:** Large Order Classification Generated More Revenue With payment Method Cash

-----

## Sql Skills 

* **Joins:**  inner join (Combining 2 and 3 Tables) Left Join With Is Null(Identifying Zeo Customers).
* **Aggregations & Filtering :** Group by, Having, Sum() ,Min() ,Max() ,Average() ,count() ,Distinct Count , And  Round()
* **Conditional Logic:** Case When For Age Brackets And Order Size categorization.
* **Date Function & Sorting:** Year(),Top N, And Order By
-------

## Repository Files

* 'Retail_sales_analysis.sql' - Complete ,commented ssms Script Containing all 20 Queries.

* 'README.md'-Project Documentation, Schema overview, Key Findings [Databse ERD](erd_Diagram.png)
