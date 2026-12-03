# SQL Case Studies: Business Data Analysis with MySQL

Five beginner-to-intermediate SQL case studies across different business domains. Each one builds a 1,000-row dataset with a recursive CTE, then answers 10 business questions and summarises the findings in a short PDF report.

## Case Studies

| # | Domain | Table | SQL File | PDF Report |
|---|--------|-------|----------|-----------|
| 1 | E-Commerce Sales | `ecommerce_sales` | [1_Ecommerce.sql](E-Commerce_Sales/1_Ecommerce.sql) | [PDF](E-Commerce_Sales/1_Ecommerce_Case_Study.pdf) |
| 2 | Finance / Banking | `bank_transactions` | [2_Finance.sql](Finance_Banking/2_Finance.sql) | [PDF](Finance_Banking/2_Finance_Case_Study.pdf) |
| 3 | Healthcare / Hospital | `hospital_patients` | [3_Healthcare.sql](Healthcare_Hospital/3_Healthcare.sql) | [PDF](Healthcare_Hospital/3_Healthcare_Case_Study.pdf) |
| 4 | HR / Employee | `employees` | [4_HR_Analysis.sql](HR_Employee/4_HR_Analysis.sql) | [PDF](HR_Employee/4_HR_Analysis_Case_Study.pdf) |
| 5 | Retail / Supermarket | `retail_sales` | [5_Retail.sql](Retail_Supermarket/5_Retail.sql) | [PDF](Retail_Supermarket/5_Retail_Case_Study.pdf) |

## Key Findings

| Domain | Finding |
|---|---|
| E-Commerce Sales | Accessories sells the most units (1,650) because it holds three products (Headphones, Keyboard, Mouse). 4 of 5 categories pass the 1,000-unit mark; Home Office (550) does not. |
| Finance / Banking | Savings accounts handle the most (Rs 19.14M, 41% of the total), followed by Salary (Rs 12.36M), Current (Rs 9.05M) and Business (Rs 6.70M). |
| Healthcare / Hospital | Cancer is the costliest disease at Rs 25.5M (about 29% of total spend), followed by Heart Disease (Rs 13.4M) and Kidney Disease (Rs 11.4M). |
| HR / Employee | Management has the highest average salary (Rs 110,000), followed by Operations (Rs 95,000). Only these 2 departments pass the Rs 90,000 HAVING threshold; Marketing is lowest (Rs 66,000). |
| Retail / Supermarket | Grocery (1,719) and Personal Care (1,718) lead, followed by Beverages (1,144). Dairy, Food fall below the 1,000-unit mark. |

## SQL Concepts Covered

- `CREATE DATABASE`, `CREATE TABLE`, data types, primary keys
- `WITH RECURSIVE` CTE with `CASE`, `DIV` and modulo (`%`) to generate test data
- Filtering: `WHERE`, `AND`, `OR`, `IN`
- Sorting and limiting: `ORDER BY`, `LIMIT` (with a tie-breaker column so results are always the same)
- Aggregates: `SUM`, `AVG`, `MAX`, `MIN`, `COUNT`
- Grouping: `GROUP BY`, `HAVING`

## The 10 Questions in Every Case Study

1. Display all records
2. Filter by a numeric condition
3. Combine conditions with `AND`
4. Combine conditions with `OR` / `IN`
5. Filter with `IN` on a list
6. Top 10 records (`ORDER BY` + `LIMIT`)
7. Overall `SUM`, `AVG`, `MAX`, `MIN`
8. `GROUP BY` summary
9. `GROUP BY` + `HAVING`
10. Top 5 records with selected columns

## About the Data

The data is **generated for SQL practice**, so patterns in it are artificial. I designed the generator rules so that:
- each product belongs to a sensible category (for example, a Smartphone is in "Mobile")
- amounts, costs and salaries depend on the product, disease, transaction type or job role
- gender, doctor and city are spread evenly and are not tied to another column

These case studies are meant to show SQL skills, not real business conclusions.

## How to Run

1. Install MySQL 8.0 or later (recursive CTEs need 8.0+).
2. Open the `.sql` file from any case study folder in MySQL Workbench.
3. Run the whole script. It drops and recreates the database, builds the table, inserts 1,000 rows and runs all 10 queries.
4. In Workbench only the last result grid is shown when you run everything at once, so run the questions one by one to see each result.

## Project Structure

```
.
├── README.md
├── E-Commerce_Sales/       # SQL script + PDF report
├── Finance_Banking/
├── Healthcare_Hospital/
├── HR_Employee/
└── Retail_Supermarket/
```

Each folder has one `.sql` script and one case study `.pdf` report.

## Author

**Shailesh Pawar** | Data Science graduate, Pune | [LinkedIn](https://www.linkedin.com/in/your-profile)
