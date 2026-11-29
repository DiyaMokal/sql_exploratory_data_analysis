
# Exploratory Data Analysis (EDA) – SQL Project

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the sales dataset used in the SQL Data Warehouse Project.

The objective is to explore, understand, and analyze the underlying data using SQL queries to uncover meaningful patterns, trends, business metrics, and insights.

Through systematic data exploration and analytical techniques, this project examines customer behavior, product performance, sales distribution, and business trends to support data-driven decision-making.

---

## 📊 EDA Workflow

The following diagram illustrates the six major activities performed during Exploratory Data Analysis.

![Exploratory Data Analysis Workflow](docs/eda_overview.png)

---

## 🎯 Project Objectives

- Explore the database structure and understand the available datasets.
- Identify dimensions and their unique values.
- Analyze date ranges and temporal patterns.
- Calculate important business metrics and key performance indicators (KPIs).
- Understand the distribution and magnitude of business metrics.
- Identify top-performing and lowest-performing customers and products.
- Extract meaningful insights from the sales data using SQL.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| SQL Server | Data exploration and analysis |
| SQL | Analytical queries and data aggregation |
| SQL Server Management Studio (SSMS) | Query execution and database management |
| Git & GitHub | Version control and project documentation |

---

## 📊 Exploratory Data Analysis (EDA)

The analysis is divided into six major areas:

### 1. Database Exploration
- Explore the database and identify available tables.
- Understand the database structure.
- Examine table schemas, columns, and data types.
- Identify relationships between different tables.

### 2. Dimensions Exploration
- Explore categorical dimensions such as customers and products.
- Identify unique values and distinct categories.
- Understand the distribution of customers and products.
- Examine the relationships between different dimensions.

### 3. Date Exploration
- Identify the earliest and latest dates in the dataset.
- Understand the time range covered by the sales data.
- Analyze sales activities across different time periods.
- Explore yearly and monthly sales patterns.

### 4. Measures Exploration
- Calculate important business metrics.
- Analyze total sales, revenue, quantity, and customer counts.
- Calculate average selling prices and other key indicators.
- Understand the overall business performance through numerical measures.

### 5. Magnitude Analysis
- Evaluate the magnitude of different business metrics.
- Analyze sales and revenue distribution across categories.
- Understand customer and product contributions.
- Compare business performance across different dimensions.

### 6. Ranking Analysis
- Identify top-performing products and customers.
- Determine the lowest-performing products and customers.
- Rank entities based on sales, revenue, and other business metrics.
- Use SQL ranking functions to generate business insights.

---

## 🔍 Key SQL Concepts Used

- Database and table exploration
- Aggregate functions (SUM, AVG, COUNT, MIN, MAX)
- GROUP BY and ORDER BY
- DISTINCT and filtering conditions
- Date functions and date aggregation
- Joins and subqueries
- Common Table Expressions (CTEs)
- Window functions (RANK, DENSE_RANK, ROW_NUMBER)
- CASE statements
- Data segmentation and ranking

---

## 📈 Business Insights

The analysis aims to answer important business questions, including:

- What is the overall sales performance?
- Which products generate the highest revenue?
- Who are the top customers based on purchasing activity?
- What is the distribution of sales across different product categories?
- Which time periods show higher sales activity?
- Which products and customers contribute the most to overall revenue?
- What are the lowest-performing products and customer segments?

---

## 📁 Repository Structure

```text
sql-data-analytics-project/
│
├── datasets/                # Sales dataset
│
├── scripts/
│   ├── database_exploration.sql
│   ├── dimensions_exploration.sql
│   ├── date_exploration.sql
│   ├── measures_exploration.sql
│   ├── magnitude_analysis.sql
│   └── ranking_analysis.sql
│
├── README.md                # Project documentation
└── LICENSE                  # Project license
```

---

## 🚀 Key Learning Outcomes

Through this project, I gained practical experience in:

- Performing Exploratory Data Analysis using SQL.
- Understanding database structures and relationships.
- Exploring dimensions, dates, and numerical measures.
- Calculating business metrics and KPIs.
- Applying aggregate functions and window functions.
- Analyzing customer and product performance.
- Converting raw sales data into meaningful business insights.

---

## 🔮 Future Enhancements

- Develop interactive dashboards using Power BI.
- Perform deeper customer segmentation.
- Analyze seasonal sales patterns.
- Extend the analysis with Python and visualization libraries.
- Build predictive models for sales forecasting.

---

## 🔗 Related Project

This project builds upon the data warehouse developed in my previous project, where sales data from ERP and CRM source systems was integrated, cleaned, and transformed into a structured analytical data model using SQL Server.

The data warehouse serves as the foundation for the exploratory analysis performed in this project.

- **Previous Project:** [SQL Data Warehouse Project](https://github.com/DiyaMokal/sql-datawarehouse-project)

---

## 👩‍💻 About Me

**Diya Santosh Mokal**

Aspiring Data Engineer | SQL | Python | Data Analytics | Generative AI

I am passionate about data engineering, data analytics, and building data-driven solutions. I enjoy exploring datasets, developing analytical solutions, and transforming raw data into meaningful insights.
