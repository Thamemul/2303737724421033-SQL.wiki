CREATE FUNCTION CalculateDiscountedPrice(original_price DECIMAL(10, 2), discount_percentage DECIMAL(5, 2))
RETURNS DECIMAL(10, 2)
BEGIN
    RETURN original_price * (1 - discount_percentage / 100);
END;

SELECT 
    id, 
    make, 
    model, 
    year, 
    color, 
    price, 
    CalculateDiscountedPrice(price, 10) AS discounted_price
FROM Car;

![image](https://github.com/user-attachments/assets/fa4d0102-ae97-4f78-be7d-f98d32a8d1fe)


# Explanation

CalculateDiscountedPrice Function: This function takes an original price and a discount percentage, calculates the discounted price, and returns it.
Query Result: The output shows each car's details along with the original price and the calculated discounted price after applying a 10% discount.