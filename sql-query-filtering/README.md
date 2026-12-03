# Apply Filters to SQL Queries

> **Note:** Completed as a cybersecurity coursework portfolio activity focused on using SQL filtering operators (`AND`, `OR`, `NOT`, `LIKE`) to investigate login logs and employee records.

## Project Description
SQL is used to search through databases using logical and pattern-matching operators to retrieve specific records efficiently. In this activity, I used the `AND`, `OR`, and `NOT` operators—alongside `LIKE` wildcard filtering—to isolate specific security-relevant records from the `log_in_attempts` and `employees` tables. Each query below is broken down to explain the conditions applied and the results retrieved.

---

## SQL Queries & Logic Breakdown

### 1. Retrieve After-Hours Failed Login Attempts
```sql
SELECT * FROM log_in_attempts WHERE login_time > '18:00' AND success = 0;
<img width="843" height="479" alt="image" src="https://github.com/user-attachments/assets/a03f220a-8687-48e0-9587-72a61ae529b6" />
