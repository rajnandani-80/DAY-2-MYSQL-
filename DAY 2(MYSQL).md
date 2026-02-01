<!-- show all databases -->
SHOW DATABASES;

<!-- use database -->
USE eflowdatabase;

<!-- show tables -->
SHOW TABLES;

<!-- show all records -->
SELECT * FROM users;

<!-- select specific columns -->
SELECT name, email FROM users;

<!-- where condition -->
SELECT * FROM users WHERE age > 21;
SELECT * FROM users WHERE city = 'Delhi';
SELECT * FROM users WHERE city != 'Delhi';
SELECT * FROM users WHERE id <= 10;

<!-- NULL checks -->
SELECT * FROM users WHERE age IS NULL;
SELECT * FROM users WHERE email IS NOT NULL;

<!-- BETWEEN -->
SELECT * FROM users WHERE age BETWEEN 18 AND 25;

<!-- IN -->
SELECT * FROM users WHERE city IN ('Delhi','Mumbai');
SELECT * FROM users WHERE city IN ('Delhi','Pune','Jaipur');

<!-- LIKE -->
SELECT * FROM users WHERE name LIKE 'A%';
SELECT * FROM users WHERE name LIKE '%n';
SELECT * FROM users WHERE email LIKE '%gmail%';
SELECT * FROM users WHERE name LIKE '_____';

<!-- DISTINCT -->
SELECT DISTINCT city FROM users;

<!-- ORDER BY -->
SELECT * FROM users ORDER BY age;
SELECT * FROM users ORDER BY age DESC;
SELECT * FROM users WHERE city='Delhi' ORDER BY name;

<!-- AND condition -->
SELECT * FROM users WHERE age IS NOT NULL AND city='Delhi';

<!-- LIMIT -->
SELECT * FROM users LIMIT 5;
SELECT * FROM users ORDER BY age LIMIT 3;
