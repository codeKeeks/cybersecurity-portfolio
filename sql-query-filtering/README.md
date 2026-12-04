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

* This query selects all columns (*) from the log_in_attempts table where login_date matches May 8, 2022 ('2022-05-08') or May 9, 2022 ('2022-05-09'), using OR so no dates before or after those days are included.
---

## Retrieve Login Attempts Outside of Mexico

```sql
SELECT * FROM log_in_attempts WHERE NOT country LIKE 'MEX%';
```
<img width="843" height="682" alt="image" src="https://github.com/user-attachments/assets/73b5e18f-9a0a-4144-bfbd-b16cc77505dd" />

* This query selects all columns (*) from the log_in_attempts table and uses WHERE NOT with LIKE 'MEX%' to exclude records starting with 'MEX' (such as 'MEX' or 'Mexico'). The % wildcard matches any characters after 'MEX', returning login attempts outside of Mexico.
---

## Retrieve Employees in Marketing

```sql
SELECT * FROM employees WHERE department = 'Marketing' AND office LIKE 'East%';
```
<img width="841" height="313" alt="image" src="https://github.com/user-attachments/assets/47a2eaa1-3fe4-42cc-92b6-6c89ef198a69" />

* This query selects all columns (*) from the employees table where department = 'Marketing' and office LIKE 'East%'. Using AND requires both conditions, while LIKE 'East%' matches all offices in the East building regardless of office number.
---

## Retrieve Employees in Finance or Sales

```sql
SELECT * FROM employees WHERE department = 'Finance' OR department = 'Sales';
```
<img width="841" height="736" alt="image" src="https://github.com/user-attachments/assets/941170a2-d8b9-44ed-aa55-49c71c6cd7a2" />

* This query selects all columns (*) from the employees table using OR to retrieve employees in either the 'Finance' department or the 'Sales' department.
---
## Retrieve All Employees Not in IT

```sql
SELECT * FROM employees WHERE NOT department = 'Information Technology';
```
<img width="841" height="613" alt="image" src="https://github.com/user-attachments/assets/490791fa-4f76-4bf4-b841-57dbeea712fe" />

* This query selects all columns (*) from the employees table and uses WHERE NOT department = 'Information Technology' to exclude the IT department, identifying employees outside IT who need an update without listing every other department.

## Summary 

These tasks were executed to investigate potential security issues and help secure a large organization. Using SQL filters with AND, OR, NOT, and LIKE narrows down records—such as when the system was accessed and which employees are affected—so a security analyst can identify potential security risks efficiently.

Here is the complete, self-contained Markdown code block for your **Apply Filters to SQL Queries** project, written to stay faithful to your Google Doc with clear blank spaces (`[PASTE SCREENSHOT HERE]`) where each screenshot goes.

```markdown
# Apply Filters to SQL Queries

> **Note:** Completed as a cybersecurity coursework portfolio activity focused on using SQL filtering operators (`AND`, `OR`, `NOT`, `LIKE`) to investigate login logs and employee records.

## Project Description

SQL is used to search through databases using logical and pattern-matching operators to retrieve specific records efficiently. In this activity, I used the `AND`, `OR`, and `NOT` operators—alongside `LIKE` wildcard filtering—to isolate specific security-relevant records from the `log_in_attempts` and `employees` tables. Each query below is broken down to explain the conditions applied and the results retrieved.

---

## Retrieve After-Hours Failed Login Attempts

```sql
SELECT * FROM log_in_attempts WHERE login_time > '18:00' AND success = 0;

```

This query selects all columns (`*`) from the `log_in_attempts` table where `login_time` is after `'18:00'` and the attempts were unsuccessful. The greater-than symbol (`>`) indicates times after 18:00, and the `AND` operator includes records where `success = 0`, indicating `FALSE` (failure) in this scenario.

[PASTE SCREENSHOT HERE — After-hours failed login attempts]

---

## Retrieve Login Attempts on Specific Dates

```sql
SELECT * FROM log_in_attempts WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';

```

This query selects all columns (`*`) from the `log_in_attempts` table where `login_date` matches May 8, 2022 (`'2022-05-08'`) or May 9, 2022 (`'2022-05-09'`), using `OR` so no dates before or after those days are included.

[PASTE SCREENSHOT HERE — Login attempts on specific dates]

---

## Retrieve Login Attempts Outside of Mexico

```sql
SELECT * FROM log_in_attempts WHERE NOT country LIKE 'MEX%';

```

This query selects all columns (`*`) from the `log_in_attempts` table and uses `WHERE NOT` with `LIKE 'MEX%'` to exclude records starting with `'MEX'` (such as `'MEX'` or `'Mexico'`). The `%` wildcard matches any characters after `'MEX'`, returning login attempts outside of Mexico.

[PASTE SCREENSHOT HERE — Login attempts outside of Mexico]

---

## Retrieve Employees in Marketing

```sql
SELECT * FROM employees WHERE department = 'Marketing' AND office LIKE 'East%';

```

This query selects all columns (`*`) from the `employees` table where `department = 'Marketing'` and `office LIKE 'East%'`. Using `AND` requires both conditions, while `LIKE 'East%'` matches all offices in the East building regardless of office number.

[PASTE SCREENSHOT HERE — Employees in Marketing in the East building]

---

## Retrieve Employees in Finance or Sales

```sql
SELECT * FROM employees WHERE department = 'Finance' OR department = 'Sales';

```

This query selects all columns (`*`) from the `employees` table using `OR` to retrieve employees in either the `'Finance'` department or the `'Sales'` department.

[PASTE SCREENSHOT HERE — Employees in Finance or Sales]

---

## Retrieve All Employees Not in IT

```sql
SELECT * FROM employees WHERE NOT department = 'Information Technology';

```

This query selects all columns (`*`) from the `employees` table and uses `WHERE NOT department = 'Information Technology'` to exclude the IT department, identifying employees outside IT who need an update without listing every other department.

[PASTE SCREENSHOT HERE — Employees not in IT]

---

## Summary

These tasks were executed to investigate potential security issues and help secure a large organization. Using SQL filters with `AND`, `OR`, `NOT`, and `LIKE` narrows down records—such as when the system was accessed and which employees are affected—so a security analyst can identify potential security risks efficiently.

```

<ElicitationsGroup message="Once you paste this into GitHub, what would you like to do next?">
  <Elicitation label="Give me my complete GitHub profile README" query="Give me a complete, honest GitHub profile README.md that introduces my CompTIA Security+, 10+ years of customer service and compliance background, and includes links for all 3 of my portfolio projects."/>
  <Elicitation label="Show me how to add my portfolio to my resume" query="Show me how to add my GitHub portfolio link and 3 projects onto my resume for IT Support and Entry-Level Security roles."/>
  <Elicitation label="Convert my Linux File Permissions doc next" query="Convert my Portfolio Activity: File permissions in Linux Google Doc into a faithful GitHub README with screenshot spaces."/>
</ElicitationsGroup>

```
