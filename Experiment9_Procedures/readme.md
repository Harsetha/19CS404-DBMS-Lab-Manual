# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

---

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### **Procedure**
A PL/SQL **procedure** is a subprogram that performs a specific action. It does not return a value directly but can return values using `OUT` parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
```

To call the procedure

```sql
EXEC procedure_name(arguments);
```

### **Function**
A PL/SQL **function** is a subprogram that returns a single value using the RETURN keyword.

```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

Key Differences:

-A procedure does not return a value, whereas a function must return a value.
-Functions can be called from SQL queries, procedures cannot (in most cases).

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Inside the procedure, compute the square of the input number.
- Use `DBMS_OUTPUT.PUT_LINE` to display the result.
- Call the procedure with a number as input.

**Expected Output:**  
Square of 6 is 36

# program
```
DECLARE
    CURSOR emp_cur IS
        SELECT emp_name, designation FROM employees;
    v_name employees.emp_name%TYPE;
    v_desig employees.designation%TYPE;
    v_count NUMBER := 0;
BEGIN
    OPEN emp_cur;
    LOOP
        FETCH emp_cur INTO v_name, v_desig;
        EXIT WHEN emp_cur%NOTFOUND;
        v_count := v_count + 1;
        DBMS_OUTPUT.PUT_LINE('Name: ' || v_name || ' | Designation: ' || v_desig);
    END LOOP;
    CLOSE emp_cur;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: No employee records found.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Unexpected Error: ' || SQLERRM);
END;
/
```
# output
<img width="487" height="150" alt="image" src="https://github.com/user-attachments/assets/4eb553d7-6486-41ed-8248-c5261b80e8cb" />

---

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a loop to calculate the factorial.
- Return the result using the `RETURN` statement.
- Call the function using a `SELECT` statement or in an anonymous block.

**Expected Output:**  
Factorial of 5 is 120

# program
```
DECLARE
    CURSOR emp_sal_cur (p_min NUMBER, p_max NUMBER) IS
        SELECT emp_name, salary FROM employees
        WHERE salary BETWEEN p_min AND p_max;
    v_name employees.emp_name%TYPE;
    v_sal employees.salary%TYPE;
    v_count NUMBER := 0;
BEGIN
    OPEN emp_sal_cur(50000, 70000);
    LOOP
        FETCH emp_sal_cur INTO v_name, v_sal;
        EXIT WHEN emp_sal_cur%NOTFOUND;
        v_count := v_count + 1;
        DBMS_OUTPUT.PUT_LINE('Name: ' || v_name || ' | Salary: ' || v_sal);
    END LOOP;
    CLOSE emp_sal_cur;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: No employees found in the given salary range.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Unexpected Error: ' || SQLERRM);
END;
/
```
# output
<img width="426" height="117" alt="image" src="https://github.com/user-attachments/assets/0c23f790-9056-4f05-9c5d-21b38de201d2" />

---

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input parameter.
- Use the `MOD` function to check if the number is divisible by 2.
- Display whether it is Even or Odd using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
12 is Even

# program
```
DECLARE
    CURSOR emp_dept_cur IS
        SELECT emp_name, dept_no FROM employees;
    v_count NUMBER := 0;
BEGIN
    FOR rec IN emp_dept_cur LOOP
        v_count := v_count + 1;
        DBMS_OUTPUT.PUT_LINE('Name: ' || rec.emp_name || ' | Dept No: ' || rec.dept_no);
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: No employees found in the table.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Unexpected Error: ' || SQLERRM);
END;
/
```
# output
<img width="447" height="162" alt="image" src="https://github.com/user-attachments/assets/5eb8c03a-b236-4e9d-8410-80f18e78fa2d" />


---

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as parameter.
- Use a loop to reverse the digits of the number.
- Return the reversed number.
- Call the function and display the output.

**Expected Output:**  
Reversed number of 1234 is 4321
```
DECLARE
    CURSOR emp_row_cur IS
        SELECT emp_id, emp_name, designation, salary FROM employees;
    v_emp emp_row_cur%ROWTYPE;
    v_count NUMBER := 0;
BEGIN
    OPEN emp_row_cur;
    LOOP
        FETCH emp_row_cur INTO v_emp;
        EXIT WHEN emp_row_cur%NOTFOUND;
        v_count := v_count + 1;
        DBMS_OUTPUT.PUT_LINE('ID: ' || v_emp.emp_id || ', Name: ' || v_emp.emp_name ||
                             ', Designation: ' || v_emp.designation || ', Salary: ' || v_emp.salary);
    END LOOP;
    CLOSE emp_row_cur;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: No employee records available.');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Unexpected Error: ' || SQLERRM);
END;
/
```
# output

<img width="620" height="155" alt="image" src="https://github.com/user-attachments/assets/ab027a71-2509-4f7a-a92f-067f950a05e9" />

---

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a loop from 1 to 10 to multiply the input number.
- Display the multiplication results using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
Multiplication table of 5:  
5 x 1 = 5  
5 x 2 = 10  
5 x 3 = 15  
...  
5 x 10 = 50

# program
```
DECLARE
    CURSOR emp_upd_cur IS
        SELECT emp_id, emp_name, salary FROM employees
        WHERE dept_no = 10
        FOR UPDATE OF salary;
    v_count NUMBER := 0;
BEGIN
    FOR rec IN emp_upd_cur LOOP
        v_count := v_count + 1;
        UPDATE employees
        SET salary = salary * 1.10
        WHERE CURRENT OF emp_upd_cur;

        DBMS_OUTPUT.PUT_LINE('Updated salary for ' || rec.emp_name || ' (ID: ' || rec.emp_id || ')');
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    COMMIT;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Error: No employees found in the specified department to update.');
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Unexpected Error: ' || SQLERRM);
END;
/
```
# output
<img width="392" height="107" alt="image" src="https://github.com/user-attachments/assets/dbaf4d5e-05eb-478b-ac21-ec6ab1779e32" />


## RESULT
Thus, the PL/SQL programs using procedures and functions were written, compiled, and executed successfully.
