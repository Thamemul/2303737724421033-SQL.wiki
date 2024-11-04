#  Create the View
CREATE VIEW CarOwnerView AS
SELECT 
    o.name AS owner_name, 
    c.make, 
    c.model, 
    c.year, 
    c.color, 
    c.price
FROM Owner o
JOIN Car c ON o.car_id = c.id;

SELECT * FROM CarOwnerView;
![image](https://github.com/user-attachments/assets/3a65a9a6-b442-4a9e-99d7-8805ecbe93ff)
![image](https://github.com/user-attachments/assets/06e21bf4-23c9-43a7-931d-87a3a7c1823e)

# Explanation
Creating the View: The CarOwnerView combines data from both the Owner and Car tables, making it easier to access related information without needing to write joins in every query.
Querying the View: You can retrieve all the data in the view just like querying a regular table.