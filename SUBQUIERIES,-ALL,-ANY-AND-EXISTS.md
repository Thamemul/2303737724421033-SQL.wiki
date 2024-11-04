# Subquery

SELECT * 
FROM Car 
WHERE price > (SELECT AVG(price) FROM Car);

![image](https://github.com/user-attachments/assets/2745276a-47d8-4e34-9479-6e9879614028)

# ALL
SELECT * 
FROM Car 
WHERE price > ALL (SELECT price FROM Car WHERE price < 10000);

![image](https://github.com/user-attachments/assets/20802168-cd1b-4458-af9b-311fc88e62da)

# ANY

SELECT * 
FROM Car 
WHERE price > ANY (SELECT price FROM Car WHERE price < 10000);

![image](https://github.com/user-attachments/assets/baddb994-f7da-486f-9bb3-22a4e06104e4)


# EXISTS

SELECT * 
FROM Car c 
WHERE EXISTS (SELECT 1 FROM Owner o WHERE o.car_id = c.id);

![image](https://github.com/user-attachments/assets/dd9aeb83-e49b-4710-b9e5-333486f3f9dd)

# Summary
Subquery: Finds cars with a price above average.
ALL: Compares price to all prices below $10,000 (returns all cars).
ANY: Compares price to any price below $10,000 (returns cars above $8,000).
EXISTS: Returns all cars that have an owner.