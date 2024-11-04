CREATE TABLE Departments (
    DeptID INT PRIMARY KEY, 
    DeptName VARCHAR(50)
);

CREATE TABLE Students (
    StudentID INT PRIMARY KEY, 
    Name VARCHAR(50), 
    DeptID INT, 
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'Marketing'), 
(2, 'Engineering'), 
(3, 'HR');

INSERT INTO Students (StudentID, Name, DeptID) VALUES 
(101, 'Hari', 1), 
(102, 'Guru', 2), 
(103, 'Mani', NULL),
(104, 'Deva', 1);    

SELECT * FROM Students;
![15](https://github.com/user-attachments/assets/a1f6fd98-239a-428c-a395-ac69d4f9ab5a)

inner join

![16](https://github.com/user-attachments/assets/a782c6eb-7e12-4fd1-ada4-fdcfe4a0a255)


left join

![image](https://gitExhub.com/user-attachments/assets/939cc416-3f6a-444f-a81b-61446af61d8d)

Right join

![18](https://github.com/user-attachments/assets/514b9453-4a38-425b-ab55-a893440cfc22)

Explanation

INNER JOIN: Returns rows with matching values in both tables.
LEFT JOIN: Returns all rows from the left table, with matched rows from the right or NULL if no match.
RIGHT JOIN: Returns all rows from the right table, with matched rows from the left or NULL if no match.
FULL OUTER JOIN: Returns all rows from both tables, with NULL for unmatched rows in either table.
