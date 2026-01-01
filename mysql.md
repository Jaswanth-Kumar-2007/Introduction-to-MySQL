# MYSQL

MYSQL - My Structured Query Language

## MYSQL Start Guide

```bash
Open CMD

mysql -u root -p

Enter Password
```

## DDL (Data Definition Language)

Refer [SQL Data Types](sqldatatypes.md) Before this

### CREATE DataBase

```sql
CREATE DATABASE databasename;
```

### USE Database

```sql
USE databasename;
```

### SHOW Tables

```sql
SHOW TABLES;
```

### CREATE Table

```sql
CREATE TABLE STUDENT(
-> RollNumber INT,
-> SName VARCHAR(20),
-> SDateofBirth DATE,
-> GUID CHAR(12),
-> PRIMARY KEY (RollNumber));
```

```sql
 CREATE TABLE STUDENT(RollNumber INT PRIMARY KEY,SName VARCHAR(20),SDateofBirth DATE,GUID CHAR(12));
```

### DESCRIBE Table

```sql
DESCRIBE tablename;

DESC table_name;
```

### ALTER Table

#### ADD , MODIFY , DROP , RENAME , RENAMETO

```sql
ALTER TABLE table_name
ADD column_name datatype;
```

```sql
ALTER TABLE table_name
MODIFY COLUMN column_name datatype;
```

```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```

```sql
ALTER TABLE table_name
RENAME COLUMN old_name TO new_name;
```

```sql
ALTER TABLE table_name
RENAME TO new_table_name;
```

#### Add Primary Key to a Relation

```sql
i.e.
ALTER TABLE GUARDIAN ADD PRIMARY KEY (GUID);
```

#### Add Foreign Key to a Relation

```sql
i.e.
Syntax:
ALTER TABLE table_name ADD FOREIGN KEY(attributename) REFERENCES referenced_table_name(attribute name);

i.e.
ALTER TABLE STUDENT
-> ADD FOREIGN KEY(GUID) REFERENCES
-> GUARDIAN(GUID);
```

#### Add Constraint UNIQUE to an existing attribute

```sql
Syntax:
ALTER TABLE table_name ADD UNIQUE (attributename);

i.e.
ALTER TABLE GUARDIAN
-> ADD UNIQUE(GPhone);
```

#### Add an attribute to an existing table

```sql
Syntax:
ALTER TABLE table_name ADD attribute_name DATATYPE;

i.e.
ALTER TABLE GUARDIAN
-> ADD income INT;
```

#### Modify datatype of an attribute

```sql
Syntax:
ALTER TABLE table_name MODIFY attribute DATATYPE;

i.e.
ALTER TABLE GUARDIAN
-> MODIFY GAddress VARCHAR(40);
```

#### Modify Constraint of an attribute

```sql
Syntax:
ALTER TABLE table_name MODIFY attribute DATATYPE NOT NULL;

i.e.
ALTER TABLE STUDENT
-> MODIFY SName VARCHAR(20) NOT NULL;
```

#### Add default value to an attribute

```sql
Syntax:
ALTER TABLE table_name MODIFY attribute DATATYPE DEFAULT default_value;

i.e.
ALTER TABLE STUDENT
-> MODIFY SDateofBirth DATE DEFAULT
-> 2000-05-15;
```

#### Remove an attribute

```sql
Syntax:
ALTER TABLE table_name DROP attribute;

i.e.
ALTER TABLE GUARDIAN DROP income;
```

#### Remove Primary Key from the Table

```sql
Syntax:
ALTER TABLE table_name DROP PRIMARY KEY;

i.e.
ALTER TABLE GUARDIAN DROP PRIMARY KEY;
```

### DROP Statement

```sql
DROP TABLE table_name;

DROP DATABASE database_name;
```

## DML (Data Manipulation Language)

### INSERTION of Records

```sql
INSERT INTO GUARDIAN
-> VALUES (444444444444, 'Amit Ahuja',
-> 5711492685, 'G-35,Ashok vihar, Delhi' );
```

```sql
INSERT INTO STUDENT VALUES (2,'Bhanu',18),(3,'Charan',19);
```

```sql
SELECT * FROM tablename;
```

```sql
INSERT INTO STUDENT (RollNumber, SName,
-> SDateofBirth) VALUES (3, 'Taleem Shah','
-> 2002-02-28');
```

### SELECT Statement

```sql
Syntax:
SELECT attribute1, attribute2, ...
FROM table_name
WHERE condition

i.e.
SELECT SName, SDateofBirth
-> FROM STUDENT
-> WHERE RollNumber = 1;
```

### Querying using Database OFFICE

#### Retrieve Selected Columns

```sql
SELECT EmpNo
-> FROM EMPLOYEE;
```

#### Renaming of Columns

```sql
SELECT EName AS Name FROM EMPLOYEE;
```

```sql
SELECT EName AS Name, Salary*12
-> FROM EMPLOYEE;
```

#### DISTINCT Clause

```sql
SELECT DISTINCT DeptId
-> FROM EMPLOYEE;
```

#### WHERE Clause

```sql
SELECT DISTINCT Salary
-> FROM EMPLOYEE
-> WHERE Deptid='D01';
```

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE Salary > 5000 AND DeptId = 'D04';
```

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE DeptId = 'D01' OR DeptId = 'D02' OR
-> DeptId = 'D04';
```

#### MEMBERSHIP OPERATOR IN

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE DeptId IN ('D01', 'D02' , 'D04');
```

#### ORDER BY Clause

```sql
SELECT *
-> FROM EMPLOYEE
-> ORDER BY Salary;
```

#### Handling NULL Value

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE Bonus IS NULL;
```

#### SubString Pattern Matching

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE Ename LIKE 'K%'; #It returns the name begin with K
```

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE Ename LIKE '%a';
```

```sql
SELECT *
-> FROM EMPLOYEE
-> WHERE Ename LIKE '_ANYA'; #Sanya , Tanya
```

### DATA Updation

```sql
Syntax:
UPDATE table_name
SET attribute1 = value1, attribute2 = value2, ...
WHERE condition;
```

```sql
UPDATE STUDENT
-> SET GUID = 101010101010
-> WHERE RollNumber = 3;
```

```sql
UPDATE GUARDIAN
-> SET GAddress = 'WZ - 68, Azad Avenue,
-> Bijnour, MP', GPhone = 9010810547
-> WHERE GUID = 466444444666;
```

### DATA Deletion

```sql
Syntax:
DELETE FROM table_name
WHERE condition;

i.e.
DELETE FROM STUDENT WHERE RollNumber = 2;
```

## Functions in SQL

### Single ROW Functions

#### Numeric Functions

```sql
SELECT POWER(2,3); #8

SELECT ROUND(2912.564,1); #2912.6

SELECT MOD(21,2); #1
```

#### STRING Functions

```sql
SELECT UCASE(“Informatics Practices”); # INFORMATICS PRACTICES

SELECT LOWER(“Informatics Practices”); # informatics practices

SELECT MID(“Informatics”, 3, 4); #form

SELECT LENGTH(“Informatics”); #11

SELECT LEFT(“Computer”, 4); #Comp

SELECT RIGHT(“SCIENCE”, 3);  #NCE

SELECT INSTR(“Informatics”, “ma”); # 6

SELECT LENGTH(“DELHI”), LENGTH(LTRIM(“DELHI”)); # 7 5

SELECT LENGTH(“PEN “)LENGTH(RTRIM(“PEN “)); # 5 3

SELECT LENGTH(“ MADAM“),LENGTH(TRIM(“ MADAM “)); # 9 5

SELECT TRIM(“.com” from Email) FROM CUSTOMER; # amitsaha2@gmail
```

#### DATE&TIME Functions

```sql
SELECT NOW();

SELECT DATE(NOW());

SELECT MONTH(NOW());

SELECT MONTHNAME(“2003-11-28”);

SELECT YEAR(“2003-10-03”);

SELECT DAY(“2003-03-24”);

SELECT DAYNAME(“2019-07-11”);
```

### Aggregate Functions (Multiple Row Functions)

```sql
SELECT MAX(Price) FROM INVENTORY;

SELECT MIN(Price) FROM INVENTORY;

SELECT AVG(Price) FROM INVENTORY;

SELECT SUM(Price) FROM INVENTORY;

SELECT COUNT(MEMNAME) FROM MANAGER; # This doesnot include NULL

SELECT COUNT(*) from MANAGER;
```

### GROUP BY in SQL

```sql
SELECT CustID, COUNT(*) "Number of Cars"
FROM SALE GROUP BY CustID;

+--------+----------------+
| CustID | Number of Cars |
+--------+----------------+
| C0001 | 2 |
| C0002 | 2 |
| C0003 | 1 |
| C0004 | 1 |
+--------+----------------+
```

```sql
SELECT PaymentMode, COUNT(PaymentMode) FROM SALE GROUP BY Paymentmode ORDER BY Paymentmode;
```

### JOIN on two tables

```sql
SELECT * FROM UNIFORM U, COST C WHERE U.UCode = C.UCode;
```

---
