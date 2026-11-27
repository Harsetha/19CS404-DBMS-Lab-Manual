# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY
In SQL, aggregate functions and grouping clauses allow you to perform calculations across sets of rows and return a single summary value or grouped summary rows:
•	Aggregate Functions: Built-in functions that operate on a column or set of rows and return a single value (ignoring NULLs except for COUNT(*)):
o	COUNT(*) / COUNT(column): Returns the total number of rows or non-null values in a column.
o	SUM(column): Calculates the total sum of numeric values.
o	AVG(column): Computes the arithmetic mean of numeric values.
o	MIN(column) / MAX(column): Finds the smallest or largest value in a column.
•	GROUP BY Clause: Groups rows that share identical values in specified columns into summary rows (for example, grouping employees by department or students by course) so aggregate functions can be applied to each group independently. Any non-aggregated column in the SELECT list must appear in the GROUP BY clause.
•	HAVING Clause: Filters groups after GROUP BY and aggregate functions have been evaluated, unlike WHERE, which filters individual rows before grouping takes place.
•	Logical Query Execution Order: Understanding how SQL evaluates clauses helps prevent syntax or logic errors:
1.	FROM / JOIN
2.	WHERE (row-level filtering)
3.	GROUP BY (forming groups)
4.	HAVING (group-level filtering)
5.	SELECT (projecting columns and aggregates)
6.	ORDER BY (sorting output)

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
1. How many prescriptions were written in each frequency category (e.g., once daily, twice daily)?
Sample tablePrescriptions Table

<img width="1080" height="153" alt="image" src="https://github.com/user-attachments/assets/7ee6b404-37f6-4659-9aa2-168fcc9650e1" />

For example:
Result
Frequency      TotalPrescriptions
-------------  ------------------
Every 3 weeks  1
Every 6 hours  1
Once           1
Once daily     4
Once daily at  1
Pending        1
Twice daily    1


```sql
Answer:
select Frequency,
    count (* )as TotalPrescriptions
from prescriptions
group by Frequency;

```

**Output:**

<img width="502" height="315" alt="image" src="https://github.com/user-attachments/assets/a8bea666-e75d-4ca1-8ba3-a852e500d9d8" />


**Question 2**
---

2.What is the average dosage prescribed for each medication?
Sample tablePrescriptions Table

<img width="1175" height="167" alt="image" src="https://github.com/user-attachments/assets/cd7e09b0-5ef5-4c4e-872a-4aeeca1f8205" />

For example:
Result
Medication     AvgDosage
-------------  ----------
Ciprofloxacin  500.0
Doxorubicin    60.0
Ibuprofen      400.0
Levothyroxine  50.0
Lisinopril     10.0
MMR            0.5
Pending        0.0
Prenatal vita  1.0
Sertraline     50.0
Topiramate     25.0

```sql
select 
Medication,
 AVG(CAST(TRIM(DOSAGE)AS REAL))as AvgDosage
from Prescriptions

```

**Output:**

<img width="571" height="675" alt="image" src="https://github.com/user-attachments/assets/11b2b01b-4710-4dfd-bfe6-3ee5c3af64e6" />


**Question 3**
---
What is the total number of appointments scheduled by each doctor?
For example:
Sample table:Appointments Table

<img width="940" height="153" alt="image" src="https://github.com/user-attachments/assets/efad873b-95e8-42f2-aa72-920b201d3cdc" />

```sql
select 
  DoctorID,
  COUNT (*) AS TotalAppointments
from Appointments
group by DoctorID;

```

**Output:**

<img width="771" height="651" alt="image" src="https://github.com/user-attachments/assets/34ef6c26-6a69-4aac-9960-1a961ba14702" />


**Question 4**
---
. Write a SQL query to  find the average salary of all employees?
Table: employee
name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 
For example:
Result
Average_Salary
--------------
1568750.0

Result
DoctorID    TotalAppointments
----------  -----------------
1           1
2           3
5           3
9           2
10          1

```sql
select AVG(income) as Average_Salary
from employee;

```

**Output:**

<img width="603" height="337" alt="image" src="https://github.com/user-attachments/assets/73989c22-0c95-4755-9f12-99fe929daa71" />


**Question 5**
---
Write a SQL query to find the minimum purchase amount.
Sample table: orders
ord_no      purch_amt   ord_date    customer_id  salesman_id
----------  ----------  ----------  -----------  -----------
70001       150.5       2012-10-05  3005         5002
70009       270.65      2012-09-10  3001         5005
70002       65.26       2012-10-05  3002         5001
 
For example:

Result
MINIMUM
----------
65.26

```sql
select min(purch_amt) as MINIMUM
from orders;

```

**Output:**

<img width="453" height="339" alt="image" src="https://github.com/user-attachments/assets/449082df-be9c-4e82-a08d-72146fb98aae" />


**Question 6**

Write a SQL query to find What is the age difference between the youngest and oldest employee in the company.
Table: employee
name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER

For example:
Result
age_difference
--------------
13

```sql
select max(age)-min(age) as age_difference
from employee;

```

**Output:**

<img width="546" height="352" alt="image" src="https://github.com/user-attachments/assets/d34b505f-9ac4-44fc-a249-7d6814073cf6" />


**Question 7**
---
Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.
Sample table: customer
<img width="820" height="169" alt="image" src="https://github.com/user-attachments/assets/6b256b38-4a67-4cd4-a0d8-d0f64b6aff89" />
For example:
Result
COUNT
----------
9

```sql
select count(*) as COUNT
from customer
where city <> 'Noida';

```

**Output:**

<img width="454" height="346" alt="image" src="https://github.com/user-attachments/assets/77ffd6eb-841c-4937-8f13-75aa4dff8557" />


**Question 8**
---
Write the SQL query that achieves the grouping of data by city, calculates the average income for each city, and includes only those cities where the average income is greater than 500,000.
Sample table: employee
<img width="940" height="200" alt="image" src="https://github.com/user-attachments/assets/b39aa1be-c7be-4c6f-a8d6-517e6a6f42c7" />
For example:
Result
city        AVG(income)
----------  -----------
Arizona     1000000.0
California  2650000.0
Florida     2675000.0


```sql
select city, AVG(income)
from employee
group by city
having AVG(income) > 500000;

```

**Output:**

<img width="619" height="380" alt="image" src="https://github.com/user-attachments/assets/df7bcef4-5e43-4151-b999-1a64f1b71c80" />


**Question 9**
---
Write the SQL query that achieves the selection of category and calculates the sum of the product of price and category ID as Revenue for each category from the "products" table, and includes only those products where the total revenue is greater than 25.
Sample table: products
<img width="940" height="204" alt="image" src="https://github.com/user-attachments/assets/292dd4e6-02b2-482a-a1bf-8abdab64b584" />
 
For example:
Result
category_id  Revenue
-----------  ----------
1            49.5
2            126
3            79.44



```sql
select category_id, SUM(price * category_id) as Revenue
from products
group by category_id
having SUM (price * category_id)>25;

```

**Output:**

<img width="600" height="384" alt="image" src="https://github.com/user-attachments/assets/000176f5-9810-45a9-a328-796fe7326448" />


**Question 10**
---
Write the SQL query that accomplishes the selection of average price for each category from the "products" table and includes only those products where the average price falls between 10 and 15.
Sample table: products
<img width="940" height="204" alt="image" src="https://github.com/user-attachments/assets/6f39bf54-aaa7-4621-98ec-ec8693078803" />
For example:
Result
category_id  AVG(Price)
-----------  ----------
1            12.375


```sql
select category_id, AVG(Price)
from products
group by category_id
having AVG(price) between 10 and 15;

```

**Output:**

<img width="682" height="377" alt="image" src="https://github.com/user-attachments/assets/11b500b6-2bbb-477b-a0a5-7d202e6d6f30" />

<img width="1019" height="444" alt="image" src="https://github.com/user-attachments/assets/5173e8cd-4e32-4c7c-a545-2814c1a9b946" />

# RESULT:
SQL queries using aggregate functions (COUNT, SUM, AVG, MIN, MAX), the GROUP BY clause, and the HAVING clause were successfully written, executed, and verified to group records and filter aggregated data as required.




## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
