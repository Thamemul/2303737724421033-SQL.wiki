CREATE TABLE Owner (
    owner_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    car_id INT,
    FOREIGN KEY (car_id) REFERENCES Car(id)
);

INSERT INTO Owner (owner_id, name, car_id) VALUES
(1, 'Alice', 1),  -- Owner of Tata Nexon
(2, 'Bob', 2),    -- Owner of Maruti Suzuki Swift
(3, 'Charlie', 3), -- Owner of Hyundai i20
(4, 'David', 4),  -- Owner of Mahindra XUV300
(5, 'Eve', 5);    -- Owner of Honda City

SELECT o.name AS owner_name, c.make, c.model, c.year, c.color, c.price
FROM Owner o
JOIN Car c ON o.car_id = c.id
ORDER BY o.name;

![image](https://github.com/user-attachments/assets/3c3c0c76-1e15-4e34-80fb-9c12525cd8c1)



# EXPLANATION

A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.