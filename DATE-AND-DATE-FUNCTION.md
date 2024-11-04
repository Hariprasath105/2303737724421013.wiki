CREATE TABLE Employeedetails ( employee_id INT PRIMARY KEY, employee_name VARCHAR(100), join_date DATE DEFAULT CURRENT_DATE, status VARCHAR(10) ); INSERT INTO Employeedetails (employee_id, employee_name, status) VALUES (101, 'Hari', 'Present'); select * from Employeedetails;

![3](https://github.com/user-attachments/assets/7f63a693-0750-47e6-ab41-efc5ca3fc3d8)


Explanation
1.DATE is used for date values (year, month, day).     
2.The function used is CURRENT_DATE.