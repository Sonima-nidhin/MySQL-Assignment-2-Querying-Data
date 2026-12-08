# MySQL-Assignment-2-Querying-Data
MySQL Assignment 2 – Querying Data
use employee;
INSERT INTO departments (department_id, department_name) VALUES
INSERT INTO location (location_id, location_name) VALUES
USE employee;
INSERT INTO employees (employee_id, employee_name, gender, age, hire_date, designation, department_id, location_id, salary) VALUES

SELECT DISTINCT salary
FROM employees;
SELECT
    age AS Employee_Age,
    salary AS Employee_Salary
FROM employees;
SELECT *
FROM employees
WHERE salary > 50000
  AND hire_date < '2016-01-01';
  SELECT *
FROM employees
WHERE designation IS NULL OR designation = '';

SET SQL_SAFE_UPDATES = 0;

UPDATE employees
SET designation = 'Data Scientist'
WHERE designation IS NULL OR designation = '';

SET SQL_SAFE_UPDATES = 1;
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
SELECT *
FROM employees
WHERE YEAR(hire_date) = 2018
LIMIT 5;
SELECT SUM(e.salary) AS Total_Finance_Salary
FROM employees e
JOIN departments d ON e.department_id = d.department_id
WHERE d.department_name = 'Finance';
SELECT l.location_name, MAX(e.salary) AS Max_Salary
FROM employees e
JOIN location_name l ON e.location_id = l.location_id
GROUP BY l.location_id, l.location;
SELECT designation, AVG(salary) AS Average_Salary
FROM employees
WHERE designation LIKE '%Analyst%'
GROUP BY designation;
SELECT d.department_name, COUNT(e.employee_id) AS Employee_Count
FROM departments d
LEFT JOIN employees e ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
HAVING COUNT(e.employee_id) < 3;

describe location;
SELECT l.location_name, AVG(e.age) AS Avg_Female_Age
FROM employees e
JOIN location l ON e.location_id = l.location_id
WHERE e.gender = 'F'
GROUP BY l.location_id, l.location_name
HAVING AVG(e.age) < 30;
SELECT l.location_name, MAX(e.salary) AS Max_Salary
FROM employees e
JOIN location l ON e.location_id = l.location_id
GROUP BY l.location_id, l.location_name;
SELECT
    e.employee_name,
    e.designation,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
    SELECT
    d.department_name,
    COUNT(e.employee_id) AS Total_Employees
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
SELECT
    l.location_name,
    e.employee_name
FROM employees e
RIGHT JOIN location l
    ON e.location_id = l.location_id;
