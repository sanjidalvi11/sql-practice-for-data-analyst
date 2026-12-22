# 📊 SQL Data Analysis Project

## 📌 Project Overview

This project focuses on using SQL to extract, analyze, and interpret data from a relational database. It is designed for Data Analytics / Data Analyst fresher-level portfolio projects and demonstrates practical SQL skills applied to real-world business questions.

## 🛠️ Tools & Technologies

- Database: MySQL
- Language: SQL
- Tool: MySQL Workbench
- Datasets: Maven Movies (DVD rental) and Hospital sample datasets

## 📂 Project Structure

All files are in the root of this repository:

```text
sql-practice-for-data-analyst/
├── create_mavenmovies.sql
├── Maven Movies SQL Analysis Queries.sql
├── SQL Analysis - Maven Movies Dataset.md
├── create_hospital_db.sql
├── hospital_analytics_questions.sql
├── Hospital Dataset Analysis.sql
├── Maven Hospital Analysis.md
└── README.md
```

## 🎯 Project Objectives

- Practice basic to advanced SQL concepts
- Perform data analysis to answer business-related questions
- Build a strong SQL portfolio project for job applications

## 🧠 SQL Concepts Covered

- SELECT, WHERE
- ORDER BY, GROUP BY
- HAVING clause
- JOINs (INNER, LEFT, RIGHT)
- Aggregate Functions (COUNT, SUM, AVG)
- Subqueries
- Aliases

## 📊 Business Questions Solved

- How many inventory items are available in each store?
- Who are the top customers based on total rentals?
- Which film categories generate the most rentals?
- How many total rentals occurred each year?

## 🧪 Sample SQL Query

```sql
SELECT c.customer_id, CONCAT(c.first_name, ' ', c.last_name) AS customer_name, COUNT(r.rental_id) AS total_rentals FROM customer c JOIN rental r ON c.customer_id = r.customer_id GROUP BY c.customer_id, customer_name ORDER BY total_rentals DESC;
```

## 📈 Key Insights

- Identified high-value customers based on rental frequency
- Analyzed inventory distribution across stores
- Evaluated customer behavior and rental trends over time

## 🚀 How to Run the Project

1. Open MySQL Workbench
2. Run `create_mavenmovies.sql` to create the Maven Movies database, and/or `create_hospital_db.sql` to create the Hospital database
3. Run the analysis queries in the files listed under Project Structure above (for example `hospital_analytics_questions.sql`)
4. Review and analyze the query results

## 👤 Author

- Name: Sanjid Alvi
- Role: Aspiring Data Analyst
- Skills: SQL, Excel, Power BI, Python

## ⭐ Note

This project is created for learning and portfolio purposes.
