CREATE TABLE students ( id INT PRIMARY KEY, name VARCHAR(50), gpa DECIMAL(3, 2) );

INSERT INTO students (id, name, gpa) VALUES 
(1, 'Hari', 4.17), (2, 'Guru', 4.10), (3, 'Mani', 4.90), (4, 'Ezhil', 4.55), (5, 'Sai', 4.80), (6, 'Surya', 4.60), (7, 'Gowtham', 4.15), (8, 'Dhaya',4.50);

OUTPUT:



![2](https://github.com/user-attachments/assets/b85654d6-4b3a-4379-aa8b-7ec7613d485a)

EXPLANATION  
1.CREATE TABLE: Creates a table named students with columns id, name, and gpa.  
2.INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.  
3.SELECT * FROM students: Retrieves and displays all records from the students table.