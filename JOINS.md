# Assume the Tables

CREATE TABLE Car (
    id INT PRIMARY KEY,
    make VARCHAR(50) NOT NULL,
    model VARCHAR(50) NOT NULL,
    year INT CHECK (year >= 1886 AND year <= 2023),  
    color VARCHAR(20) NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE Owner (
    owner_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    car_id INT,
    FOREIGN KEY (car_id) REFERENCES Car(id)
);

# Sample Data Insertion

INSERT INTO Car (id, make, model, year, color, price) VALUES
(1, 'Tata', 'Nexon', 2022, 'Blue', 12000.00),
(2, 'Maruti Suzuki', 'Swift', 2021, 'Red', 8000.00),
(3, 'Hyundai', 'i20', 2023, 'White', 11000.00),
(4, 'Mahindra', 'XUV300', 2020, 'Black', 15000.00),
(5, 'Honda', 'City', 2021, 'Silver', 16000.00);

INSERT INTO Owner (owner_id, name, car_id) VALUES
(1, 'Alice', 1),   -- Tata Nexon
(2, 'Bob', 2),     -- Maruti Suzuki Swift
(3, 'Charlie', 3), -- Hyundai i20
(4, 'David', 4),   -- Mahindra XUV300
(5, 'Eve', 5);     -- Honda City

# Using JOIN to Retrieve Data

SELECT o.name AS owner_name, c.make, c.model, c.year, c.color, c.price
FROM Owner o
JOIN Car c ON o.car_id = c.id
ORDER BY o.name;

![image](https://github.com/user-attachments/assets/5295b595-8ff3-4947-9c64-9b3cd61555e0)
