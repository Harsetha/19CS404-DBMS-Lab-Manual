# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
Insert a new student record with ID 6, Name 'Sneha', Department 'IT', Marks 92 and City 'Chennai'.
```sql
INSERT INTO STUDENT
VALUES (6, 'Sneha', 'IT', 92, 'Chennai');

COMMIT;
```

**Output:**

<img width="497" height="277" alt="image" src="https://github.com/user-attachments/assets/0eacd8e4-9947-4204-8b30-2ee7257d50e0" />



**Question 2**
---
Insert a student record with ID 7, Name 'Rahul', Department 'CSE', Marks 80 and City 'Coimbatore'.
```sql
INSERT INTO STUDENT VALUES (1, 'Arun', 'IT', 85, 'Chennai');
INSERT INTO STUDENT VALUES (2, 'Priya', 'CSE', 90, 'Madurai');
INSERT INTO STUDENT VALUES (3, 'Kumar', 'IT', 75, 'Salem');
INSERT INTO STUDENT VALUES (4, 'Divya', 'ECE', 88, 'Chennai');
INSERT INTO STUDENT VALUES (5, 'Ravi', 'CSE', 65, 'Trichy');

COMMIT;
```

**Output:**

<img width="492" height="278" alt="image" src="https://github.com/user-attachments/assets/084b6740-1684-44a3-a26e-4c57195aca7b" />



**Question 3**
---
Display all records from the STUDENT table.

```sql
SELECT * FROM STUDENT;
```

**Output:**

<img width="1056" height="496" alt="image" src="https://github.com/user-attachments/assets/d930e446-d622-4351-af94-2f0e00e0fa52" />

**Question 4**
---
Display the names and marks of students who scored more than 80.

```sql
SELECT NAME, MARKS
FROM STUDENT
WHERE MARKS > 80;
```

**Output:**

<img width="617" height="242" alt="image" src="https://github.com/user-attachments/assets/623f2cf4-135d-4ce1-9a36-f69c9a0c66db" />


**Question 5**
---
Display all students belonging to the IT department.

```sql
SELECT *
FROM STUDENT
WHERE DEPARTMENT = 'IT';
```

**Output:**

<img width="1040" height="250" alt="image" src="https://github.com/user-attachments/assets/532197da-401d-4999-ad47-47c1e0ff6497" />

**Question 6**
---
Update the marks of student ID 3 to 82.

```sql
UPDATE STUDENT
SET MARKS = 82
WHERE ID = 3;

COMMIT;
```

**Output:**

<img width="678" height="372" alt="image" src="https://github.com/user-attachments/assets/dc832329-1196-426a-89c7-891b3ebab7af" />


**Question 7**
---
Change the city of student ID 5 to Chennai.

```sql
UPDATE STUDENT
SET CITY = 'Chennai'
WHERE ID = 5;

COMMIT;
```

**Output:**

<img width="620" height="372" alt="image" src="https://github.com/user-attachments/assets/6d2889ec-aa23-4f07-a947-e8786ecebcba" />


**Question 8**
---
Delete the student record whose ID is 7.
```sql
DELETE FROM STUDENT
WHERE ID = 7;

COMMIT;
```

**Output:**

<img width="512" height="357" alt="image" src="https://github.com/user-attachments/assets/7bbff8ee-c25b-481c-be7c-69e6ed66b6e6" />

**Question 9**
---
Delete all students who scored less than 70 marks.

```sql
DELETE FROM STUDENT
WHERE MARKS < 70;

COMMIT;
```

**Output:**

<img width="543" height="351" alt="image" src="https://github.com/user-attachments/assets/ca995e33-bf8e-4906-97b0-b71b3941d572" />


**Question 10**
---
Display the names of students who belong to Chennai, arranged in ascending order of marks.

```sql
SELECT NAME, MARKS
FROM STUDENT
WHERE CITY = 'Chennai'
ORDER BY MARKS ASC;
```

**Output:**

<img width="536" height="252" alt="image" src="https://github.com/user-attachments/assets/5eb8e220-b22c-4645-8963-e640072a3b88" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
