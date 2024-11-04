CREATE TABLE Car (
    id INT PRIMARY KEY,
    make VARCHAR(50) NOT NULL,
    model VARCHAR(50) NOT NULL,
    year INT CHECK (year >= 1886 AND year <= 2023),  
    color VARCHAR(20) NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0)  
);


INSERT INTO Car (id, make, model, year, color, price) VALUES
(1, 'Tata', 'Nexon', 2022, 'Blue', 12000.00),
(2, 'Maruti Suzuki', 'Swift', 2021, 'Red', 8000.00),
(3, 'Hyundai', 'i20', 2023, 'White', 11000.00),
(4, 'Mahindra', 'XUV300', 2020, 'Black', 15000.00),
(5, 'Honda', 'City', 2021, 'Silver', 16000.00);


![image](https://github.com/user-attachments/assets/98b57ad5-f43b-445c-bfac-a5c3ac8fe9b9)
