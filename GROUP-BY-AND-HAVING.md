# Grouping by Make and Counting Cars

SELECT make, COUNT(*) AS car_count
FROM Car
GROUP BY make;

![image](https://github.com/user-attachments/assets/2c24f811-44a2-497c-859a-74e1f31bebf8)

# Using HAVING to Filter Groups

SELECT make, COUNT(*) AS car_count
FROM Car
GROUP BY make
HAVING COUNT(*) > 1;

![image](https://github.com/user-attachments/assets/69a3a075-ad3a-4974-954a-ebe714620337)

# Explanation

First Query (GROUP BY): This query groups the cars by their make and counts the number of cars for each make, returning a count for each distinct make.
Second Query (HAVING): This query attempts to filter the grouped results to only show those makes with more than one car. In this case, since each make has only one car, there are no results.