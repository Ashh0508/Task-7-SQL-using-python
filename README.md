# 🗄️ Sales Summary Using SQLite & Python

## 🎯 Objectives

* Create a SQLite database using Python
* Store sales transaction data in a relational table
* Execute SQL queries from Python
* Analyze product-wise sales performance
* Visualize revenue using a bar chart
* Gain hands-on experience with SQL and Python integration

---

## 🛠️ Tools & Technologies

* Python
* SQLite3
* Pandas
* Matplotlib
* Google Colab / Jupyter Notebook

---

## 📂 Dataset Information

A custom SQLite database (`sales_data.db`) was created with a single **Sales** table containing sample sales transactions.

### Table Structure

* Order ID
* Product
* Quantity
* Price
* Order Date

---

## 🔍 SQL Operations Performed

* CREATE TABLE
* INSERT INTO
* SELECT
* GROUP BY
* SUM()
* COUNT()
* ORDER BY

---

## 📊 Analysis Performed

### Product-wise Sales Summary

Calculated:

* Total Quantity Sold
* Total Revenue Generated

for each product using SQL aggregation.

### Overall Sales Summary

Computed:

* Total Orders
* Total Quantity Sold
* Total Revenue

to provide a high-level business overview.

### Monthly Revenue Analysis

Grouped sales data by month to understand revenue trends over time.

### Data Visualization

Created a bar chart using Matplotlib to compare product-wise revenue.

---

## 📈 Key Findings

* Laptops generated the highest overall revenue.
* Mouse recorded the highest quantity sold.
* Revenue varied across products, highlighting differences in sales performance.
* Monthly revenue analysis revealed changing sales patterns over time.
* SQL aggregation enabled quick and efficient business reporting.

---

## 💡 Business Recommendations

* Increase inventory for high-performing products.
* Promote lower-performing products through targeted marketing campaigns.
* Monitor monthly sales trends for improved forecasting.
* Use product-level revenue analysis to optimize pricing strategies.

---

## ⚠️ Challenges Faced

* Created a SQLite database from scratch using Python.
* Verified database connection before executing SQL queries.
* Ensured SQL queries returned meaningful aggregated results.
* Integrated SQL output with Pandas for further analysis and visualization.

---

## 📂 Repository Structure

```text
SQLite-Sales-Summary
│
├── Task7_SQLite_Sales_Summary.ipynb
├── Task7_Report.pdf
└── README.md
```

---

## 📚 Skills Demonstrated

* SQLite Database Creation
* SQL in Python
* Database Connectivity
* SQL Aggregations
* Pandas Data Analysis
* Data Visualization
* Business Insight Generation
