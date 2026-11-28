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
-- <img width="1232" height="417" alt="image" src="https://github.com/user-attachments/assets/e7b9c979-9c14-4ce9-803f-d05b28b55456" />


```sql
--
create table Tasks(
TaskID INTEGER,
TaskName TEXT,
DueDate DATE
);
```

**Output:**

<img width="1240" height="452" alt="image" src="https://github.com/user-attachments/assets/4c75fcf5-c00a-4a36-9cf4-3355ded1435c" />


**Question 2**
---
-- <img width="1187" height="442" alt="image" src="https://github.com/user-attachments/assets/5adf86b1-c3c2-4c86-b773-e01f80ffe84a" />


```sql
--
insert into Customers(CustomerID,Name,Address)
values(304,"Peter Parker","Spider St");

```

**Output:**

<img width="1227" height="382" alt="image" src="https://github.com/user-attachments/assets/0e4dec4f-b7dc-4790-94e3-68485d122fcb" />


**Question 3**
---
-- <img width="1236" height="385" alt="image" src="https://github.com/user-attachments/assets/b0c7dd73-f5d0-4ede-804b-e1b7fbbb00c3" />


```sql
--
create table Orders(
OrderID INTEGER primary key,
OrderDate date not null,
CustomerID integer,
foreign key(CustomerID) references Customers(CustomerID)
);
```

**Output:**

<img width="1217" height="366" alt="image" src="https://github.com/user-attachments/assets/19b7e3e0-2a3c-4d26-adfe-6983a8101448" />


**Question 4**
---
-- <img width="1207" height="381" alt="image" src="https://github.com/user-attachments/assets/aab028ab-1d8b-4246-bd15-2730dd7b3538" />


```sql
--
alter table Employees add column Date_of_joining Date;
alter table Employees rename column job_title to Designation;
```

**Output:**

<img width="1231" height="431" alt="image" src="https://github.com/user-attachments/assets/c45373e1-52ee-4422-8a96-d528208f6292" />


**Question 5**
---
-- <img width="1226" height="447" alt="image" src="https://github.com/user-attachments/assets/6a6b2d29-8602-4c70-ac1d-2333645b4b40" />


```sql
--
create table Invoices(
InvoiceID INTEGER primary key,
InvoiceDate DATE,
Amount REAL check(Amount>0),
DueDate DATE check(DueDate>InvoiceDate),
OrderID INTEGER,
foreign key (OrderID) references Orders(OrderID)
);
```

**Output:**

<img width="1227" height="365" alt="image" src="https://github.com/user-attachments/assets/df944f90-a661-443a-8d22-67a2672266ba" />


**Question 6**
---
-- <img width="1217" height="305" alt="image" src="https://github.com/user-attachments/assets/0315ace0-effc-4f80-b22c-c93132d4c48d" />


```sql
--
create table jobs(
job_id integer,
job_title text default ' ',
min_salary decimal(10,1) default 8000.0,
max_salary decimal(10,1) default null
);
```

**Output:**

<img width="1225" height="412" alt="image" src="https://github.com/user-attachments/assets/ede39980-8455-44df-b201-6f7044c96aca" />


**Question 7**
---
-- <img width="1072" height="376" alt="image" src="https://github.com/user-attachments/assets/f698c7cc-3b76-43fc-b2f7-338a9d5111db" />


```sql
--
insert into Employee(EmployeeID,Name,Department,Salary)
select EmployeeID,Name,Department,Salary from Former_employees;
```

**Output:**

<img width="1227" height="357" alt="image" src="https://github.com/user-attachments/assets/35ccb04f-2aeb-406b-b513-b41617a31f20" />


**Question 8**
---
-- <img width="1216" height="531" alt="image" src="https://github.com/user-attachments/assets/fdebc942-2ecc-4760-bffa-0c99ee3ae8b8" />


```sql
--
insert into Employee(EmployeeID,Name,Position,Department,Salary)
values(5,"George Clark","Consultant",null,null);
insert into Employee(EmployeeID,Name,Position,Department,Salary) 
values(7,"Noah Davis","Manager","HR",60000); 
insert into Employee(EmployeeID,Name,Position,Department,Salary) 
values(8,"Ava Miller","Consultant","IT",null);
```

**Output:**

<img width="1220" height="386" alt="image" src="https://github.com/user-attachments/assets/29c6c365-633c-4bff-a3c5-8457a955c0e8" />


**Question 9**
---
-- <img width="1230" height="510" alt="image" src="https://github.com/user-attachments/assets/fb1ad055-e53d-44fa-969b-bad7fd934242" />


```sql
--
alter table employee add column department_id INTEGER;
alter table employee add column manager_id INTEGER default NULL;
```

**Output:**

<img width="1222" height="400" alt="image" src="https://github.com/user-attachments/assets/3b7434ec-a57d-4ab3-8f45-496e2f8f9c7f" />


**Question 10**
---
-- <img width="972" height="361" alt="image" src="https://github.com/user-attachments/assets/01bde0c1-0e1e-481c-90c9-fb724cc94f41" />


```sql
--
create table Products(
ProductID INTEGER primary key,
ProductName TEXT NOT NULL,
Price real check(Price>=0),
Stock integer check(Stock>=0)
);
```

**Output:**

<img width="1227" height="355" alt="image" src="https://github.com/user-attachments/assets/2e9b1996-c7a7-46fe-aef7-1ca6505c2d84" />

<img width="1912" height="461" alt="image" src="https://github.com/user-attachments/assets/6a04a3f3-18b4-4ed7-adc2-24a3f7a2b5e4" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
