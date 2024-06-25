# SQL Best Practices

<!-- TODO break out into categories -->
<!-- TODO Expound on each category, provide links to articles explaining WHY each thing is a best practice. -->

Sure, here's a categorized outline for the SQL Best Practices document, designed with beginners in mind:

# SQL Best Practices

## Introduction
This document provides best practices for writing SQL code, using ANSI standards. Examples will be provided in T-SQL.

## Table of Contents
1. [Naming Conventions](#naming-conventions)
2. [Normalization](#normalization)
3. [Common SQL Operations](#common-sql-operations)
4. [Stored Procedures and Error Handling](#stored-procedures-and-error-handling)
5. [Indexing Best Practices](#indexing-best-practices)
6. [Basic Security Best Practices](#basic-security-best-practices)
7. [Joins and Subqueries](#joins-and-subqueries)
8. [Choosing Data Types](#choosing-data-types)
9. [Self-Documenting Code](#self-documenting-code)
10. [Basic Performance Optimization](#basic-performance-optimization)

## Naming Conventions
- **Tables and Columns**: Use PascalCase (e.g., `Employee`, `FirstName`).
- **Constraints**: Use the format `TableName_ColumnName_xx` (e.g., `Employee_EmployeeID_pk`).

## Normalization
### Understanding First Normal Form (1NF)
First Normal Form (1NF) is a property of a relation in a relational database. A table is in 1NF if:
1. All columns contain atomic, indivisible values.
2. Each column contains values of a single data type.
3. Each column name is unique.
4. The order in which data is stored does not matter.

### Example of a 1NF Table
```sql
CREATE TABLE Employee (
    EmployeeID INT NOT NULL CONSTRAINT Employee_EmployeeID_pk PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    DateOfBirth DATE NOT NULL,
    Email VARCHAR(100) NOT NULL
);
```

## Common SQL Operations
### SELECT
```sql
SELECT FirstName, LastName, Email FROM Employee;
```
### INSERT
```sql
INSERT INTO Employee (FirstName, LastName, DateOfBirth, Email)
VALUES ('John', 'Doe', '1985-06-15', 'john.doe@example.com');
```
### UPDATE
```sql
UPDATE Employee
SET Email = 'john.newemail@example.com'
WHERE EmployeeID = 1;
```
### DELETE
```sql
DELETE FROM Employee WHERE EmployeeID = 1;
```

## Stored Procedures and Error Handling
### Basic Stored Procedure with Error Handling
```sql
DROP PROCEDURE IF EXISTS AddEmployee_sp;
CREATE PROCEDURE AddEmployee_sp
    @FirstName VARCHAR(50),
    @LastName VARCHAR(50),
    @DateOfBirth DATE,
    @Email VARCHAR(100)
AS
BEGIN
    BEGIN TRY
        INSERT INTO Employee (FirstName, LastName, DateOfBirth, Email)
        VALUES (@FirstName, @LastName, @DateOfBirth, @Email);
    END TRY
    BEGIN CATCH
        PRINT 'Error occurred while adding an employee.';
    END CATCH;
END;
```

## Indexing Best Practices
### Primary Key Index
Automatically created when a primary key is defined.
### Clustered Index
One per table, usually on the primary key.
### Non-Clustered Index
Use for columns frequently used in WHERE clauses or joins.
### Example of Creating an Index
```sql
CREATE NONCLUSTERED INDEX Employee_Email_ix ON Employee (Email);
```

## Basic Security Best Practices
### Avoid SQL Injection
Use parameterized queries or stored procedures.
### Least Privilege
Grant only the necessary permissions to users.
### Encrypt Sensitive Data
Use encryption for sensitive information.
### Example of a Parameterized Query
```sql
DECLARE @Email NVARCHAR(100);
SET @Email = 'john.doe@example.com';

SELECT FirstName, LastName
FROM Employee
WHERE Email = @Email;
```

## Joins and Subqueries
### INNER JOIN
```sql
SELECT e.FirstName, e.LastName, d.DepartmentName
FROM Employee e
INNER JOIN Department d ON e.DepartmentID = d.DepartmentID;
```
### Subquery
```sql
SELECT e.FirstName, e.LastName
FROM Employee e
WHERE e.EmployeeID IN (
    SELECT de.EmployeeID
    FROM DepartmentEmployee de
    WHERE de.DepartmentID = 1
);
```

## Choosing Data Types
- Use appropriate data types for the data to ensure data integrity and optimize storage.
- Example: Use `INT` for numeric values without decimals, `DECIMAL` for precise numbers, `NVARCHAR` for variable-length strings.

## Self-Documenting Code
### Logical Names
Use meaningful names for tables, columns, and variables.
### DRY Principle
Avoid duplicating code by using views, stored procedures, and functions.
### Comments
Add comments where necessary to explain complex logic.
### Example of Logical Names and DRY Principle
```sql
-- Table with logical names
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    FirstName NVARCHAR(50),
    LastName NVARCHAR(50),
    DateOfBirth DATE,
    Email NVARCHAR(100)
);

-- View to avoid duplicating SELECT logic
CREATE VIEW EmployeeBasicInfo AS
SELECT FirstName, LastName, Email
FROM Employee;
```

## Basic Performance Optimization
### Indexes
Use indexes to speed up queries.
### Query Optimization
Write efficient queries, avoid unnecessary columns in SELECT statements.
### Avoid Cursors
Use set-based operations instead of cursors where possible.
### Example of Query Optimization
```sql
-- Efficient query by selecting only necessary columns
SELECT FirstName, LastName
FROM Employee
WHERE DateOfBirth > '1980-01-01';
```

By following these best practices, you can write clean, efficient, and maintainable SQL code.

---

This categorized structure should help beginners navigate the document more easily and understand the different aspects of writing good SQL code.