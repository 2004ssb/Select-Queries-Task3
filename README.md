Objective

Practice using SELECT statements to retrieve and filter data from the database.
Learn how to display all columns or specific columns, apply conditions, sort results, and limit output.

SQL Script Overview
USE CompanyDB;

-- Retrieve all columns
SELECT * FROM Employee;

-- Retrieve only specific columns
SELECT Name, Salary FROM Employee;

-- Filter rows with WHERE
SELECT * FROM Employee
WHERE Salary > 80000;

-- Combine conditions with AND / OR
SELECT * FROM Employee
WHERE Designation = 'manager' AND Salary > 90000;

-- Pattern matching with LIKE
SELECT * FROM Employee
WHERE Name LIKE 'S%';

-- Range filtering with BETWEEN
SELECT * FROM Employee
WHERE Age BETWEEN 25 AND 40;

-- Sort results with ORDER BY
SELECT * FROM Employee
ORDER BY Salary DESC;

-- Limit the number of output rows
SELECT * FROM Employee
ORDER BY Salary DESC
LIMIT 3;

-- Aliasing columns for readability
SELECT Name AS EmployeeName, Salary AS MonthlySalary
FROM Employee;

Key Concepts Practised

SELECT * – retrieve all columns from a table.
Projection – select specific columns only.
Filtering – use WHERE, AND, OR, LIKE, BETWEEN to control which rows appear.
Sorting – ORDER BY to arrange results in ascending or descending order.
Limiting – LIMIT to show only a set number of rows.
Aliasing – rename output columns with AS for better readability.