# Apply Filters to SQL Queries

> **Note:** Completed as a cybersecurity coursework portfolio activity focused on using SQL filtering operators (`AND`, `OR`, `NOT`, `LIKE`) to investigate login logs and employee records.

## Project Description

SQL is used to search through databases using logical and pattern-matching operators to retrieve specific records efficiently. In this activity, I used the `AND`, `OR`, and `NOT` operators—alongside `LIKE` wildcard filtering—to isolate specific security-relevant records from the `log_in_attempts` and `employees` tables. Each query below is broken down to explain the conditions applied and the results retrieved.

---

## Retrieve After-Hours Failed Login Attempts

```sql
SELECT * FROM log_in_attempts WHERE login_time > '18:00' AND success = 0;
```
<img width="841" height="474" alt="image" src="https://github.com/user-attachments/assets/ac366463-bc7e-4b68-8fe9-225e4bb806b7" />

* This query selects all columns (*) from the log_in_attempts table where login_time is after '18:00' and the attempts were unsuccessful. The greater-than symbol (>) indicates times after 18:00, and the AND operator includes records where success = 0, indicating FALSE (failure) in this scenario.
---

## Retrieve Login Attempts on Specific Dates

```sql
SELECT * FROM log_in_attempts WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```
<img width="843" height="560" alt="image" src="https://github.com/user-attachments/assets/ddb96ced-577c-4ed1-8343-a93ee2bfcab4" />

---

## Retrieve Login Attempts Outside of Mexico

```sql
SELECT * FROM log_in_attempts WHERE NOT country LIKE 'MEX%';
```
<img width="843" height="682" alt="image" src="https://github.com/user-attachments/assets/73b5e18f-9a0a-4144-bfbd-b16cc77505dd" />
