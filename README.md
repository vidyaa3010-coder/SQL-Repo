# SQL Practice Project -- Employee Salary & Department Locations

## Overview

This project demonstrates basic SQL commands and operations using two
related tables:

-   `Employee_Salary` -- stores employee details and salary information.
-   `Department_Locations` -- stores department names and their
    locations.

The examples cover table creation, inserting records, retrieving and
filtering data, sorting, aggregate functions, altering table structure,
and joining related tables.

## Database Structure

### 1. `Department_Locations`

  Column        Data type       Constraint    Description
  ------------- --------------- ------------- ----------------------
  `Dept_ID`     `INT`           Primary Key   Unique department ID
  `Dept_Name`   `VARCHAR(30)`   ---           Department name
  `Location`    `VARCHAR(30)`   ---           Department location

### 2. `Employee_Salary`

  ---------------------------------------------------------------------------------------
  Column            Data type         Constraint        Description
  ----------------- ----------------- ----------------- ---------------------------------
  `Emp_ID`          `INT`             Primary Key       Unique employee ID

  `Emp_Name`        `VARCHAR(30)`     ---               Employee name

  `Salary`          `INT`             ---               Employee salary

  `Dept_ID`         `INT`             Foreign Key       References
                                                        `Department_Locations(Dept_ID)`

  `Emp_Email`       `VARCHAR(50)`     Added later       Employee email column
  ---------------------------------------------------------------------------------------

## Sample Data

### Department_Locations

    Dept_ID Dept_Name    Location
  --------- ------------ ----------
        101 PRODUCTION   NASHIK
        102 HR           PUNE
        103 IT           MUMBAI
        104 SALES        DELHI
        105 FINANCE      NAGPUR
        106 MARKETING    THANE

### Employee_Salary

    Emp_ID Emp_Name     Salary   Dept_ID
  -------- ---------- -------- ---------
         1 RAHUL         30000       101
         2 PRIYA         35000       102
         3 AMIT          28000       101
         4 SNEHA         45000       103
         5 KARAN         32000       104
         6 NEHA          40000       102

## SQL Operations Demonstrated

### 1. Create Tables

Creates the two tables and defines their columns, primary keys, and
foreign-key relationship.

``` sql
CREATE TABLE Department_Locations (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(30),
    Location VARCHAR(30)
);

CREATE TABLE Employee_Salary (
    Emp_ID INT PRIMARY KEY,
    Emp_Name VARCHAR(30),
    Salary INT,
    Dept_ID INT,
    FOREIGN KEY (Dept_ID)
        REFERENCES Department_Locations(Dept_ID)
);
```

### 2. Insert Records

Adds six department records and six employee records to the tables.

``` sql
INSERT INTO Department_Locations
VALUES
(101, 'PRODUCTION', 'NASHIK'),
(102, 'HR', 'PUNE'),
(103, 'IT', 'MUMBAI'),
(104, 'SALES', 'DELHI'),
(105, 'FINANCE', 'NAGPUR'),
(106, 'MARKETING', 'THANE');

INSERT INTO Employee_Salary
VALUES
(1, 'RAHUL', 30000, 101),
(2, 'PRIYA', 35000, 102),
(3, 'AMIT', 28000, 101),
(4, 'SNEHA', 45000, 103),
(5, 'KARAN', 32000, 104),
(6, 'NEHA', 40000, 102);
```

### 3. Select Records

Displays all columns or selected columns from a table.

``` sql
SELECT * FROM Department_Locations;

SELECT * FROM Employee_Salary;

SELECT Emp_Name, Salary
FROM Employee_Salary;
```

### 4. Where Clause and Comparison Operators

Filters records according to a condition. The examples demonstrate
greater than (`>`), less than (`<`), and equal to (`=`).

``` sql
-- Salary greater than 30000
SELECT *
FROM Employee_Salary
WHERE Salary > 30000;

-- Salary less than 35000
SELECT *
FROM Employee_Salary
WHERE Salary < 35000;

-- Salary equal to 40000
SELECT *
FROM Employee_Salary
WHERE Salary = 40000;
```

### 5. Alter Table

Adds a new column and renames that column.

``` sql
ALTER TABLE Employee_Salary
ADD Email VARCHAR(50);

ALTER TABLE Employee_Salary
RENAME COLUMN Email TO Emp_Email;
```

### 6. Order By

Sorts records in ascending or descending order of salary.

``` sql
-- Lowest to highest
SELECT *
FROM Employee_Salary
ORDER BY Salary ASC;

-- Highest to lowest
SELECT *
FROM Employee_Salary
ORDER BY Salary DESC;
```

### 7. Aggregate Functions

Performs calculations on a set of rows.

``` sql
-- Count employee records
SELECT COUNT(*)
FROM Employee_Salary;

-- Calculate total salary
SELECT SUM(Salary)
FROM Employee_Salary;

-- Calculate average salary
SELECT AVG(Salary)
FROM Employee_Salary;

-- Count employees earning more than 30000
SELECT COUNT(*)
FROM Employee_Salary
WHERE Salary > 30000;
```

### 8. Joins

Combines employee and department information using the common `Dept_ID`
column.

**INNER JOIN** -- returns rows with matching department IDs in both
tables.

``` sql
SELECT
    Employee_Salary.Emp_ID,
    Employee_Salary.Emp_Name,
    Department_Locations.Dept_Name,
    Department_Locations.Location
FROM Employee_Salary
INNER JOIN Department_Locations
    ON Employee_Salary.Dept_ID = Department_Locations.Dept_ID;
```

**LEFT JOIN** -- returns all rows from `Employee_Salary` and matching
department details from `Department_Locations`. If there is no match,
the department columns contain `NULL`.

``` sql
SELECT
    Employee_Salary.Emp_ID,
    Employee_Salary.Emp_Name,
    Department_Locations.Dept_Name,
    Department_Locations.Location
FROM Employee_Salary
LEFT JOIN Department_Locations
    ON Employee_Salary.Dept_ID = Department_Locations.Dept_ID;
```

## Expected Aggregate Results

Based on the six employee records above:

  Query                               Result
  --------------------------------- --------
  `COUNT(*)`                               6
  `SUM(Salary)`                       210000
  `AVG(Salary)`                        35000
  `COUNT(*) WHERE Salary > 30000`          4

## How to Run

1.  Open an SQL editor or database environment that supports the SQL
    syntax used here.
2.  Run the `CREATE TABLE` statements first.
3.  Insert records into `Department_Locations` before inserting employee
    records, because `Employee_Salary.Dept_ID` references the department
    table.
4.  Execute the required `SELECT`, `ALTER`, aggregate, sorting, and join
    queries.
5.  View the result grid to verify the output.

> **Note:** The PDF demonstrates the SQL statements and their outputs in
> an online SQL editor. The `Emp_Email` column is added after the
> initial employee records are inserted, so its values are blank in the
> displayed results.

## Concepts Covered

-   DDL: `CREATE`, `ALTER`
-   DML: `INSERT`
-   DQL: `SELECT`
-   Filtering: `WHERE` with `>`, `<`, `=`
-   Sorting: `ORDER BY`, `ASC`, `DESC`
-   Aggregate functions: `COUNT()`, `SUM()`, `AVG()`
-   Constraints: Primary Key and Foreign Key
-   Joins: `INNER JOIN` and `LEFT JOIN`

------------------------------------------------------------------------

*This README documents the SQL practice work shown in the accompanying
PDF.*
