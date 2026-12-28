### Common Table Expressions (CTE) and APPLY in SQL Server

Source: SQL_CTE_APPLY.pdf, pages 1–26.

### 1\. Common Table Expressions (CTEs)

A Common Table Expression (CTE) is a named temporary result set that exists exclusively within the scope of the SQL statement in which it is defined.

A CTE is declared using the `WITH` keyword before the main query. It allows complex and repetitive subqueries to be replaced with named expressions, improving code readability and organization, particularly when the same subquery is referenced multiple times.

Another important capability of CTEs is recursion, which enables the processing of hierarchical and sequential data that cannot be handled through ordinary subqueries.

### 1.1. General syntax

```sql
WITH CTE_Name (Column1, Column2, ...)
AS
(
    SELECT ...
    FROM TableName
    WHERE ...
)
SELECT *
FROM CTE_Name
WHERE ...;
```

The fundamental characteristics of a CTE are:

* It exists only within the scope of the SQL statement in which it is defined.

* It is not preserved after statement execution.

* Multiple CTEs can be declared after a single `WITH` keyword, separated by commas.

* Unlike a view, a CTE is not permanently stored in the database.

Source: pages 3–4.

### 1.2. Replacing correlated subqueries with CTEs

A correlated subquery is logically evaluated for each row of the outer query. A CTE provides an alternative approach in which calculations can be organized separately and their results combined with the main query through a `JOIN`.

Consider the problem of retrieving products whose unit price exceeds the average unit price of their respective category.

Implementation using a correlated subquery:

```sql
SELECT p.ProductName, p.UnitPrice
FROM Products p
WHERE p.UnitPrice >
(
    SELECT AVG(p2.UnitPrice)
    FROM Products p2
    WHERE p2.CategoryID = p.CategoryID
);
```

The inner query calculates the average price of products belonging to the category of the current outer product.

Implementation using a CTE:

```sql
WITH CategoryAvg AS
(
    SELECT
        CategoryID,
        AVG(UnitPrice) AS AvgPrice
    FROM Products
    GROUP BY CategoryID
)
SELECT p.ProductName, p.UnitPrice
FROM Products p
JOIN CategoryAvg a
    ON a.CategoryID = p.CategoryID
WHERE p.UnitPrice > a.AvgPrice;
```

The CTE-based implementation separates the operation into three logical steps:

* Calculate the average product price for each category.

* Join the calculated averages with the original products.

* Select products whose prices exceed their category averages.

A CTE does not inherently improve execution performance. SQL Server expands the CTE into the query similarly to a view. Consequently, the execution plans of the two implementations are often similar.

The actual performance differences can be examined using the execution plan in SQL Server Management Studio (SSMS), enabled through `Ctrl+M`.

Source: page 5.

### 2\. Multiple sequential CTEs

Multiple CTEs can be defined within a single `WITH` clause. Each subsequent CTE can reference the results of previously defined CTEs.

This allows complex calculations to be decomposed into understandable, sequential operations.

### 2.1. Example: customers with high total freight costs

The objective is to retrieve customers whose total order freight costs exceed 500, displaying their company names and total freight costs in descending order.

```sql
WITH OrderTotals AS
(
    SELECT
        CustomerID,
        SUM(Freight) AS TotalFreight
    FROM Orders
    GROUP BY CustomerID
),
TopCustomers AS
(
    SELECT CustomerID, TotalFreight
    FROM OrderTotals
    WHERE TotalFreight > 500
)
SELECT c.CompanyName, t.TotalFreight
FROM Customers c
JOIN TopCustomers t
    ON t.CustomerID = c.CustomerID
ORDER BY t.TotalFreight DESC;
```

The query consists of three logical stages:

| Stage        | Operation                                         |
| ------------ | ------------------------------------------------- |
| OrderTotals  | Calculates total freight costs for each customer  |
| TopCustomers | Filters customers whose total freight exceeds 500 |
| Main query   | Retrieves company names and sorts the results     |

The CTE definitions are separated by commas without repeating the `WITH` keyword.

### 2.2. Alternative implementation using a subquery and WHERE

The same result can be obtained using a derived table within a `JOIN`.

```sql
SELECT c.CompanyName, t.TotalFreight
FROM Customers AS c
JOIN
(
    SELECT
        CustomerID,
        SUM(Freight) AS TotalFreight
    FROM Orders
    GROUP BY CustomerID
) AS t
    ON t.CustomerID = c.CustomerID
WHERE t.TotalFreight > 500
ORDER BY t.TotalFreight DESC;
```

The subquery calculates the total freight for each customer, while the outer `WHERE` clause filters the aggregated results.

### 2.3. Alternative implementation using HAVING

The filtering operation can also be performed directly within the grouped subquery using `HAVING`.

```sql
SELECT c.CompanyName, t.TotalFreight
FROM Customers AS c
JOIN
(
    SELECT
        CustomerID,
        SUM(Freight) AS TotalFreight
    FROM Orders
    GROUP BY CustomerID
    HAVING SUM(Freight) > 500
) AS t
    ON t.CustomerID = c.CustomerID
ORDER BY t.TotalFreight DESC;
```

All three implementations produce the same result. The CTE-based implementation primarily provides a clearer separation of the computational stages.

Source: pages 6–8.

### 3\. Recursive Common Table Expressions

A recursive CTE is a Common Table Expression that references itself within its own definition.

Recursive CTEs are used to process hierarchical and sequential data, particularly when the number of hierarchical levels or required iterations is not known in advance.

### 3.1. Structure of a recursive CTE

A recursive CTE consists of four fundamental components.

| Component        | Purpose                                                              |
| ---------------- | -------------------------------------------------------------------- |
| Anchor member    | Defines the initial rows of the recursion                            |
| UNION ALL        | Connects the anchor and recursive members                            |
| Recursive member | References the CTE itself and generates subsequent rows              |
| Termination      | Recursion stops when the recursive member returns no additional rows |

General syntax:

```sql
WITH CTE_Name AS
(
    -- Anchor member
    SELECT ...
    FROM TableName
    WHERE RootCondition

    UNION ALL

    -- Recursive member
    SELECT ...
    FROM TableName t
    JOIN CTE_Name c
        ON t.ParentID = c.ID
)
SELECT *
FROM CTE_Name;
```

The anchor member establishes the starting point. The recursive member repeatedly generates additional rows based on the preceding results until no further rows are returned.

Source: page 9.

### 3.2. Example: employee hierarchy

In the Northwind database, the `Employees` table contains a `ReportsTo` column identifying the manager of each employee.

The manager is represented by another row in the same table, forming a self-referencing hierarchical relationship.

A recursive CTE can retrieve the entire employee hierarchy and determine the hierarchical level of each employee.

```sql
WITH EmpHierarchy AS
(
    SELECT
        EmployeeID,
        FirstName,
        LastName,
        ReportsTo,
        0 AS Lvl
    FROM Employees
    WHERE ReportsTo IS NULL

    UNION ALL

    SELECT
        e.EmployeeID,
        e.FirstName,
        e.LastName,
        e.ReportsTo,
        h.Lvl + 1
    FROM Employees e
    JOIN EmpHierarchy h
        ON e.ReportsTo = h.EmployeeID
)
SELECT *
FROM EmpHierarchy
ORDER BY Lvl;
```

The anchor member selects root employees, identified by `ReportsTo IS NULL`, and assigns them hierarchical level zero.

The recursive member retrieves employees whose manager appears in the preceding hierarchical level. Each subsequent employee receives a level equal to the manager's level plus one.

The resulting hierarchy from the lecture is:

| EmployeeID | FirstName | LastName  | ReportsTo | Lvl |
| ---------- | --------- | --------- | --------- | --- |
| 2          | Andrew    | Fuller    | NULL      | 0   |
| 1          | Nancy     | Davolio   | 2         | 1   |
| 3          | Janet     | Leverling | 2         | 1   |
| 4          | Margaret  | Peacock   | 2         | 1   |
| 5          | Steven    | Buchanan  | 2         | 1   |
| 8          | Laura     | Callahan  | 2         | 1   |
| 6          | Michael   | Suyama    | 5         | 2   |
| 7          | Robert    | King      | 5         | 2   |
| 9          | Anne      | Dodsworth | 5         | 2   |

The hierarchical relationships can be represented as follows:

```text
Andrew Fuller (Level 0)
├── Nancy Davolio (Level 1)
├── Janet Leverling (Level 1)
├── Margaret Peacock (Level 1)
├── Laura Callahan (Level 1)
└── Steven Buchanan (Level 1)
    ├── Michael Suyama (Level 2)
    ├── Robert King (Level 2)
    └── Anne Dodsworth (Level 2)
```

An ordinary `JOIN` cannot independently traverse a hierarchy of unknown depth because the required number of hierarchical levels is not known beforehand.

### 3.3. Application in information security

Recursive CTEs are particularly useful in information security for processing hierarchies of roles and permissions.

The same recursive mechanism can be applied to Role-Based Access Control (RBAC) systems to retrieve complete permission inheritance chains.

Source: pages 10–11.

### 4\. Recursion limits: MAXRECURSION

SQL Server imposes a default limit of 100 recursive steps for recursive CTEs.

The initial anchor member is not included in the number of recursive steps.

The `MAXRECURSION` query hint allows this limit to be modified. It is specified at the end of the outer query.

```sql
OPTION (MAXRECURSION 365);
```

### 4.1. MAXRECURSION values

| Value         | Behaviour                               |
| ------------- | --------------------------------------- |
| 100 (default) | Allows a maximum of 100 recursive steps |
| 365           | Allows a maximum of 365 recursive steps |
| 0             | Removes the recursion limit             |

If the specified recursion limit is exceeded, SQL Server terminates the query with an error.

### 4.2. Example: generating a calendar

Recursive CTEs can generate sequential data in addition to processing hierarchical relationships.

Consider the problem of generating every date in 1997 and calculating the number of orders placed on each date, including dates on which no orders were placed.

```sql
WITH Calendar AS
(
    SELECT CAST('19970101' AS DATE) AS OrderDay

    UNION ALL

    SELECT DATEADD(day, 1, OrderDay)
    FROM Calendar
    WHERE OrderDay < '19971231'
)
SELECT
    c.OrderDay,
    COUNT(o.OrderID) AS OrderCount
FROM Calendar AS c
LEFT JOIN Orders AS o
    ON o.OrderDate >= c.OrderDay
    AND o.OrderDate < DATEADD(day, 1, c.OrderDay)
GROUP BY c.OrderDay
ORDER BY c.OrderDay
OPTION (MAXRECURSION 365);
```

The query performs the following operations:

* The anchor member generates January 1, 1997.

* The recursive member generates each subsequent date using `DATEADD`.

* Recursion stops after December 31, 1997, is generated.

* The generated calendar is combined with the `Orders` table through a `LEFT JOIN`.

* Orders are counted for each calendar date.

* Dates without orders are preserved and receive an order count of zero.

The result contains 365 rows, one for each day of 1997.

The join condition defines a daily time interval:

\\text{OrderDay}\\leq\\text{OrderDate}<\\text{OrderDay}+1\\text{ day}

This associates each order with its corresponding calendar date.

### 4.3. Exceeding the default recursion limit

If the preceding query is executed without the `MAXRECURSION` hint, the default limit of 100 recursive steps is insufficient to generate the entire year.

SQL Server produces the following error:

```text
Msg 530, Level 16, State 1, Line 1

The statement terminated. The maximum recursion 100
has been exhausted before statement completion.
```

Alternatively, the recursion limit can be removed:

```sql
OPTION (MAXRECURSION 0);
```

In this example, the recursive member contains an explicit termination condition. Therefore, recursion terminates when the final date is reached.

Source: pages 12–15.

### 5\. Comparison of CTEs, subqueries and views

CTEs, subqueries and views provide different mechanisms for organizing and reusing SQL query logic.

| Characteristic          | CTE                                         | Subquery                         | View                                   |
| ----------------------- | ------------------------------------------- | -------------------------------- | -------------------------------------- |
| Lifetime                | Current query only                          | Current query only               | Permanently stored in the database     |
| Readability             | High, particularly due to named expressions | Lower when deeply nested         | High; defined once                     |
| Self-reference          | Supported by recursive CTEs                 | Not supported                    | No direct self-reference               |
| Hierarchical processing | Supported through recursion                 | Not supported directly           | Not supported directly                 |
| Primary application     | Complex calculations and hierarchies        | Simple filters and scalar values | Repeated usage and access restrictions |

Although a view cannot directly reference itself recursively, its definition can contain a recursive CTE.

CTEs are particularly suitable for one-time complex calculations and hierarchical operations. Subqueries are suitable for simple, isolated filtering operations or scalar calculations. Views are preferable when query logic must be reused across multiple statements or when access to underlying data must be restricted.

Source: page 16.

### 6\. The APPLY operator

`APPLY` is a T-SQL operator that allows a correlated subquery or table-valued function to be evaluated separately for each row of an outer table.

The lecture distinguishes two forms of the operator:

* `CROSS APPLY`

* `OUTER APPLY`

These operators are characteristic of SQL Server and are not supported under the same syntax in every SQL dialect. PostgreSQL and MySQL provide a similar mechanism through lateral joins (`LATERAL JOIN`).

### 6.1. Purpose of APPLY

An ordinary `JOIN` applies a common joining condition to rows from the participating tables. It does not directly allow a separate table-valued function or correlated table subquery to be invoked for each outer row.

A typical problem requiring this capability is retrieving up to three orders with the highest freight costs for each customer.

This belongs to a category of problems known as TOP-N-per-group.

`APPLY` allows the inner query to depend on the current outer row and independently retrieve its corresponding top N records without requiring a separate stored procedure or loop.

Source: pages 17–18.

### 7\. CROSS APPLY

`CROSS APPLY` evaluates a correlated subquery or table-valued function for each outer row and combines the returned rows with that outer row.

If the inner operation returns no rows, the corresponding outer row is excluded from the result.

In this respect, `CROSS APPLY` behaves similarly to an `INNER JOIN`.

### 7.1. Example: three highest-freight orders per customer

The objective is to retrieve up to three orders with the highest freight costs for each customer.

```sql
SELECT
    c.CustomerID,
    c.CompanyName,
    o.OrderID,
    o.OrderDate,
    o.Freight
FROM Customers c
CROSS APPLY
(
    SELECT TOP 3
        o2.OrderID,
        o2.OrderDate,
        o2.Freight
    FROM Orders o2
    WHERE o2.CustomerID = c.CustomerID
    ORDER BY o2.Freight DESC
) o;
```

For each customer, the inner query:

* Selects orders belonging to the current customer.

* Sorts those orders by freight cost in descending order.

* Returns up to three orders with the highest freight costs.

The returned orders are combined with the corresponding customer information.

The expression:

```sql
WHERE o2.CustomerID = c.CustomerID
```

establishes the correlation between the inner query and the current outer row.

Unlike an ordinary `JOIN` condition, this mechanism allows `TOP 3` to be applied independently for each customer.

### 7.2. Behaviour when the inner result is empty

The number of returned rows depends on the number of matching orders.

| Number of customer orders | Returned rows |
| ------------------------- | ------------- |
| 0                         | 0             |
| 1                         | 1             |
| 2                         | 2             |
| 3 or more                 | 3             |

Customers without orders are entirely excluded from the result.

Source: pages 19–20.

### 8\. OUTER APPLY

`OUTER APPLY` operates similarly to `CROSS APPLY`, but preserves outer rows even when the corresponding inner query returns no rows.

When no inner rows are returned, the columns originating from the inner query contain `NULL`.

In this respect, `OUTER APPLY` behaves similarly to a `LEFT JOIN`.

### 8.1. Example: three highest-freight orders, including customers without orders

```sql
SELECT
    c.CustomerID,
    c.CompanyName,
    o.OrderID,
    o.OrderDate,
    o.Freight
FROM Customers c
OUTER APPLY
(
    SELECT TOP 3
        o2.OrderID,
        o2.OrderDate,
        o2.Freight
    FROM Orders o2
    WHERE o2.CustomerID = c.CustomerID
    ORDER BY o2.Freight DESC
) o;
```

The inner query performs the same operations as in the `CROSS APPLY` example.

However, customers who have not placed any orders remain in the result. Their `OrderID`, `OrderDate` and `Freight` columns contain `NULL`.

| Number of customer orders | Returned rows              |
| ------------------------- | -------------------------- |
| 0                         | 1, with NULL order columns |
| 1                         | 1                          |
| 2                         | 2                          |
| 3 or more                 | 3                          |

### 8.2. Example: retrieving the latest order of every customer

The objective is to display the most recent order of each customer while preserving customers without orders.

```sql
SELECT
    c.CustomerID,
    c.CompanyName,
    o.OrderID,
    o.OrderDate
FROM Customers AS c
OUTER APPLY
(
    SELECT TOP (1)
        o2.OrderID,
        o2.OrderDate
    FROM Orders AS o2
    WHERE o2.CustomerID = c.CustomerID
    ORDER BY
        o2.OrderDate DESC,
        o2.OrderID DESC
) AS o
ORDER BY c.CustomerID;
```

The inner query sorts orders by date in descending order. When orders have the same date, the order identifier provides a secondary sorting criterion.

`TOP (1)` selects the latest order for the current customer.

Every customer appears in the final result, regardless of whether an order exists.

### 8.3. Retrieving the latest order only for customers with orders

If customers without orders must be excluded, `CROSS APPLY` is used instead.

```sql
SELECT
    c.CustomerID,
    c.CompanyName,
    o.OrderID,
    o.OrderDate
FROM Customers AS c
CROSS APPLY
(
    SELECT TOP (1)
        o2.OrderID,
        o2.OrderDate
    FROM Orders AS o2
    WHERE o2.CustomerID = c.CustomerID
    ORDER BY
        o2.OrderDate DESC,
        o2.OrderID DESC
) AS o
ORDER BY c.CustomerID;
```

The two queries differ only in the selected `APPLY` operator, but their treatment of customers without orders is fundamentally different.

Source: pages 21–23.

### 9\. Comparison of JOIN and APPLY operators

The fundamental difference between `JOIN` and `APPLY` is that `APPLY` allows the inner table expression or function to depend directly on the current outer row.

### 9.1. CROSS APPLY versus OUTER APPLY

| Characteristic                   | CROSS APPLY      | OUTER APPLY |
| -------------------------------- | ---------------- | ----------- |
| Comparable JOIN operator         | INNER JOIN       | LEFT JOIN   |
| Correlated inner query           | Supported        | Supported   |
| Table-valued function invocation | Supported        | Supported   |
| TOP-N-per-group                  | Supported        | Supported   |
| Outer rows without inner results | Excluded         | Preserved   |
| Missing inner values             | No resulting row | NULL        |

### 9.2. Choosing the appropriate operator

| Problem                                                                                     | Appropriate operator       |
| ------------------------------------------------------------------------------------------- | -------------------------- |
| Retrieving matching rows without a row-dependent table expression                           | INNER JOIN                 |
| Retrieving TOP N records or invoking a function for each outer row, excluding empty results | CROSS APPLY                |
| Retrieving TOP N records or invoking a function while preserving empty results              | OUTER APPLY                |
| Generating all possible combinations of rows (Cartesian product)                            | CROSS JOIN                 |
| Invoking a table-valued function using parameters from an outer row                         | CROSS APPLY or OUTER APPLY |

Source: pages 21 and 24.

### 10\. APPLY and indexes

The inner query of `CROSS APPLY` or `OUTER APPLY` is logically evaluated for each outer row. Consequently, efficient searching within the inner table is important for overall query performance.

Indexes can significantly improve TOP-N-per-group operations by allowing SQL Server to retrieve matching records in the required order.

### 10.1. Creating a composite nonclustered index

Consider the previous example of retrieving the three highest-freight orders for each customer.

The following index can improve the efficiency of the inner query:

```sql
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID_Freight
ON Orders (CustomerID, Freight DESC)
INCLUDE (OrderDate);
```

The index contains two key columns:

| Column       | Purpose                                            |
| ------------ | -------------------------------------------------- |
| CustomerID   | Locates orders belonging to a specific customer    |
| Freight DESC | Stores matching orders in descending freight order |

The `OrderDate` column is included through the `INCLUDE` clause.

The composite index allows SQL Server to locate a customer's orders with their freight values already arranged in the required order.

The included column makes the index covering for the illustrated query, eliminating the need for additional access to the underlying table.

The `OrderID` column is already available in the index because the nonclustered index stores the clustered key value.

### 10.2. Examining execution performance

After creating the index, the original `CROSS APPLY` query can be executed again.

```sql
SELECT
    c.CustomerID,
    c.CompanyName,
    o.OrderID,
    o.OrderDate,
    o.Freight
FROM Customers c
CROSS APPLY
(
    SELECT TOP 3
        o2.OrderID,
        o2.OrderDate,
        o2.Freight
    FROM Orders o2
    WHERE o2.CustomerID = c.CustomerID
    ORDER BY o2.Freight DESC
) o;
```

The expected execution plan operation is an `Index Seek`.

The recommended procedure for evaluating the index is:

* Examine existing indexes on the `Orders` table using `sys.indexes`.

* Examine the execution plan of the original query using `Ctrl+M`.

* Create the composite nonclustered index.

* Execute the query again.

* Compare the execution plans before and after index creation.

Indexes improve read performance but introduce additional overhead for data modification operations, particularly `INSERT` and `UPDATE`.

Source: page 25.

### 11\. Common mistakes

### 11.1. Missing recursion termination conditions

A recursive CTE without a valid termination condition may continue indefinitely.

The recursive member's `JOIN` condition and filtering logic must be examined carefully to ensure that recursion eventually stops.

The `MAXRECURSION` hint can provide an additional safety limit.

```sql
OPTION (MAXRECURSION 100);
```

### 11.2. Confusing CTEs with views

A CTE exists only within the scope of its defining SQL statement and is not permanently stored in the database.

If query logic must be reused across independent SQL statements, a view or stored procedure should be considered instead.

### 11.3. Using CROSS APPLY instead of OUTER APPLY

If an inner query can return an empty result, `CROSS APPLY` removes the corresponding outer row entirely.

When outer rows must be preserved regardless of whether the inner operation returns data, `OUTER APPLY` should be used.

### 11.4. Using UNION instead of UNION ALL in recursive CTEs

The anchor member and recursive member of a recursive CTE in SQL Server must be connected using `UNION ALL`, rather than `UNION`.

Correct structure:

```sql
WITH RecursiveCTE AS
(
    SELECT ...
    FROM ...
    WHERE ...

    UNION ALL

    SELECT ...
    FROM ...
    JOIN RecursiveCTE ON ...
)
SELECT *
FROM RecursiveCTE;
```

Source: page 26.

### References

\- `SQL_CTE_APPLY.pdf` — T-SQL: Common Table Expressions and APPLY (CROSS APPLY / OUTER APPLY), pages 1–26. Original Armenian lecture material.

Source-faithful essay. Original SQL examples, computational logic and substantive claims have been preserved. Repetitive presentation material has been consolidated, SQL formatting normalized, and no external factual information or independent corrections introduced.

