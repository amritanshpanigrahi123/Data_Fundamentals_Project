# Employee Salary Analysis
### Data Analytics Capstone Project

---

**Name:** `Amritansh Panigrahi`<!-- YOUR FULL NAME HERE -->  
**Roll Number:** `2329172`<!-- YOUR ROLL NUMBER HERE -->  
**Batch / Program:** `CSCE-1 / B.Tech`<!-- YOUR BATCH & PROGRAM NAME HERE -->  


---

## Overview

This project analyzes employee salary data sourced from the `lukebarousse/data_jobs` global dataset. The analysis focuses on salary distribution across departments (Data Analyst, Data Engineer, Data Scientist), the impact of work experience on compensation, and identifying the highest-paid roles and patterns.

Three tools are used across separate analyses: **Python** (for data preparation and visualization), **SQL** (for querying), and **Excel** (for pivot tables and sorting).

---

## Problem Statement

A company employs staff across Data Analyst, Data Engineer, and Data Scientist departments. Management wants to evaluate salary distribution and understand whether experience influences salary levels.

**Key Questions:**
1. Which department pays the highest salaries?
2. What is the average salary in the company?
3. Do employees with more experience earn higher salaries?
4. Which employees are the highest paid?

---

## Project Structure

```
📁 Data-Fundamentals-Project/
├── Employee_Salary_Analysis.ipynb    ← Python analysis + visualizations
├── employee_salary_queries.sql       ← SQL queries (run in MySQL Workbench)
├── employee_db.sql                   ← SQL database (import into MySQL Workbench)
├── Employee_Salary_Analysis.xlsx     ← Excel file (import employee_data.csv)
├── employee_data.csv                 ← Exported from notebook (used in SQL & Excel)
├── Project_Report_2329172.pdf         ← Project Report
├── README.md                         ← This file
└── images/
    ├── py_v1.png
    ├── py_v2.png
    ├── py_v3.png
    ├── py_v4.png
    ├── sql_q1.png
    ├── sql_q2.png
    ├── sql_q3.png
    ├── sql_q4.png
    ├── sql_q5.png
    ├── excel_sort.png
    ├── excel_pivot.png
    └── excel_chart.png
```

---

## Dataset

- **Source:** [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs) via HuggingFace
- **Scope:** Global dataset (all countries), rows with valid salary data
- **Departments:** Data Analyst, Data Engineer, Data Scientist

| Project Column | Dataset Source | Notes |
|---|---|---|
| `emp_id` | Generated | Sequential from 101 |
| `name` | `job_title` | Full job title as role descriptor |
| `department` | `job_title_short` | Data Analyst / Engineer / Scientist |
| `experience` | Derived from `job_title` | Keywords mapped to years (see notebook) |
| `salary` | `salary_year_avg` | Annual salary in USD |
| `city` | `job_location` | City extracted from location string |


---

## Tools & Files

| Tool | File | Purpose |
|---|---|---|
| SQL | `employee_salary_queries.sql` | 5 SQL queries on the dataset |
| Excel | `Employee_Salary_Analysis.xlsx` | Sorted data, pivot table, exp vs salary |
| Python | `Employee_Salary_Analysis.ipynb` | Data prep, analysis, visualizations |

---


## Python Analysis

### Visualization 1 — Salary Distribution (Histogram)

<!-- PASTE SCREENSHOT OF viz1_salary_distribution.png HERE -->
![Salary Distribution](images/py_v1.png)

*Histogram showing the spread of employee salaries with mean and median markers.*

---

### Visualization 2 — Department Salary Comparison (Bar Chart)

<!-- PASTE SCREENSHOT OF viz2_dept_salary.png HERE -->
![Department Salary](images/py_v2.png)

*Bar chart comparing median annual salary across all three departments.*

---

### Visualization 3 — Experience vs Salary (Scatter Plot)

<!-- PASTE SCREENSHOT OF viz3_experience_salary.png HERE -->
![Experience vs Salary](images/py_v3.png)

*Scatter plot showing how salary grows with experience, color-coded by department with a trend line and mean markers.*

---

### Visualization 4 — Salary Distribution by Department (Box Plot)

<!-- PASTE SCREENSHOT OF viz4_salary_boxplot.png HERE -->
![Salary Boxplot](images/py_v4.png)

*Box plot showing salary spread, median, and outliers per department.*

---

## SQL Analysis

All five queries were written and executed in **MySQL Workbench** using the `employee_db` 
database. The database is exported as `employee_db.sql` and included in this repository.

---

### Query 1 — Display Employee Records
```sql
SELECT * FROM employees LIMIT 20;
```
<!-- PASTE SCREENSHOT OF QUERY 1 RESULT HERE -->
![SQL Query 1](images/sql_q1.png)

---

### Query 2 — Calculate Average Salary
```sql
SELECT ROUND(AVG(salary), 2) AS average_salary FROM employees;
```
<!-- PASTE SCREENSHOT OF QUERY 2 RESULT HERE -->
![SQL Query 2](images/sql_q2.png)

---

### Query 3 — Identify Highest Paid Employee
```sql
SELECT emp_id, name, department, experience, salary, city
FROM employees
ORDER BY salary DESC
LIMIT 5;
```
<!-- PASTE SCREENSHOT OF QUERY 3 RESULT HERE -->
![SQL Query 3](images/sql_q3.png)

---

### Query 4 — Department-wise Salary
```sql
SELECT department,
       COUNT(*) AS employee_count,
       ROUND(AVG(salary), 2) AS avg_salary,
       ROUND(MIN(salary), 2) AS min_salary,
       ROUND(MAX(salary), 2) AS max_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;
```
<!-- PASTE SCREENSHOT OF QUERY 4 RESULT HERE -->
![SQL Query 4](images/sql_q4.png)

---

### Query 5 — Employees with Experience Greater than 5 Years
```sql
SELECT emp_id, name, department, experience, salary, city
FROM employees
WHERE experience > 5
ORDER BY salary DESC
LIMIT 10;
```
<!-- PASTE SCREENSHOT OF QUERY 5 RESULT HERE -->
![SQL Query 5](images/sql_q5.png)

---

> 📁 The full database is exported as `employee_db.sql` — import it into MySQL 
> Workbench to recreate the database and run all queries.

---

## Excel Analysis

The `employee_data.csv` was imported into Excel for sorting, pivot table creation, and experience vs salary comparison.

---

### Task 1 — Employees Sorted by Salary

<!-- PASTE SCREENSHOT: excel_sort.png -->
![Excel Sort](images/excel_sort.png)

*Data sorted by salary from highest to lowest.*

---

### Task 2 — Pivot Table: Department vs Average Salary

<!-- PASTE SCREENSHOT: excel_pivot.png -->
![Excel Pivot Table](images/excel_pivot.png)

*Pivot table showing average salary per department.*

---

### Task 3 — Experience vs Salary Chart

<!-- PASTE SCREENSHOT: excel_chart.png -->
![Excel Chart](images/excel_chart.png)

*Line/scatter chart comparing average salary across experience levels.*

---

## Key Insights

1. **Data Scientists earn the most** — highest median salary among all three departments.
2. **Experience directly impacts salary** — compensation rises consistently from entry level (1 yr) to director level (12 yrs).
3. **Salary distribution is right-skewed** — a majority earn below the mean; senior/specialized roles pull the average up.
4. **Data Analysts have the lowest median salary** — typically an entry-level role before transitioning to higher-paid positions.
5. **Wide salary ranges exist within departments** — driven by seniority, company size, and geography.

---


## How to Run

1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn datasets
   ```
2. Open `Employee_Salary_Analysis.ipynb` in Jupyter or VS Code
3. Run all cells — charts + `employee_data.csv` will be auto-generated
4. Import `employee_data.csv` into DB Browser for SQLite → run `employee_salary_queries.sql`
5. Import `employee_data.csv` into Excel → build pivot table

---

## References

- Dataset: [Luke Barousse's Data Jobs](https://huggingface.co/datasets/lukebarousse/data_jobs)
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, HuggingFace Datasets
