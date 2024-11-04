CREATE TABLE home ( cost_id INT, Table1 VARCHAR(50), Table2 VARCHAR(50), status VARCHAR(10) );

INSERT INTO home (cost_id, Table1, Table2, status) VALUES (101, 'Hari', 'Ooty', 'active'), (102, 'Guru', 'Salem', 'inactive'), (103, 'Mani', 'Dharmapuri', 'active');

SELECT * FROM home;

![21](https://github.com/user-attachments/assets/f370dbe8-c29b-4a65-839d-d92c743985bc)


view
CREATE VIEW active_home_view AS SELECT cost_id, Table1, Table2 FROM home WHERE status = 'active'; SELECT * FROM active_home_view;

![22](https://github.com/user-attachments/assets/af4f3240-167b-45d5-aa93-159332bb1255)

