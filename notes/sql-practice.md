# SQL Practice

Sample table: `employees(id, name, department, salary, joining_date)`

```sql
-- Second highest salary
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Employees per department
SELECT department, COUNT(*) AS total
FROM employees
GROUP BY department
ORDER BY total DESC;

-- Departments with average salary above 50000
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;

-- Duplicate names
SELECT name, COUNT(*) FROM employees
GROUP BY name HAVING COUNT(*) > 1;

-- Employees who joined in 2026
SELECT * FROM employees
WHERE EXTRACT(YEAR FROM joining_date) = 2026;
```

## Practice checklist
- [ ] Write a query using INNER JOIN and LEFT JOIN
- [ ] Use a subquery in FROM
- [ ] Rank employees by salary using `RANK() OVER (...)`
- [ ] Create a table with primary key, foreign key and CHECK constraint
