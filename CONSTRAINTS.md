Constraints in SQL are rules applied to table columns to ensure data accuracy, consistency, and integrity.

CREATE TABLE em ( emp_id INT PRIMARY KEY , ename VARCHAR(30) NOT NULL, job_desc VARCHAR(20) DEFAULT 'unassigned', salary INT, pan VARCHAR(10) UNIQUE );

INSERT INTO em (emp_id,ename, job_desc, salary, pan) VALUES (1,'Hari', 'Manager', 110000, 'HABCDE1234F'), (2,'Guru', 'Developer', 180000, 'GHIJ5678K'), (3,'Surya', 'unassigned', 130000, 'LMNO9876P');

SELECT * FROM em;

![Screenshot 2024-11-04 213906](https://github.com/user-attachments/assets/82632bf9-79df-4cb1-9970-8a29d6e0e5cc)


EXPLANATION  
1.PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.      
2.NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.   
3.DEFAULT: Specifies a default value for a column when no value is provided during record insertion.  
4.UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.