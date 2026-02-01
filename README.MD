# Users Database Management using MySQL

## 📌 Project Overview
This project demonstrates basic MySQL database operations using SQL commands.
It covers database creation, table creation, data retrieval, filtering, ordering, and advanced queries using conditions.

## 🛠️ Technologies Used
MySQL Community Server
SQL

## 📂 Database Details
Database Name: EFLOWDATABASE
Table Name: USERS

## 🧱 Table Structure
The USERS table contains the following columns:
Column Name	       Data Type         	  Description
ID	               INT (Primary Key)	  Unique user ID
NAME	           VARCHAR(50)	          User name
AGE	               INT                 	  User age
CITY	           VARCHAR(50)            User city
EMAIL	           VARCHAR(100)	          User email address

## 🧪 SQL Operations Performed
1. Show all databases
SHOW DATABASES;

2. Use Database
USE EFLOWDATABASE;

3. Show all tables
SHOW TABLES;

4. Select all records
SELECT * FROM USERS;

5. Select specific columns
SELECT NAME, EMAIL FROM USERS;

6. Filtering Records
SELECT * FROM USERS WHERE AGE > 21;
SELECT * FROM USERS WHERE CITY = 'Delhi';
SELECT * FROM USERS WHERE CITY != 'Delhi';
SELECT * FROM USERS WHERE ID <= 10;

7. Handling NULL values
SELECT * FROM USERS WHERE AGE IS NULL;
SELECT * FROM USERS WHERE EMAIL IS NOT NULL;

8. Filtering by range using BETWEEN
SELECT * FROM USERS WHERE AGE BETWEEN 18 AND 25;

9. Filtering multiple values using IN
SELECT * FROM USERS WHERE CITY IN ('Delhi', 'Mumbai');
SELECT * FROM USERS WHERE CITY IN ('Delhi', 'Pune', 'Jaipur');

10. Pattern matching using LIKE
SELECT * FROM USERS WHERE NAME LIKE 'A%';
SELECT * FROM USERS WHERE NAME LIKE '%n';
SELECT * FROM USERS WHERE EMAIL LIKE '%gmail%';
SELECT * FROM USERS WHERE NAME LIKE '_____';

11. Get unique values using DISTINCT
SELECT DISTINCT CITY FROM USERS;

12. Sorting results using ORDER BY
SELECT * FROM USERS ORDER BY AGE;
SELECT * FROM USERS ORDER BY AGE DESC;
SELECT * FROM USERS WHERE CITY='Delhi' ORDER BY NAME;

13. Using multiple conditions with AND
SELECT * FROM USERS WHERE AGE IS NOT NULL AND CITY='Delhi';

14. Limiting results using LIMIT
SELECT * FROM USERS LIMIT 5;
SELECT * FROM USERS ORDER BY AGE LIMIT 3;

## 🎯 Learning Outcomes
Understanding database and table selection
Retrieving data using SELECT queries
Filtering data using WHERE, BETWEEN, IN, LIKE
Handling NULL values
Sorting data using ORDER BY
Limiting records using LIMIT
Retrieving distinct values using DISTINCT

📌 Note
This repository contains only correct and clean SQL queries.
Errors faced during practice were resolved and are not included in the final submission.

👩‍💻 Author
Rajnandani Singh