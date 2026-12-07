# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Create a new table named item with the following specifications and constraints:
item_id as TEXT and as primary key.
item_desc as TEXT.
rate as INTEGER.
icom_id as TEXT with a length of 4.
icom_id is a foreign key referencing com_id in the company table.
The foreign key should cascade updates and deletes.
item_desc and rate should not accept NULL.
For example:

Test	Result
INSERT INTO item VALUES("ITM5","Charlie Gold",700,"COM4");
UPDATE company SET com_id='COM5' WHERE com_id='COM4';
SELECT * FROM item;
item_id     item_desc     rate        icom_id
----------  ------------  ----------  ----------
ITM5        Charlie Gold  700         COM5


```sql
create table item(
    item_id text primary key,
    item_desc text not null,
    rate integer not null,
    icom_id text(4),
    foreign key(icom_id) references company(com_id)
         on update cascade
         on delete cascade
);
```

**Output:**

<img width="782" height="345" alt="image" src="https://github.com/user-attachments/assets/4f8e1b2b-3cce-4d83-8d89-1c1611c9a622" />


**Question 2**
---
Write a SQL Query  to Rename attribute "name" to "first_name"  and add mobilenumber as number ,DOB as Date,State as varchar(30) in the table Companies. 

For example:

Test	Result
pragma table_info('Companies');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          int         0                       0
1           first_name  varchar(50  0                       0
2           address     text        0                       0
3           email       varchar(50  0                       0
4           phone       varchar(10  0                       0
5           mobilenumb  number      0                       0
6           DOB         Date        0                       0
7           State       varchar(30  0                       0


```sql
alter table Companies rename column name to first_name;
alter table Companies add column mobilenumb  number;
alter table Companies add column DOB Date;
alter table Companies add column State varchar(30);
```

**Output:**

<img width="775" height="397" alt="image" src="https://github.com/user-attachments/assets/0d27bb1f-fc86-41c0-84fb-834fef266d01" />


**Question 3**
---
Insert the below data into the Student_details table, allowing the Subject and MARKS columns to take their default values.

RollNo      Name          Gender      
----------  ------------  ----------  
204         Samuel Black  M          

Note: The Subject and MARKS columns will use their default values.
 
For example:

Test	Result
SELECT RollNo, Name, Gender 
FROM Student_details 
WHERE RollNo = 204;


RollNo      Name          Gender
----------  ------------  ----------
204         Samuel Black  M


```sql
insert into Student_details(RollNo, Name, Gender)
values (204, 'Samuel Black', 'M');
```

**Output:**

<img width="805" height="241" alt="image" src="https://github.com/user-attachments/assets/958fd390-9542-48c7-858a-2b1c5b7e0d5a" />

**Question 4**
---
Create a new table named orders with the following specifications:
ord_id as TEXT with a length of 4.
item_id as TEXT.
ord_date as DATE.
ord_qty as INTEGER.
cost as INTEGER.
The primary key is a composite key consisting of item_id and ord_date.
ord_id and item_id should not accept NULL
For example:

Test	Result
INSERT INTO orders (ord_id, item_id, ord_date, ord_qty, cost) VALUES ('O001', 'I001', '2023-08-01', 10, 100);
SELECT * FROM orders;
ord_id      item_id     ord_date    ord_qty     cost
----------  ----------  ----------  ----------  ----------
O001        I001        2023-08-01  10           100

```sql
create table orders(
     ord_id text(4) not null check(length(ord_id)<=4),
     item_id text not null,
     ord_date DATE,
     ord_qty integer,
     cost integer,
     primary key (item_id, ord_date)
);
```

**Output:**

<img width="1155" height="211" alt="image" src="https://github.com/user-attachments/assets/f8e473c1-f7be-4fd1-a56b-7e7bbd1498f6" />

**Question 5**
---
Create a table named ProjectAssignments with the following constraints:
AssignmentID as INTEGER should be the primary key.
EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
ProjectID as INTEGER should be a foreign key referencing Projects(ProjectID).
AssignmentDate as DATE should be NOT NULL.
For example:

Test	Result
INSERT INTO ProjectAssignments (AssignmentID, EmployeeID, ProjectID, AssignmentDate) VALUES (2, 99, 1, '2024-01-03');
Error: FOREIGN KEY constraint failed

```sql
create table ProjectAssignments(
   AssignmentID integer primary key,
   EmployeeID integer,
   ProjectID integer,
   AssignmentDate DATE not null,
   foreign key (EmployeeID) references Employees(EmployeeID),
   foreign key(ProjectID) references Projects(ProjectID)
);
```

**Output:**

<img width="1185" height="167" alt="image" src="https://github.com/user-attachments/assets/3c604527-b928-4766-82df-df8aeaf06922" />

**Question 6**
---
Create a table named Locations with the following columns:

LocationID as INTEGER
LocationName as TEXT
Address as TEXT
For example:

Test	Result
pragma table_info('Locations');
cid       name             type        notnull     dflt_value  pk
--------  ---------------  ----------  ----------  ----------  ----------
0         LocationID       INTEGER     0                       0
1         LocationName     TEXT        0                       0
2         Address          TEXT        0                       0


```sql
create table Locations(
  LocationID INTEGER,
  LocationName TEXT,
  Address TEXT
);
```

**Output:**

<img width="1035" height="216" alt="image" src="https://github.com/user-attachments/assets/8112fc9a-9cb3-4ccd-98a0-bc5ff4acb573" />


**Question 7**
---
Create a table named Products with the following constraints:
ProductID as INTEGER should be the primary key.
ProductName as TEXT should be unique and not NULL.
Price as REAL should be greater than 0.
StockQuantity as INTEGER should be non-negative.
For example:

Test	Result
INSERT INTO Products (ProductID, ProductName, Price, StockQuantity) VALUES (1, 'Laptop', 999.99, 10);
select * from Products;
ProductID   ProductName  Price       StockQuantity
----------  -----------  ----------  -------------
1           Laptop       999.99      10

```sql
CREATE TABLE Products(
   ProductID INTEGER PRIMARY KEY,
   ProductName TEXT UNIQUE NOT NULL,
   Price REAL CHECK (Price>0),
   StockQuantity INTEGER CHECK(StockQuantity>=0)
);
```

**Output:**

<img width="1205" height="167" alt="image" src="https://github.com/user-attachments/assets/64725aa7-7e17-4057-a477-3c477ed5c9c6" />


**Question 8**
---
Write an SQL command can to add a column named email of type TEXT to the customers table

 

For example:

Test	Result
pragma table_info('Customers');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          integer     0                       0
1           name        text        0                       0
2           email       TEXT        0                       0


```sql
ALTER TABLE Customers ADD COLUMN email TEXT;
```

**Output:**

<img width="878" height="167" alt="image" src="https://github.com/user-attachments/assets/0b534b82-156a-4afb-9dca-9628179c515a" />


**Question 9**
---
In the Products table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

ProductID   Name              Category    Price       Stock
----------  ---------------   ----------  ----------  ----------
106         Fitness Tracker   Wearables
107         Laptop            Electronics  999.99      50
108         Wireless Earbuds  Accessories              100
 

For example:

Test	Result
SELECT * FROM Products;
ProductID   Name             Category    Price       Stock
----------  ---------------  ----------  ----------  ----------
106         Fitness Tracker  Wearables
107         Laptop           Electronic  999.99      50
108         Wireless Earbud  Accessorie              100


```sql
INSERT INTO Products(ProductID, Name, Category, Price, Stock)
VALUES(106, 'Fitness Tracker', 'Wearables','', '');
INSERT INTO Products(ProductID, Name, Category, Price, Stock)
VALUES(107, 'Laptop', 'Electronics', 999.99, 50);
INSERT INTO Products(ProductID, Name, Category, Price, Stock)
VALUES(108, 'Wireless Earbuds', 'Accessories','',100);
```

**Output:**

<img width="787" height="172" alt="image" src="https://github.com/user-attachments/assets/15d932f7-2641-4090-9129-8b207cd94a92" />


**Question 10**
---
Insert all customers from Old_customers into Customers

Table attributes are CustomerID, Name, Address, Email

For example:

Test	Result
select * from Customers;
CustomerID  Name             Address         Email
----------  ---------------  --------------  ---------------------
301         Michael Johnson  123 Elm Street  michael.j@example.com
302         Sarah Lee        456 Oak Avenue  sarah.lee@example.com
303         David Wilson     789 Pine Road   david.w@example.com


```sql
INSERT INTO Customers (CustomerID, Name, Address, Email)
SELECT CustomerID, Name, Address, Email
FROM Old_customers;
```

**Output:**

<img width="1070" height="340" alt="image" src="https://github.com/user-attachments/assets/c2abf575-1889-4c24-88d2-63fc71ce22ef" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
