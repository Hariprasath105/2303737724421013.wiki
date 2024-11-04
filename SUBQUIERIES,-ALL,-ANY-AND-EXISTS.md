CREATE TABLE home ( id INT, name VARCHAR(50), city VARCHAR(50) );

CREATE TABLE orders ( order_id INT, home_id INT, amount DECIMAL(10, 2) ); INSERT INTO home (id, name, city) VALUES (1, 'Hari', 'ooty'), (2, 'Guru', 'Chennai'), (3, 'mani', 'Hosur');
INSERT INTO orders (order_id, home_id, amount) VALUES (1, 1, 670), (2, 1, 500), (3, 2, 800), (4, 3, 600);


Output

![19](https://github.com/user-attachments/assets/9e9b104a-c548-4c7d-b69c-2f367fe12e7a)

EXPLANATION

ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.
