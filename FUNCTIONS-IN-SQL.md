CREATE TABLE college (
    learner_id INT PRIMARY KEY,
    learner_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    marks INT
);

INSERT INTO college (learner_id, learner_name, department, age, marks) VALUES 
(1, 'Hari', 'CSBS', 22, 95), 
(2, 'Guru', 'IT', 20, 92), 
(3, 'Surya', 'EEE', 19, 86), 
(4, 'Mani', 'MBA', 19, 81), 
(5, 'Ezhil', 'MCT', 21, 98);

Output

![8](https://github.com/user-attachments/assets/54d14461-cac5-477a-bf7e-e799a750ceb4)

Count
SELECT COUNT(*) AS student_count FROM college;

Output
learner_count
5

Sum
SELECT SUM(marks) AS total_marks FROM college;
![9](https://github.com/user-attachments/assets/19fafefd-33c9-440e-8ce9-f6d62878f1ca)

AVG
SELECT AVG(marks) AS average_marks FROM college;
![10](https://github.com/user-attachments/assets/231b9016-0833-4d20-96a4-92968b286c1e)

MAX AND MIN
SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM college;
![11](https://github.com/user-attachments/assets/5918c3b3-df52-41d9-96b3-bc42e1c879d1)


Upper
SELECT UPPER(learner_name) AS name_upper FROM college;
![12](https://github.com/user-attachments/assets/20baf85b-dffb-4bee-8953-1348094124fa)


Concat
SELECT student_name || ' - ' || department AS name_department FROM college;

![13](https://github.com/user-attachments/assets/cac2537f-4596-44ca-afea-101d988541b9)


EXPLANATION   
COUNT(): Returns the total number of rows that match a condition.
SUM(): Calculates the total sum of a numeric column. 
AVG(): Computes the average value of a numeric column. 
MAX(): Finds the highest value in a column. 
MIN(): Finds the lowest value in a column. 
UPPER(): Converts a string to uppercase. 
CONCAT(): Joins two or more strings into a single string (use || for SQLite). 
