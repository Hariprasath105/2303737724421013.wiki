CREATE TABLE departments (
    dept_id VARCHAR(10) PRIMARY KEY,
    dept_name VARCHAR(50)
);
INSERT INTO departments (dept_id, dept_name) VALUES 
('ksrct101', 'Computer Science Engineering'), 
('ksrct102', 'Electrical Engineering'), 
('ksrct103', 'Mechanical Engineering'), 
('ksrct104', 'Civil Engineering'), 
('ksrct105', 'Information Technology');
SELECT * FROM departments;

![4](https://github.com/user-attachments/assets/130e0f0a-92b1-4e77-80cc-c1dd91088195)

Distinct
1.SELECT DISTINCT dept_name FROM department;

![5](https://github.com/user-attachments/assets/4deadfd1-4f8e-44ca-abdb-9f5885634bfc)


order by
1.SELECT * FROM departments ORDER BY dept_name ASC;
![6](https://github.com/user-attachments/assets/e140d8be-985e-4ff1-a0ca-2493485f2333)


