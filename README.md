# Data Warehouse — Northwind Star Schema (Oracle SQL)

A Data Warehouse Technology project that designs and implements a **dimensional model (star schema)** on top of an extended **Northwind** operational database, then runs analytical reports against the warehouse.

This project was completed as part of the Data Warehouse Technology module during our degree.

## Project Overview

The pipeline covers the full data warehousing lifecycle:

1. **Source database setup** — extended Northwind schema (Customers, Suppliers, Shippers, Employees, Products, Categories, Cus_Orders, Cus_Order_Details, Sup_Orders, Sup_Order_Details, Quality_Checking)
2. **Star Schema design** — six dimension tables and one fact table:
   - **Dimensions**: Products, Employees, Shippers, Customers, Suppliers, Date
   - **Fact**: Fact_Sales (sales amount, profit, shipper cost, stock cost, quantity, customer ratings)
3. **ETL — Initial Loading** — populates the warehouse from the OLTP source
4. **ETL — Subsequent Loading** — incremental loading scripts for ongoing data refresh
5. **Analytical Queries** — 12 business-intelligence reports designed by the team

## Star Schema

**Dimensions:**
- `Products_Dimension` — surrogate key + product details
- `Employees_Dimension` — surrogate key + employee details
- `Shippers_Dimension` — surrogate key + shipper company
- `Customers_Dimension` — surrogate key + customer company and country
- `Suppliers_Dimension` — surrogate key + supplier company and country
- `Date_Dimension` — calendar attributes (day, week, month, quarter, year, holiday flag, weekday flag)

**Fact:**
- `Fact_Sales` — measures: `Sales_Amount`, `Profit`, `Shipper_Cost`, `Stock_Cost`, `Quantity_Order`, plus customer feedback measures (`cus_quality`, `cus_packaging`, `cus_valuable`, `cus_sustainability`)

## Analytical Queries

Each team member designed three reports:

| Member | Reports |
|---|---|
| Chan Yong Jie | Holiday vs Non-Holiday Average Sales · Shipper Performance · Stock Status |
| Chee Zhao De  | Customer Acquisition · Customer Churn · Customer Lifespan |
| Cheng Kei Kei | Employee Performance Analytics · Revenue Report · Supplier Cost Analysis |
| Kek Quan Feng | Product Category Profit · Monthly Sales by Shippers · Product Rating from Customer |

## Project Structure

```
.
├── Create Table/
│   ├── table_setup.txt              # OLTP source schema (Northwind extended)
│   ├── NorthWind_Insert.txt         # Sample data inserts
│   ├── cus_orders.sql               # Customer orders sample data
│   └── cus_order_details.txt        # Customer order details sample data
├── Insert data(Initial & Subsequent Loading)/
│   ├── Star_Schema.txt              # Warehouse DDL (dimensions + fact)
│   ├── Initial Loading/             # First-time population scripts
│   │   ├── Customer_Initial.txt
│   │   ├── Date_Initial.txt
│   │   ├── Employees_Initial.txt
│   │   ├── Fact_Initial.txt
│   │   ├── Products_Initial.txt
│   │   ├── Shippers_Initial.txt
│   │   └── Suppliers_Initial.txt
│   └── Subsequent Loading/          # Incremental refresh scripts
│       ├── customers_sub.txt
│       ├── date_sub.txt
│       ├── employee_sub.txt
│       ├── fact_sub.txt
│       ├── products_sub.txt
│       ├── shippers_sub.txt
│       └── supplier_sub.txt
├── Individual Report/               # Analytical SQL queries by team member
│   ├── Chan Yong Jie/
│   ├── Chee Zhao De/
│   ├── Cheng Kei Kei/
│   └── Kek Quan Feng/
├── .gitignore
└── README.md
```

## How to Run

This project targets **Oracle SQL** (based on syntax such as `VARCHAR`, `number`, `cascade constraints`).

1. Open Oracle SQL Developer (or SQL*Plus) connected to your Oracle database.
2. **Build the source schema**: run `Create Table/table_setup.txt`, then load sample data from `NorthWind_Insert.txt`, `cus_orders.sql`, `cus_order_details.txt`.
3. **Build the warehouse**: run `Insert data(Initial & Subsequent Loading)/Star_Schema.txt` to create dimension and fact tables.
4. **Initial load**: run all scripts inside `Initial Loading/`.
5. **Subsequent load (optional)**: run scripts inside `Subsequent Loading/` to simulate incremental refresh.
6. **Run reports**: execute any query inside `Individual Report/<Member>/` to generate analytical output.

## Tech Stack

- **Oracle SQL** — DDL, DML, joins, aggregations, analytic functions
- **Star Schema (Kimball methodology)** — dimensional modeling
- **ETL** — initial + incremental loading patterns
