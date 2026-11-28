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
-- <img width="1180" height="657" alt="image" src="https://github.com/user-attachments/assets/07877b06-f9b9-4fde-b914-8c23682baf38" />


```sql
--
update employees set email = 'Unavailable';
```

**Output:**

<img width="1227" height="480" alt="image" src="https://github.com/user-attachments/assets/e02cf5f2-3b83-41f4-bc5d-8dc8758e914a" />


**Question 2**
---
-- <img width="1215" height="757" alt="image" src="https://github.com/user-attachments/assets/98d9d8e9-af9c-4bd2-a21a-8eb31629e70f" />


```sql
--
update employees
set salary = salary+500,
email='updated'
where job_id='SA_REP'
and commission_pct>0.15;
```

**Output:**

<img width="1192" height="602" alt="image" src="https://github.com/user-attachments/assets/5145094a-61d2-4982-82f1-3c6ff6c5677f" />


**Question 3**
---
-- <img width="1210" height="585" alt="image" src="https://github.com/user-attachments/assets/5ac7e4bf-23ed-41b4-90e2-85ad742ca0a0" />


```sql
--
update products
set reorder_lvl=reorder_lvl*0.7
where cost_price>50 and quantity<100;
```

**Output:**

<img width="1226" height="551" alt="image" src="https://github.com/user-attachments/assets/1a97a9c9-e847-4afe-a027-f6eb8887ada4" />


**Question 4**
---
-- <img width="1102" height="322" alt="image" src="https://github.com/user-attachments/assets/26e3e30e-fce1-4059-a7cc-dee095ce194c" />


```sql
--
update Products
set quantity=quantity*1.10;
```

**Output:**

<img width="1215" height="685" alt="image" src="https://github.com/user-attachments/assets/b0040cb6-8cd2-4fe3-a525-0d64551e14fd" />


**Question 5**
---
-- <img width="1226" height="556" alt="image" src="https://github.com/user-attachments/assets/2b00aae5-feb0-469e-98a7-ef340b2d6acc" />


```sql
--
update products
set sell_price = sell_price*1.15
where quantity < 50 and supplier_id=10;
```

**Output:**

<img width="1235" height="587" alt="image" src="https://github.com/user-attachments/assets/93d364cf-809c-4127-87b7-dea635c6d702" />


**Question 6**
---
-- <img width="1045" height="662" alt="image" src="https://github.com/user-attachments/assets/a55491ab-ffb7-424c-ad6b-63afe830caf6" />


```sql
--
delete from surgeries
where surgery_id = 3 or surgery_id= 4;
```

**Output:**

<img width="1215" height="845" alt="image" src="https://github.com/user-attachments/assets/ffd831ac-c721-4f96-9dd9-0d6caef1d7ed" />


**Question 7**
---
-- <img width="1235" height="732" alt="image" src="https://github.com/user-attachments/assets/ee331b57-a280-4401-9c1c-4b7472e79ed3" />


```sql
--
delete from customer
where opening_amt between 4000 and 6000;
```

**Output:**

<img width="1241" height="650" alt="image" src="https://github.com/user-attachments/assets/6d06125e-5ca0-4ae0-be6d-8b237c214de2" />


**Question 8**
---
-- <img width="1237" height="712" alt="image" src="https://github.com/user-attachments/assets/6a4b297e-7d5c-4a5a-ac14-c5f162da3cca" />


```sql
--
delete from customer
where GRADE=2
```

**Output:**

<img width="895" height="657" alt="image" src="https://github.com/user-attachments/assets/5b8796b9-5d2d-49a9-8bd5-0109f4a2c4fc" />


**Question 9**
---
-- <img width="1135" height="177" alt="image" src="https://github.com/user-attachments/assets/8b36b9e0-51a3-4357-91de-4a603ee53c0c" />


```sql
--
delete from Doctors
where doctor_id = 1;
```

**Output:**

<img width="1222" height="356" alt="image" src="https://github.com/user-attachments/assets/762f253b-7557-42d1-a43f-ba01565f3d70" />


**Question 10**
---
-- <img width="1232" height="847" alt="image" src="https://github.com/user-attachments/assets/7a58a7c1-3360-46cd-85f1-d6539ecae2b5" />


```sql
--
delete from customer
where AGENT_CODE in('A003','A008');
```

**Output:**

<img width="1027" height="852" alt="image" src="https://github.com/user-attachments/assets/c5bee62a-e278-439b-b1a7-a0b837848e28" />


<img width="1917" height="577" alt="image" src="https://github.com/user-attachments/assets/dd14beae-ed1f-4226-93a4-2abd3cd31112" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
