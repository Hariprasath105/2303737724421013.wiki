CREATE TABLE employes ( id INT PRIMARY KEY, name VARCHAR(50), jobdesp VARCHAR(100), salary DECIMAL(10, 2) );

INSERT INTO employes (id, name, jobdesp, salary) VALUES (1,'Hari', 'marketing', 76000.00), (2, 'Guru', 'Data Analyst', 88000.00), (3, 'Mani', 'HR Manager', 630000.00), (4, 'Ezhil', 'Marketing Specialist', 75000.00), (5, 'Jeeva', 'Product Manager', 81000.00); select * from employes;

![23](https://github.com/user-attachments/assets/9ac27a95-c30e-4908-96f4-19b74d7e5082)

WHERE
SELECT * FROM employes WHERE salary > 100000;

![23](https://github.com/user-attachments/assets/df8574f1-091a-4dec-9bb2-cebc7c3a360b)

AND
SELECT * FROM employes WHERE jobdesp = 'Software Engineer' AND salary > 76000;

![24](https://github.com/user-attachments/assets/23f1c5d5-d591-4e64-87fa-a498a3c56312)

UPDATE
UPDATE employes SET salary = 75000.00 WHERE name = 'Ezhil';

![23](https://github.com/user-attachments/assets/50e45cb5-14ba-4bb2-9368-634c562fdbd9)




