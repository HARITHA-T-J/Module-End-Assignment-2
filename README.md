# MySQL-Module-Assignment-2
MySQL
Project Title: E-Commerce Customer Churn Analysis
IMPORT DATA SET TO MYSQL
Data Cleaning:
Handling Missing Values and Outliers:
➢ Impute mean for the following columns, and round off to the nearest integer if required: WarehouseToHome, HourSpendOnApp, OrderAmountHikeFromlastYear,DaySinceLastOrder.
using the script,SELECT * FROM customer_churn;
  
  SELECT
    ROUND(AVG(WarehouseToHome)) AS WarehouseToHome_Mean,
    ROUND(AVG(HourSpendOnApp)) AS HourSpendOnApp_Mean,
    ROUND(AVG(OrderAmountHikeFromlastYear)) AS OrderAmountHike_Mean,
    ROUND(AVG(DaySinceLastOrder)) AS DaySinceLastOrder_Mean
FROM customer_churn;

UPDATE customer_churn
SET WarehouseToHome = (
    SELECT avg_value
    FROM (SELECT ROUND(AVG(WarehouseToHome)) AS avg_value
          FROM customer_churn) AS temp
)
WHERE WarehouseToHome IS NULL;

UPDATE customer_churn
SET HourSpendOnApp = (
    SELECT avg_value
    FROM (SELECT ROUND(AVG(HourSpendOnApp)) AS avg_value
          FROM customer_churn) AS temp
)
WHERE HourSpendOnApp IS NULL;

UPDATE customer_churn
SET OrderAmountHikeFromlastYear = (
    SELECT avg_value
    FROM (SELECT ROUND(AVG(OrderAmountHikeFromlastYear)) AS avg_value
          FROM customer_churn) AS temp
)
WHERE OrderAmountHikeFromlastYear IS NULL;

UPDATE customer_churn
SET DaySinceLastOrder = (
    SELECT avg_value
    FROM (SELECT ROUND(AVG(DaySinceLastOrder)) AS avg_value
          FROM customer_churn) AS temp
)
WHERE DaySinceLastOrder IS NULL;

SELECT COUNT(*) AS Missing_Values
FROM customer_churn
WHERE WarehouseToHome IS NULL;

SELECT COUNT(*) AS Missing_Values
FROM customer_churn
WHERE HourSpendOnApp IS NULL;

SELECT COUNT(*) AS Missing_Values
FROM customer_churn
WHERE OrderAmountHikeFromlastYear IS NULL;

SELECT COUNT(*) AS Missing_Values
FROM customer_churn
WHERE DaySinceLastOrder IS NULL;
➢ Impute mode for the following columns: Tenure, CouponUsed, OrderCount USING THE SCRIPT,
UPDATE customer_churn
SET Tenure = (
    SELECT mode_value
    FROM (
        SELECT Tenure AS mode_value
        FROM customer_churn
        WHERE Tenure IS NOT NULL
        GROUP BY Tenure
        ORDER BY COUNT(*) DESC, Tenure ASC
        LIMIT 1
    ) AS temp
)
WHERE Tenure IS NULL;

UPDATE customer_churn
SET CouponUsed = (
    SELECT mode_value
    FROM (
        SELECT CouponUsed AS mode_value
        FROM customer_churn
        WHERE CouponUsed IS NOT NULL
        GROUP BY CouponUsed
        ORDER BY COUNT(*) DESC, CouponUsed ASC
        LIMIT 1
    ) AS temp
)
WHERE CouponUsed IS NULL;

UPDATE customer_churn
SET OrderCount = (
    SELECT mode_value
    FROM (
        SELECT OrderCount AS mode_value
        FROM customer_churn
        WHERE OrderCount IS NOT NULL
        GROUP BY OrderCount
        ORDER BY COUNT(*) DESC, OrderCount ASC
        LIMIT 1
    ) AS temp
)
WHERE OrderCount IS NULL;

SELECT COUNT(*) FROM customer_churn WHERE Tenure IS NULL;

SELECT COUNT(*) FROM customer_churn WHERE CouponUsed IS NULL;

SELECT COUNT(*) FROM customer_churn WHERE OrderCount IS NULL;

➢ Handle outliers in the 'WarehouseToHome' column by deleting rows where the values are greater than 100 USING THE SCRIPT

SELECT WarehouseToHome FROM customer_churn WHERE WarehouseToHome > 100;

DELETE FROM customer_churn WHERE WarehouseToHome > 100;

SELECT * FROM customer_churn WHERE WarehouseToHome > 100;

Dealing with Inconsistencies:

➢ Replace occurrences of “Phone” in the 'PreferredLoginDevice' column and “Mobile” in the 'PreferedOrderCat' column with “Mobile Phone” to ensure
uniformity USING THE SCRIPT,

UPDATE customer_churn SET PreferredLoginDevice = 'Mobile Phone'
WHERE PreferredLoginDevice = 'Phone';

UPDATE customer_churn SET PreferedOrderCat = 'Mobile Phone'
WHERE PreferedOrderCat = 'Mobile';

SELECT DISTINCT PreferredLoginDevice FROM customer_churn;

SELECT DISTINCT PreferedOrderCat FROM customer_churn;

➢ Standardize payment mode values: Replace "COD" with "Cash on Delivery" and "CC" with "Credit Card" in the PreferredPaymentMode column USING THE SCRIPT,

UPDATE customer_churn SET PreferredPaymentMode = 'Cash on Delivery'
WHERE PreferredPaymentMode = 'COD';

UPDATE customer_churn SET PreferredPaymentMode = 'Credit Card'
WHERE PreferredPaymentMode = 'CC';

SELECT DISTINCT PreferredPaymentMode FROM customer_churn;

Data Transformation: 

Column Renaming:

➢ Rename the column "PreferedOrderCat" to "PreferredOrderCat" USING THE SCRIPT,

ALTER TABLE customer_churn RENAME COLUMN PreferedOrderCat TO PreferredOrderCat;

SELECT * FROM customer_churn;

➢ Rename the column "HourSpendOnApp" to "HoursSpentOnApp" USING THE SCRIPT,

ALTER TABLE customer_churn RENAME COLUMN HourSpendOnApp TO HoursSpentOnApp;

SELECT * FROM customer_churn;

Creating New Columns:

➢ Create a new column named ‘ComplaintReceived’ with values "Yes" if the corresponding value in the ‘Complain’ is 1, and "No" otherwise USING THE SCRIPT,

ALTER TABLE customer_churn ADD COLUMN ComplaintReceived VARCHAR(3);

UPDATE customer_churn SET ComplaintReceived = CASE WHEN Complain = 1 THEN 'Yes' ELSE 'No' END;

SELECT Complain, ComplaintReceived FROM customer_churn;

➢ Create a new column named 'ChurnStatus'. Set its value to “Churned” if the corresponding value in the 'Churn' column is 1, else assign “Active” USING THE SCRIPT,

ALTER TABLE customer_churn ADD COLUMN ChurnStatus VARCHAR(10);

UPDATE customer_churn SET ChurnStatus = CASE WHEN Churn = 1 THEN 'Churned'
ELSE 'Active' END;

SELECT Churn, ChurnStatus FROM customer_churn;

SELECT ChurnStatus, COUNT(*) AS Total_Customers FROM customer_churn GROUP BY ChurnStatus;

Column Dropping:

➢ Drop the columns "Churn" and "Complain" from the table USING THE SCRIPT,

ALTER TABLE customer_churn DROP COLUMN Churn, DROP COLUMN Complain;

SELECT * FROM cutomer_churn;

Data Exploration and Analysis:
➢ Retrieve the count of churned and active customers from the dataset USING THE SCRIPT,

SELECT ChurnStatus, COUNT(CustomerID) AS Total_Customers FROM customer_churn GROUP BY ChurnStatus;

➢ Display the average tenure and total cashback amount of customers who churned USING THE SCRIPT,

SELECT  AVG(Tenure) AS Average_Tenure, SUM(CashbackAmount) AS Total_Cashback
FROM customer_churn WHERE ChurnStatus = 'Churned';

➢ Determine the percentage of churned customers who complained USING THE SCRIPT,

SELECT ROUND(SUM(CASE WHEN ComplaintReceived = 'Yes' THEN 1 ELSE 0 END) * 100.0
/ COUNT(*), 2) AS Complaint_Percentage FROM customer_churn WHERE ChurnStatus = 'Churned';

➢ Identify the city tier with the highest number of churned customers whose preferred order category is Laptop & Accessory USING THE SCRIPT,

SELECT CityTier,COUNT(CustomerID) AS Total_Customers FROM customer_churn
WHERE ChurnStatus = 'Churned' AND PreferredOrderCat = 'Laptop & Accessory'
GROUP BY CityTier ORDER BY Total_Customers DESC LIMIT 1;

➢ Identify the most preferred payment mode among active customers USING THE SCRIPT,

SELECT PreferredPaymentMode,COUNT(CustomerID) AS Total_Customers FROM customer_churn
WHERE ChurnStatus = 'Active' GROUP BY PreferredPaymentMode ORDER BY Total_Customers DESC LIMIT 1;

➢ Calculate the total order amount hike from last year for customers who are single and prefer mobile phones for ordering USING THE SCRIPT,

SELECT SUM(OrderAmountHikeFromlastYear) AS Total_OrderAmount_Hike
FROM customer_churn WHERE MaritalStatus = 'Single' AND PreferredOrderCat = 'Mobile Phone';

➢ Find the average number of devices registered among customers who used UPI as
their preferred payment mode USING THE SCRIPT,

SELECT AVG(NumberOfDeviceRegistered) AS Average_Devices_Registered
FROM customer_churn WHERE PreferredPaymentMode = 'UPI';

➢ Determine the city tier with the highest number of customers USING THE SCRIPT

SELECT CityTier,COUNT(*) AS Total_Customers
FROM customer_churn GROUP BY CityTier
ORDER BY Total_Customers DESC LIMIT 1;

➢ Identify the gender that utilized the highest number of coupons USING THE SCRIPT

SELECT Gender, SUM(CouponUsed) AS Total_Coupons_Used
FROM customer_churn GROUP BY Gender ORDER BY Total_Coupons_Used DESC LIMIT 1;

➢ List the number of customers and the maximum hours spent on the app in each
preferred order category USING THE SCRIPT

SELECT PreferredOrderCat,COUNT(*) AS Total_Customers,
MAX(HoursSpentOnApp) AS Maximum_Hours_Spent FROM customer_churn
GROUP BY PreferredOrderCat;

➢ Calculate the total order count for customers who prefer using credit cards and
have the maximum satisfaction score using the script,

SELECT SUM(OrderCount) AS Total_Order_Count
FROM customer_churn WHERE PreferredPaymentMode = 'Credit Card'
AND SatisfactionScore = (SELECT MAX(SatisfactionScore) FROM customer_churn);

➢ What is the average satisfaction score of customers who have complained using the script,

SELECT AVG(SatisfactionScore) AS Average_Satisfaction_Score
FROM customer_churn WHERE ComplaintReceived = 'Yes';

➢ List the preferred order category among customers who used more than 5
coupons using the script,

SELECT PreferredOrderCat,COUNT(*) AS Total_Customers
FROM customer_churn WHERE CouponUsed > 5 GROUP BY PreferredOrderCat
ORDER BY Total_Customers DESC;

➢ List the top 3 preferred order categories with the highest average cashback amount using the script,

SELECT PreferredOrderCat,AVG(CashbackAmount) AS Average_Cashback
FROM customer_churn GROUP BY PreferredOrderCat
ORDER BY Average_Cashback DESC LIMIT 3;

➢ Find the preferred payment modes of customers whose average tenure is 10 months and have placed more than 500 orders using the script,

SELECT PreferredPaymentMode,AVG(Tenure) AS Average_Tenure,
SUM(OrderCount) AS Total_Orders FROM customer_churn
GROUP BY PreferredPaymentMode HAVING AVG(Tenure) = 10
AND SUM(OrderCount) > 500;

➢ Categorize customers based on their distance from the warehouse to home such as 'Very Close Distance' for distances <=5km, 'Close Distance' for <=10km,
'Moderate Distance' for <=15km, and 'Far Distance' for >15km. Then, display the churn status breakdown for each distance category using the script,

SELECT CASE WHEN WarehouseToHome <= 5 THEN 'Very Close Distance'
WHEN WarehouseToHome <= 10 THEN 'Close Distance'
WHEN WarehouseToHome <= 15 THEN 'Moderate Distance'
ELSE 'Far Distance' END AS Distance_Category,
ChurnStatus,COUNT(*) AS Total_Customers
FROM customer_churn GROUP BY Distance_Category, ChurnStatus
ORDER BY Distance_Category, ChurnStatus;

➢ List the customer’s order details who are married, live in City Tier-1, and their order counts are more than the average number of orders placed by all
customers using the script,

SELECT *FROM customer_churn WHERE MaritalStatus = 'Married'
AND CityTier = 1 AND OrderCount > (SELECT AVG(OrderCount)
FROM customer_churn);

➢ a) Create a ‘customer_returns’ table in the ‘ecomm’ database and insert the
following data:

ReturnID CustomerID ReturnDate RefundAmount
1001 50022 2023-01-01 2130
1002 50316 2023-01-23 2000
1003 51099 2023-02-14 2290
1004 52321 2023-03-08 2510
1005 52928 2023-03-20 3000
1006 53749 2023-04-17 1740
1007 54206 2023-04-21 3250
1008 54838 2023-04-30 1990
using the script,

USE ecomm;

CREATE TABLE customer_returns (ReturnID INT PRIMARY KEY,
CustomerID INT, ReturnDate DATE,RefundAmount DECIMAL(10,2));

INSERT INTO customer_returns(ReturnID, CustomerID, ReturnDate, RefundAmount)VALUES
(1001, 50022, '2023-01-01', 2130),
(1002, 50316, '2023-01-23', 2000),
(1003, 51099, '2023-02-14', 2290),
(1004, 52321, '2023-03-08', 2510),
(1005, 52928, '2023-03-20', 3000),
(1006, 53749, '2023-04-17', 1740),
(1007, 54206, '2023-04-21', 3250),
(1008, 54838, '2023-04-30', 1990);

SELECT * FROM customer_returns;

b) Display the return details along with the customer details of those who have
churned and have made complaints using this script,

SELECT cr.*,cc.* FROM customer_returns cr
INNER JOIN customer_churn cc ON cr.CustomerID = cc.CustomerID
WHERE cc.ChurnStatus = '1' AND cc.ComplaintReceived = 'Yes';






