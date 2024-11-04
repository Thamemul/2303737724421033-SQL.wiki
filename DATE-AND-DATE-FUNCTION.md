CREATE TABLE Car (
    id INT PRIMARY KEY,
    make VARCHAR(50) NOT NULL,
    model VARCHAR(50) NOT NULL,
    year INT CHECK (year >= 1886 AND year <= 2023),  
    color VARCHAR(20) NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price >= 0),
    purchase_date DATE NOT NULL
);

INSERT INTO Car (id, make, model, year, color, price, purchase_date) VALUES
(1, 'Tata', 'Nexon', 2022, 'Blue', 12000.00, '2022-01-15'),
(2, 'Maruti Suzuki', 'Swift', 2021, 'Red', 8000.00, '2021-03-22'),
(3, 'Hyundai', 'i20', 2023, 'White', 11000.00, '2023-06-10'),
(4, 'Mahindra', 'XUV300', 2020, 'Black', 15000.00, '2020-07-05'),
(5, 'Honda', 'City', 2021, 'Silver', 16000.00, '2021-09-30');

SELECT * FROM Car
WHERE purchase_date > '2022-01-01';

![image](https://github.com/user-attachments/assets/e8ac172f-5fa3-49fc-bc30-81cc7ae3785b)
