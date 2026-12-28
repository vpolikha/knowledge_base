### Indexing in SQL Server

Source: SQL_INDEXES.pdf, pages 1–36.

### 1\. Introduction to indexing

Indexing is a database mechanism that creates specialized data structures to accelerate data retrieval without requiring a scan of the entire table.

An index maintains an ordered collection of column values together with references to their corresponding data rows.

The principle is similar to a subject index in a book: instead of examining every page, the reader locates the required subject in the index and follows the corresponding reference.

Various data structures can be used to accelerate searching, including:

* Hash tables.

* B-trees.

### 1.1. Purpose of indexing

Indexing provides three fundamental benefits:

| Benefit               | Description                         |
| --------------------- | ----------------------------------- |
| Increased speed       | Reduces query execution time        |
| Resource optimization | Reduces server resource consumption |
| Improved performance  | Provides faster responses to users  |

Source: pages 1–3, 14–15.

### 2\. Physical organization of data in SQL Server

Before examining indexes, it is necessary to understand how SQL Server physically stores data.

Database data is stored in primary (`.mdf`) and secondary (`.ndf`) data files, organized into pages and extents.

### 2.1. Pages

A page is the fundamental unit of data storage and input/output operations in SQL Server.

Each page occupies 8 KB (8192 bytes).

The page structure consists of three principal components:

```text
┌─────────────────────────────┐
│ Page Header                 │
│ 96 bytes                    │
├─────────────────────────────┤
│ Data rows                   │
│                             │
│ Row 1                       │
│ Row 2                       │
│ Row 3                       │
│ ...                         │
│                             │
│ Free space                  │
├─────────────────────────────┤
│ Row Offset Array            │
└─────────────────────────────┘
```

| Component        | Description                                           |
| ---------------- | ----------------------------------------------------- |
| Page header      | Contains system information about the page            |
| Page body        | Contains data rows and available free space           |
| Row offset array | Contains references to the starting positions of rows |

The page header occupies 96 bytes and contains information such as the page number, page type and available free space.

The lecture specifies a page body size of 8060 bytes.

### 2.2. Row offset array

The row offset array is located at the end of the page and stores the starting positions of individual data rows.

Its fundamental characteristics are:

* Entries are arranged in reverse order relative to the sequence of data rows.

* Its size is dynamic and depends on the number of stored rows.

* Each row requires a 2-byte entry.

* Each entry identifies where its corresponding row begins within the page.

* It enables direct access to a row by its row number.

For a page containing rows, the row offset array occupies:

S=2n\\text{ bytes}

### 2.3. Extents

An extent is a collection of eight physically contiguous pages.

Since each page occupies 8 KB, an extent occupies:

8\\times8=64\\text{ KB}

```text
Extent (64 KB)
┌────────┬────────┬────────┬────────┐
│ Page 1 │ Page 2 │ Page 3 │ Page 4 │
├────────┼────────┼────────┼────────┤
│ Page 5 │ Page 6 │ Page 7 │ Page 8 │
└────────┴────────┴────────┴────────┘
          Each page = 8 KB
```

Extents provide a larger organizational unit for database storage allocation.

Source: pages 4–7.

### 3\. Heaps

A heap is a table without an index-based organization of its data rows.

Records within a heap are stored without a predefined ordering.

```text
Page 1           Page 2           Page 3
┌───────────┐    ┌───────────┐    ┌───────────┐
│ 4  John   │    │ 41 Abi    │    │ 40 Alpha  │
│ 17 Zack   │    │ 1  Allen  │    │ 5  Katy   │
│ 3  Aaron  │    │ 29 Frank  │    │ 51 Mel    │
└───────────┘    └───────────┘    └───────────┘
```

### 3.1. Inserting data into a heap

Before inserting a new record into a heap, SQL Server checks whether sufficient free space exists within its allocated pages.

If sufficient space is available, the record is inserted into an existing page.

Otherwise, SQL Server allocates a new extent containing eight pages and stores the record within a newly allocated page.

### 3.2. Index Allocation Map (IAM)

The Index Allocation Map (IAM) maintains information about which extents belong to a particular heap.

SQL Server uses this information to locate the pages containing the heap's data.

When searching an unindexed heap, SQL Server must examine its data pages to identify records satisfying the query conditions.

This operation is called a Table Scan.

```text
SQL Query
    │
    ▼
Index Allocation Map (IAM)
    │
    ▼
Locate allocated pages
    │
    ▼
Scan data pages
    │
    ▼
Return matching rows
```

### 3.3. Example: creating a heap

```sql
CREATE TABLE Customers
(
    Id INT NOT NULL,
    Name VARCHAR(200) NOT NULL,
    Street VARCHAR(200) NOT NULL,
    Code CHAR(3) NOT NULL,
    ZIP VARCHAR(5) NOT NULL,
    City VARCHAR(200) NOT NULL,
    State VARCHAR(200) NOT NULL
);
```

Inserting a record:

```sql
INSERT INTO Customers
(
    Id, Name, Street, Code, ZIP, City, State
)
VALUES
(
    1, 'John', 'Times Square', '1',
    '10001', 'New York', 'New York'
);
```

Retrieving a customer by identifier:

```sql
SELECT *
FROM Customers
WHERE Id = 1;
```

The execution plan demonstrates a `Table Scan` operation because no index is available to locate the required record directly.

### 3.4. Examining heap information

Information about indexes and table organization can be retrieved through the `sys.indexes` system catalog view.

```sql
SELECT
    object_id,
    name,
    index_id,
    type_desc
FROM sys.indexes
WHERE object_id = OBJECT_ID('Customers', 'U');
```

The lecture demonstrates the following result:

| object_id  | name | index_id | type_desc |
| ---------- | ---- | -------- | --------- |
| 1205579333 | NULL | 0        | HEAP      |

The `index_id` value of `0` and the `HEAP` type identify the table as a heap.

### 3.5. Advantages and disadvantages of heaps

| Advantages                      | Disadvantages                                |
| ------------------------------- | -------------------------------------------- |
| Fast row insertion              | Slow data retrieval                          |
| Economical storage organization | Requires scanning data pages                 |
| No index ordering to maintain   | Subsequent pages must be located through IAM |

Source: pages 8–13.

### 4\. Types of indexes

SQL Server distinguishes two principal index types:

* Clustered indexes

* Nonclustered indexes

The fundamental difference between them is their relationship with the underlying data rows.

A clustered index determines the organization of the table's data, whereas a nonclustered index maintains a separate data structure containing references to those rows.

Source: page 16.

### 5\. Clustered indexes

A clustered index organizes the data rows of a table according to the values of its index key.

Its fundamental characteristics are:

* A table can contain only one clustered index.

* It physically reorganizes table rows according to the index key.

* It is commonly associated with primary keys.

* It uses a B-tree structure.

### 5.1. Structure of a clustered index

A clustered index consists of three hierarchical levels.

```text
                    Root Node
                  ┌───────────┐
                  │ Index keys│
                  └─────┬─────┘
                 ┌──────┴──────┐
                 ▼             ▼
          Intermediate    Intermediate
             Node             Node
           ┌──────┐         ┌──────┐
           │ Keys │         │ Keys │
           └──┬───┘         └──┬───┘
           ┌──┴──┐          ┌──┴──┐
           ▼     ▼          ▼     ▼
         Data   Data       Data   Data
         Page   Page       Page   Page

              Leaf level
```

| Level              | Description                                                            |
| ------------------ | ---------------------------------------------------------------------- |
| Root level         | Contains index rows pointing to pages at the next level                |
| Intermediate level | Contains index rows pointing to other intermediate nodes or data pages |
| Leaf level         | Contains the actual table data rows ordered by the index key           |

The defining characteristic of a clustered index is that its leaf level contains the actual table data.

SQL Server traverses the tree structure to locate the required data pages.

### 5.2. Clustered indexes and primary keys

When a primary key is defined, SQL Server automatically creates a clustered index in the scenario described by the lecture.

For example:

```sql
CREATE TABLE EmployeePhoto
(
    EmployeeId INT NOT NULL PRIMARY KEY,
    Photo VARBINARY(MAX)
);
```

The corresponding index appears in the table's `Indexes` folder with a generated name beginning with `PK_`.

### 5.3. Creating a clustered index manually

A clustered index can also be created explicitly using `CREATE CLUSTERED INDEX`.

```sql
CREATE CLUSTERED INDEX CIX_Customers_Name
ON Customers(Name);
```

This index organizes the customer records according to the `Name` column.

The table's index information can be examined using:

```sql
SELECT
    object_id,
    name,
    index_id,
    type_desc
FROM sys.indexes
WHERE object_id = OBJECT_ID('Customers', 'U');
```

The result demonstrated in the lecture is:

| object_id  | name               | index_id | type_desc |
| ---------- | ------------------ | -------- | --------- |
| 1205579333 | CIX_Customers_Name | 1        | CLUSTERED |

The `index_id` value of `1` identifies the clustered index.

### 5.4. Advantages of clustered indexes

Clustered indexes provide efficient searching and direct access to table data.

They are particularly useful for range-based retrieval involving operators such as:

```sql
BETWEEN
>=
<=
```

They also improve the efficiency of operations involving:

```sql
JOIN
WHERE
GROUP BY
```

### 5.5. Disadvantages of clustered indexes

Frequent insertions, deletions and updates, particularly within the middle of an indexed range, can cause fragmentation.

Furthermore, because the clustered index determines the organization of the table's data, only one clustered index can exist per table.

| Advantages                    | Disadvantages                            |
| ----------------------------- | ---------------------------------------- |
| Fast searching                | Potential fragmentation                  |
| Efficient range queries       | Data modification overhead               |
| Efficient joins and filtering | Only one per table                       |
| Direct access to data rows    | Data reorganization during modifications |

Source: pages 17–21.

### 6\. Nonclustered indexes

A nonclustered index is a separate data structure containing indexed column values and references to the corresponding table rows.

Unlike a clustered index, a nonclustered index does not change the physical organization of the underlying table data.

Its fundamental characteristics are:

* A table can contain multiple nonclustered indexes, up to 999.

* It does not physically reorganize the table's data.

* It maintains a separate index structure containing row references.

* It operates similarly to a book index containing references to the original text.

### 6.1. Structure of a nonclustered index

A nonclustered index uses a tree structure whose leaf-level entries reference the underlying data rows.

```text
                 Root Node
                ┌─────────┐
                │Index keys│
                └────┬────┘
                     │
                     ▼
              Intermediate Nodes
                     │
                     ▼
              Index Leaf Level
          ┌──────────┬──────────┐
          │ Key      │ Locator  │
          ├──────────┼──────────┤
          │ Belmont  │ Ref. 1   │
          │ Chicago  │ Ref. 2   │
          │ New York │ Ref. 3   │
          └──────────┴──────────┘
                     │
                     ▼
              Actual table data
```

Unlike a clustered index, the nonclustered index's leaf level does not contain the complete underlying table rows.

The mechanism used to reference those rows depends on the organization of the table.

| Underlying table organization | Row reference                 |
| ----------------------------- | ----------------------------- |
| Table with a clustered index  | Clustered index key value     |
| Heap                          | Physical Row Identifier (RID) |

A Row Identifier (RID) is a physical reference to a data row within a heap.

Consequently, retrieving data through a nonclustered index may involve two stages:

* Search the nonclustered index.

* Follow the corresponding reference to retrieve the actual table row.

### 6.2. Creating a nonclustered index

```sql
CREATE NONCLUSTERED INDEX ncix_Customers_City
ON Customers(City ASC);
```

The indexed values can be organized in ascending (`ASC`) or descending (`DESC`) order.

The table's indexes can be examined using:

```sql
SELECT
    object_id,
    name,
    index_id,
    type_desc
FROM sys.indexes
WHERE object_id = OBJECT_ID('Customers', 'U');
```

The lecture demonstrates the following result:

| object_id  | name                | index_id | type_desc    |
| ---------- | ------------------- | -------- | ------------ |
| 1205579333 | CIX_Customers_Name  | 1        | CLUSTERED    |
| 1205579333 | ncix_Customers_City | 3        | NONCLUSTERED |

Both indexes coexist within the same table.

The clustered index organizes the actual data according to `Name`, while the nonclustered index provides an independent search structure based on `City`.

### 7\. Covering indexes and INCLUDE

The `INCLUDE` clause allows additional columns to be stored within a nonclustered index without making them part of the index key.

Included columns do not participate in index ordering or searching, but allow the index to cover additional queries.

### 7.1. Searching without INCLUDE

Consider the following index:

```sql
CREATE NONCLUSTERED INDEX ncix_Customers_City
ON Customers(City);
```

And the following query:

```sql
SELECT State
FROM Customers
WHERE City = 'Belmont';
```

SQL Server can use the index to locate customers whose city is Belmont.

However, because the index does not contain the `State` column, SQL Server must perform an additional operation to retrieve that value from the underlying table.

```text
Search index by City
         │
         ▼
Locate matching row reference
         │
         ▼
Access underlying table
         │
         ▼
Retrieve State
```

### 7.2. Searching with INCLUDE

The index can instead be defined as follows:

```sql
CREATE NONCLUSTERED INDEX ncix_Customers_City
ON Customers(City)
INCLUDE (State);
```

The index now contains both the searchable `City` key and the additional `State` value.

```text
Search index by City
         │
         ▼
Retrieve State directly from index
```

The additional access to the underlying table is no longer necessary.

An index containing all the information required by a particular query is called a covering index.

### 7.3. Key columns versus included columns

| Characteristic                        | Key columns | Included columns |
| ------------------------------------- | ----------- | ---------------- |
| Participate in index ordering         | Yes         | No               |
| Participate in index searching        | Yes         | No               |
| Store values required by queries      | Yes         | Yes              |
| Can eliminate additional table access | Yes         | Yes              |

### 7.4. Advantages and disadvantages of nonclustered indexes

| Advantages                          | Disadvantages                           |
| ----------------------------------- | --------------------------------------- |
| Faster data retrieval               | Additional storage requirements         |
| Multiple indexes per table          | Reduced DML performance                 |
| Covering indexes through INCLUDE    | Potential two-stage retrieval           |
| Does not reorganize underlying data | Dependency on clustered index structure |

Changes to the clustered index structure may require rebuilding the dependent nonclustered indexes.

Source: pages 22–26.

### 8\. Clustered versus nonclustered indexes

| Characteristic            | Clustered index                                   | Nonclustered index                           |
| ------------------------- | ------------------------------------------------- | -------------------------------------------- |
| Maximum number per table  | 1                                                 | 999                                          |
| Data organization         | Reorganizes table data according to the index key | Does not change underlying data organization |
| Structure                 | B-tree and actual data pages                      | B-tree and row references                    |
| Leaf level                | Actual data rows                                  | Index entries and row locators               |
| SELECT performance        | Fast, direct access                               | Fast, potentially two-stage access           |
| INSERT/UPDATE performance | Slower due to data reorganization                 | Comparatively faster                         |
| Typical creation          | Automatically through primary key or manually     | Manually through CREATE INDEX                |
| INCLUDE support           | No                                                | Yes                                          |

The primary distinction is that a clustered index determines the organization of the actual table data, whereas a nonclustered index provides an additional independent access path.

Source: page 27.

### 9\. Practical comparison using execution plans

The following example demonstrates the differences between heap access, clustered index access and nonclustered index access.

### 9.1. Creating the example table

```sql
CREATE TABLE Orders
(
    OrderID INT,
    CustomerID NVARCHAR(50),
    OrderDate DATE,
    Status NVARCHAR(20),
    TotalAmount DECIMAL(10,2)
);
```

Inserting sample data:

```sql
INSERT INTO Orders
VALUES
    (1, 'ALFKI', '2025-01-01', 'Shipped', 100.00),
    (2, 'BONAP', '2025-01-02', 'Pending', 200.00),
    (3, 'ALFKI', '2025-01-03', 'Shipped', 150.00);
```

### 9.2. Query execution without indexes

```sql
SELECT OrderDate, Status
FROM Orders
WHERE CustomerID = 'ALFKI';
```

Expected result:

| OrderDate  | Status  |
| ---------- | ------- |
| 2025-01-01 | Shipped |
| 2025-01-03 | Shipped |

Because the table is initially a heap, the execution plan demonstrates a `Table Scan`.

SQL Server examines the table's rows to identify records satisfying the condition.

The execution plan can be enabled in SQL Server Management Studio using `Ctrl+M`.

### 9.3. Query execution with a clustered index

Create a clustered index on `OrderID`:

```sql
CREATE CLUSTERED INDEX CIX_Orders_ID
ON Orders(OrderID);
```

Retrieve a specific order:

```sql
SELECT OrderDate, Status
FROM Orders
WHERE OrderID = 2;
```

Expected result:

| OrderDate  | Status  |
| ---------- | ------- |
| 2025-01-02 | Pending |

The execution plan demonstrates a `Clustered Index Seek`.

Instead of scanning the entire table, SQL Server traverses the clustered index to locate the required record.

### 9.4. Query execution with a nonclustered index

Create a nonclustered index on `CustomerID`:

```sql
CREATE NONCLUSTERED INDEX IX_Orders_CustomerID
ON Orders(CustomerID);
```

Execute the original customer-based query:

```sql
SELECT OrderDate, Status
FROM Orders
WHERE CustomerID = 'ALFKI';
```

The execution plan illustrated in the lecture demonstrates a nonclustered `Index Seek`.

The index allows SQL Server to locate records corresponding to the specified customer identifier.

### 9.5. Comparison of execution operations

| Operation                 | Description                                                 |
| ------------------------- | ----------------------------------------------------------- |
| Table Scan                | Examines table data to locate matching rows                 |
| Clustered Index Seek      | Traverses the clustered index to locate actual data rows    |
| Index Seek (Nonclustered) | Traverses a separate index to locate matching index entries |

```text
Table Scan
    Page 1 → Page 2 → Page 3 → Page 4
       Examine rows to find matches

Clustered Index Seek
    Root → Intermediate → Data Page
       Direct access through index keys

Nonclustered Index Seek
    Root → Index Leaf → Row Reference
       Access through a separate index
```

Source: pages 28–30.

### 10\. Index management

Indexes are accessible through the `Indexes` folder of the corresponding table in SQL Server Management Studio.

For example:

```text
dbo.Orders
├── Columns
├── Keys
├── Constraints
├── Triggers
├── Indexes
│   ├── CIX_Orders_ID (Clustered)
│   └── IX_Orders_CustomerID (Nonclustered)
└── Statistics
```

### 10.1. Removing an index

Indexes are removed using the `DROP INDEX` statement.

General syntax:

```sql
DROP INDEX IndexName ON TableName;
```

Example:

```sql
DROP INDEX IX_Orders_CustomerID
ON Orders;
```

This removes the specified nonclustered index from the `Orders` table.

Source: page 31.

### 11\. Index fragmentation and maintenance

Frequent insertions, updates and deletions can cause index fragmentation, reducing the efficiency of index structures.

SQL Server provides two principal operations for maintaining indexes:

* `REBUILD`

* `REORGANIZE`

### 11.1. Rebuilding an index

The `REBUILD` operation completely reconstructs the index.

According to the lecture's maintenance guidelines, rebuilding is recommended when fragmentation exceeds 30%.

```sql
ALTER INDEX IX_Orders_CustomerID
ON Orders REBUILD;
```

Rebuilding provides a more comprehensive restoration of the index structure.

### 11.2. Reorganizing an index

The `REORGANIZE` operation performs a lighter reorganization of the existing index structure.

It is recommended when fragmentation is between 5% and 30%.

```sql
ALTER INDEX IX_Orders_CustomerID
ON Orders REORGANIZE;
```

Reorganization requires fewer resources than complete reconstruction.

### 11.3. Rebuilding all indexes on a table

All indexes belonging to a particular table can be rebuilt using:

```sql
ALTER INDEX ALL
ON Orders REBUILD;
```

### 11.4. Maintenance thresholds

| Fragmentation | Recommended operation |
| ------------- | --------------------- |
| 5–30%         | REORGANIZE            |
| Above 30%     | REBUILD               |

### 11.5. Examining index fragmentation

SQL Server provides the `sys.dm_db_index_physical_stats` dynamic management function for retrieving information about the physical condition of indexes.

The following query examines fragmentation for indexes belonging to the `Orders` table:

```sql
SELECT
    avg_fragmentation_in_percent,
    index_id
FROM sys.dm_db_index_physical_stats
(
    DB_ID(),
    OBJECT_ID('Orders'),
    NULL,
    NULL,
    'LIMITED'
);
```

The `avg_fragmentation_in_percent` column represents the average fragmentation percentage of the corresponding index.

A more comprehensive query can retrieve table names, index names and fragmentation percentages across the current database.

```sql
SELECT
    OBJECT_NAME(s.object_id) AS TableName,
    i.name AS IndexName,
    s.avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats
(
    DB_ID(),
    NULL,
    NULL,
    NULL,
    'LIMITED'
) s
JOIN sys.indexes i
    ON s.object_id = i.object_id
    AND s.index_id = i.index_id
WHERE s.avg_fragmentation_in_percent > 0
ORDER BY s.avg_fragmentation_in_percent DESC;
```

This query combines physical index statistics with the `sys.indexes` catalog view and sorts fragmented indexes in descending order of fragmentation.

The results can be used to determine which indexes require rebuilding or reorganization.

Source: pages 32–33.

### 12\. When to avoid indexes

Although indexes accelerate data retrieval, their creation is not beneficial in every situation.

The lecture identifies four situations in which indexes should be avoided.

| Situation                           | Reason                                                     |
| ----------------------------------- | ---------------------------------------------------------- |
| Small tables                        | Indexing may provide insufficient retrieval benefits       |
| Frequently updated tables           | Index maintenance introduces additional overhead           |
| Columns containing many NULL values | Such columns are considered unsuitable indexing candidates |
| Frequently modified columns         | Changes require repeated index maintenance                 |

Index creation must therefore be based on the characteristics of the table and its expected workload.

Source: page 34.

### 13\. Guidelines for effective indexing

### 13.1. Create indexes based on query analysis

Indexes should be designed according to actual query requirements.

Particular attention should be given to columns frequently used in:

```sql
WHERE
JOIN
ORDER BY
GROUP BY
```

Indexes should not be created arbitrarily or without a specific performance objective.

### 13.2. Select an appropriate clustered index

Clustered index keys should preferably be unique and stable.

Integer identifier columns, particularly those using `IDENTITY` or similar values, are considered suitable candidates.

For example:

```sql
CREATE TABLE Customers
(
    CustomerID INT IDENTITY(1,1) PRIMARY KEY,
    CustomerName NVARCHAR(100)
);
```

Because each table can contain only one clustered index, its key must be selected carefully.

### 13.3. Optimize nonclustered indexes

The `INCLUDE` clause should be used when appropriate to create covering indexes.

Covering indexes reduce the need for additional access to underlying table rows by storing all the values required by particular queries.

### 13.4. Maintain indexes periodically

Indexes require periodic maintenance to preserve their effectiveness.

Maintenance operations include rebuilding fragmented indexes, reorganizing existing index structures and removing unused indexes.

### 13.5. Maintain a balance between reading and writing

Every additional index introduces a trade-off between data retrieval performance and data modification performance.

Indexes accelerate reading but introduce additional work during writing because the corresponding index structures must also be maintained.

| Operation | Effect of additional indexes   |
| --------- | ------------------------------ |
| SELECT    | Improved retrieval performance |
| INSERT    | Additional index maintenance   |
| UPDATE    | Additional index maintenance   |
| DELETE    | Additional index maintenance   |
| Storage   | Increased space requirements   |

The optimal number of indexes depends on the ratio between read and write operations.

A database primarily used for retrieving information can benefit from more indexes, whereas a database experiencing frequent modifications requires a more careful indexing strategy.

After creating new indexes, query execution performance should be examined to determine whether the intended improvement has been achieved.

Source: pages 35–36.

### 14\. Summary of principal concepts

| Concept            | Definition                                           |
| ------------------ | ---------------------------------------------------- |
| Page               | Fundamental 8 KB storage and I/O unit                |
| Page header        | 96-byte structure containing page metadata           |
| Row offset array   | Array of 2-byte references to individual rows        |
| Extent             | Eight contiguous pages totaling 64 KB                |
| Heap               | Table without index-based row organization           |
| IAM                | Map identifying allocated extents                    |
| Index              | Specialized structure accelerating data retrieval    |
| Clustered index    | Index whose leaf level contains actual table data    |
| Nonclustered index | Separate index structure referencing table rows      |
| RID                | Physical reference to a row within a heap            |
| Covering index     | Index containing all information required by a query |
| INCLUDE            | Adds non-key columns to a nonclustered index         |
| Table Scan         | Searches table data by scanning rows                 |
| Index Seek         | Locates matching entries through an index structure  |
| Fragmentation      | Disruption of efficient index organization           |
| REBUILD            | Complete reconstruction of an index                  |
| REORGANIZE         | Lightweight reorganization of an index               |

### References

\- `SQL_INDEXES.pdf` — Indexing in SQL Server, pages 1–36. Original Armenian lecture material.

Source-faithful essay. Original SQL examples, storage structures, numerical values, maintenance thresholds and substantive claims have been preserved. Repetitive material has been consolidated, diagrams reconstructed in plain text, and SQL formatting normalized. The lecture's claims and recommendations have not been independently verified or corrected.

