# Experiment 7: PL/SQL – Variables, Control Structures and Loops

## AIM
To write and execute simple PL/SQL programs using variables, loops, and conditional statements.


## THEORY

PL/SQL, which stands for Procedural Language extensions to the Structured Query Language (SQL). It is a combination of SQL along with the procedural features of programming languages.

**Syntax:**
```sql
DECLARE 
   <declarations section> 
BEGIN 
   <executable command(s)>
EXCEPTION 
   <exception handling> 
END;
```

### Basic Components of PL/SQL Block:
- DECLARE: Section to declare variables and constants.
- BEGIN: The execution section that contains PL/SQL statements.
- EXCEPTION: Handles errors or exceptions that occur in the program.
- END: Marks the end of the PL/SQL block.

# PL/SQL Programs – Steps and Expected Output

## 1. Write a PL/SQL program to find the Greatest of Two Numbers

### Steps:
- Declare two numeric variables and initialize them.
- Use an `IF` statement to compare the values.
- Display the greater number using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
Greater number is: 80

# program 
```
DECLARE
    a NUMBER := 50;
    b NUMBER := 80;
BEGIN
    IF a > b THEN
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || a);
    ELSE
        DBMS_OUTPUT.PUT_LINE('Greater number is: ' || b);
    END IF;
END;
/
```

# output
<img width="370" height="146" alt="image" src="https://github.com/user-attachments/assets/705c7383-8cac-457f-9a8b-a30c9c51e376" />

---

## 2. Write a PL/SQL program to Calculate Sum of First N Natural Numbers

### Steps:
- Declare a variable `n` and assign a value (e.g., 10).
- Initialize a `sum` variable to 0.
- Use a `WHILE` loop to iterate from 1 to `n`, adding each number to the sum.
- Display the result using `DBMS_OUTPUT.PUT_LINE`.

**Expected Output:**  
Sum of first 10 natural numbers is: 55

# program
```
DECLARE
    n   NUMBER := 10;
    i   NUMBER := 1;
    sum_val NUMBER := 0;
BEGIN
    WHILE i <= n LOOP
        sum_val := sum_val + i;
        i := i + 1;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('Sum of first ' || n || ' natural numbers is: ' || sum_val);
END;
/
```
# output

<img width="542" height="115" alt="image" src="https://github.com/user-attachments/assets/b95c43f9-2741-403b-9734-f0f20e322a35" />

---

## 3. Write a PL/SQL program to generate Fibonacci series

### Steps:
- Declare the variable `n` to indicate how many terms to generate.
- Initialize the first two Fibonacci numbers (0 and 1).
- Use a loop to generate the next terms using the formula `c = a + b`.
- Print each term in the series.

**Expected Output:**  
n = 7  
Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8

# program
```
DECLARE
    n   NUMBER := 7;
    a   NUMBER := 0;
    b   NUMBER := 1;
    c   NUMBER;
    res VARCHAR2(200);
BEGIN
    res := a || ', ' || b;

    FOR i IN 3..n LOOP
        c := a + b;
        res := res || ', ' || c;
        a := b;
        b := c;
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('n = ' || n || ' Fibonacci sequence: ' || res);
END;
/
```
# output

<img width="473" height="100" alt="image" src="https://github.com/user-attachments/assets/1860614d-8a0b-492e-8ef8-2fbe8d4770da" />

---

## 4. Write a PL/SQL Program to display the number in Reverse Order

### Steps:
- Declare a variable `n` and assign a value (e.g., 1535).
- Use a loop to extract each digit using modulo and reverse the number.
- Display the reversed number.

**Expected Output:**  
n = 1535  
Reversed number is 5351

# program
```
DECLARE
    n    NUMBER := 1535;
    temp NUMBER;
    rev  NUMBER := 0;
    rem  NUMBER;
BEGIN
    temp := n;

    WHILE temp > 0 LOOP
        rem := MOD(temp, 10);
        rev := (rev * 10) + rem;
        temp := TRUNC(temp / 10);
    END LOOP;

    DBMS_OUTPUT.PUT_LINE('n = ' || n || ' Reversed number is ' || rev);
END;
/
```
# output
<img width="510" height="116" alt="image" src="https://github.com/user-attachments/assets/eb4e3f8a-83c9-4f84-ad40-6be3381969ae" />


---

## 5. Write a PL/SQL program to find the largest of three numbers

### Steps:
- Declare three numeric variables `a`, `b`, and `c`.
- Use nested `IF-ELSIF-ELSE` conditions to find the largest among the three.
- Display the largest number.

**Expected Output:**  
a = 10, b = 9, c = 15  
Largest of three number is 15

# program
```
DECLARE
    a NUMBER := 10;
    b NUMBER := 9;
    c NUMBER := 15;
    largest NUMBER;
BEGIN
    IF (a >= b) AND (a >= c) THEN
        largest := a;
    ELSIF (b >= a) AND (b >= c) THEN
        largest := b;
    ELSE
        largest := c;
    END IF;

    DBMS_OUTPUT.PUT_LINE('a = ' || a || ', b = ' || b || ', c = ' || c || ' Largest of three number is ' || largest);
END;
/
```

# output
<img width="505" height="128" alt="image" src="https://github.com/user-attachments/assets/4f1145df-08d7-48f4-9f64-e5f632f20bec" />

## RESULT
Thus, the PL/SQL programs using variables, conditionals, and loops were executed successfully.
