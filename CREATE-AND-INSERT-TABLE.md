CREATE TABLE Car (
    id INT PRIMARY KEY,
    make VARCHAR(50),
    model VARCHAR(50),
    year INT,
    color VARCHAR(20),
    price DECIMAL(10, 2)
);

INSERT INTO Car (id, make, model, year, color, price) VALUES
(1, 'Tata', 'Nexon', 2022, 'Blue', 12000.00),
(2, 'Maruti Suzuki', 'Swift', 2021, 'Red', 8000.00),
(3, 'Hyundai', 'i20', 2023, 'White', 11000.00),
(4, 'Mahindra', 'XUV300', 2020, 'Black', 15000.00),
(5, 'Honda', 'City', 2021, 'Silver', 16000.00);

SELECT * FROM Car;

![image](https://github.com/user-attachments/assets/fa26b40b-0947-4bdf-9bff-3402d7b25a5c)
