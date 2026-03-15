# Exploring Customer Orders with SQL Aggregation and Joins

## Overview
This project analyzes customer purchasing behavior using SQL queries executed through Python with an in-memory SQLite database.  
The dataset used is the **Northwind dataset**, a well-known relational dataset commonly used for learning SQL concepts.

The goal of this assignment is to practice:
- SQL aggregation functions
- Filtering using `WHERE` and `HAVING`
- Table joins (`INNER JOIN` and `LEFT JOIN`)
- Query execution using Python and pandas

---

## Dataset

Two CSV datasets from the Northwind database were used.

| Table | Description |
|------|-------------|
| customers | Contains customer information such as `CustomerID`, `CompanyName`, and `Country` |
| orders | Contains order information including `OrderID`, `CustomerID`, and `Freight` |

### Public CSV Sources

Customers dataset:  
https://raw.githubusercontent.com/graphql-compose/graphql-compose-examples/master/examples/northwind/data/csv/customers.csv

Orders dataset:  
https://raw.githubusercontent.com/graphql-compose/graphql-compose-examples/master/examples/northwind/data/csv/orders.csv

---

## Technologies Used

- Python
- pandas
- SQLite (`sqlite3`)
- SQL
- Jupyter Notebook

---

## Project Workflow

1. Load CSV datasets using pandas
2. Create an in-memory SQLite database
3. Store the datasets as SQL tables
4. Execute SQL queries using `pd.read_sql_query()`
5. Analyze results using aggregation and joins

---

## Tasks Completed

### Task 1 — Aggregation and Grouping

Using the **orders** table, SQL queries were written to calculate:

- Total number of orders per customer (`order_count`)
- Total freight per customer (`total_freight`)
- Average freight per order (`avg_freight`)

The results were grouped by `CustomerID` and sorted by `total_freight` in descending order.

---

### Task 2 — WHERE vs HAVING

Two SQL queries were written to demonstrate the difference between filtering **before** and **after** aggregation.

**Query A**
- Uses `WHERE`
- Filters rows where `Freight > 50`
- Then groups by `CustomerID`

**Query B**
- Uses `HAVING`
- Groups all orders first
- Filters customers whose `total_freight > 500`

This demonstrates how `WHERE` filters individual rows while `HAVING` filters aggregated groups.

---

### Task 3 — JOIN and Aggregation

Two join queries were implemented:

**INNER JOIN**
- Returns only customers who have placed at least one order.

**LEFT JOIN**
- Returns all customers from the customers table.
- Customers without orders appear with `NULL` or `0` freight values.

This demonstrates the difference between matching records and including unmatched records.

---

## Repository Structure

```
.
├── Exploring_Customer_Orders_SQL.ipynb
├── README.md
```

---

## How to Run the Notebook

1. Clone the repository
2. Open the Jupyter Notebook
3. Run all cells sequentially

I can also open the notebook using **Google Colab**.

---

## Learning Outcomes

Through this project, the following SQL concepts were practiced:

- SQL aggregation (`COUNT`, `SUM`, `AVG`)
- `GROUP BY`
- `ORDER BY`
- `WHERE` vs `HAVING`
- `INNER JOIN`
- `LEFT JOIN`
- Running SQL queries inside Python using pandas

---

