# E-Commerce Sales Analysis Using SQL

## Overview

This project analyzes an e-commerce dataset using MySQL to extract
useful business insights related to customers, products, orders,
sales and revenue.

The project demonstrates practical SQL skills including database
design, data querying, joins, aggregate functions, subqueries and
window functions.

## Technologies Used

- MySQL
- MySQL Workbench
- SQL
- Git & GitHub

## Database Structure

The database contains four tables:

### Customers
Stores customer information such as name, email, city and signup date.

### Products
Contains product information including product name, category and price.

### Orders
Stores customer orders, order dates, status and total order amount.

### Order Items
Connects orders with products and stores the quantity purchased.

## SQL Concepts Demonstrated

- CREATE DATABASE
- CREATE TABLE
- Primary Keys
- Foreign Keys
- INSERT
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- INNER JOIN
- LEFT JOIN
- Aggregate Functions
- Subqueries
- CASE Statements
- Window Functions
- RANK()
- DENSE_RANK()
- SUM() OVER()
- PARTITION BY

## Business Questions Answered

The analysis answers questions such as:

1. What is the total sales revenue?
2. What is the average order value?
3. Who are the highest spending customers?
4. Which products sell the most?
5. Which products generate the highest revenue?
6. Which product category generates the most revenue?
7. What are the monthly sales trends?
8. Which cities generate the highest sales?
9. Which customers have placed multiple orders?
10. Which customers spend above the average?
11. How can customers be segmented based on spending?
12. What is the running total of sales?

## Project Structure

```text
Ecommerce-Sales-Analysis-SQL/
│
├── README.md
├── database.sql
├── sample_data.sql
└── analysis_queries.sql
