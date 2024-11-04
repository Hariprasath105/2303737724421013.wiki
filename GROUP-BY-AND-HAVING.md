CREATE TABLE SalesData (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    order_date DATE,
    delivery_date DATE
);

INSERT INTO SalesData (product_id, product_name, order_date, delivery_date) VALUES 
(1, 'watch', '2024-10-10', '2024-10-15'), 
(2, 'camara', '2024-10-12', '2024-10-17'), 
(3, 'Phone', '2024-10-13', '2024-10-20'), 
(4, 'shoes', '2024-10-15', '2024-10-22'), 
(5, 'Tablet', '2024-10-15', '2024-10-25');

SELECT * FROM SalesData;

![14](https://github.com/user-attachments/assets/8181a668-d507-445f-be52-6b6bbd33c649)

Explanation
1.GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.

