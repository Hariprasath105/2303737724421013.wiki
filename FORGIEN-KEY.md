CREATE TABLE task (
    task_id INT PRIMARY KEY,
    task_name VARCHAR(50) NOT NULL,
    start_date DATE,
    end_date DATE
);

CREATE TABLE EMP (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    job_title VARCHAR(20) DEFAULT 'unassigned',
    task_id INT,
    FOREIGN KEY (task_id) REFERENCES task(task_id)
);

INSERT INTO task (task_id, task_name, start_date, end_date) 
VALUES 
    (1, 'Strategy Marketing', '2024-01-01', '2024-06-30'), 
    (2, 'Inventory Management', '2024-02-15', '2024-08-15');

INSERT INTO EMP (emp_id, emp_name, job_title, task_id) 
VALUES 
    (101, 'Hari', 'Marketing', 1),  -- Correct task_id to 1
    (102, 'Surya', 'Management', 2); -- Correct task_id to 2

SELECT * FROM task;

SELECT * FROM EMP;

![7](https://github.com/user-attachments/assets/2ada8ceb-0f9c-403d-9bc9-87f31f36bcbb)

Explanation
A foreign key is a field in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.