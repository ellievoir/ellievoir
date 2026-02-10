# Elizabeth Mullinax
*Current Management Information Systems Student at the University of Georgia* 



# Projects

## The impact of COVID-19 on Entrepeneurship, Tableau 
<img width="1989" height="1153" alt="image" src="https://github.com/user-attachments/assets/0e083cee-8de2-4ef3-bcd9-e84b3b6bc83f" />
<img width="1963" height="1146" alt="image" src="https://github.com/user-attachments/assets/81b4b03c-7a25-4a6c-855a-4aa72d2670b7" />

Something I personally noticed was that after the COVID-19 mandates, the desire for financial independence and freedom skyrocketed. Watching social media it felt like I saw posts on subjects like FI/RE (Financial Independence, Retire Early), Entrepeneurship, passive income, etc. rise. I suspected that as COVID led to mass layoffs and forced isolation that people began to look within themselves to create their income as opposseed to applying for jobs. To figure out if this was really the case, I analyzed the number of businesses formed during stay-at-home mandates and sought for a correlation between stay-at-home mandate length, the number of businesses formed, and unemployment rates. Ultimately, based on the given data there was no correlation between between stay-at-home mandate length and the number of businesses formed, but we did ultimately see an increase in non-corporate business applications after the COVID-19 pandemic. Of course there are some variables this doesn't account for such as: the IRS may have experienced delays in processing EIN applications during the COVID19 pandemic, the number of people that waited to open businesses until after the mandates were lifted, etc. I'd love to expand upon the project in the future. 


## Bar Operations Database, SQL 
<img width="911" height="1140" alt="image" src="https://github.com/user-attachments/assets/3918168f-16e3-4720-b106-b1353beca9a0" />


This is a database recording the daily operations of a bar. This was part of a group project where we developed the entity relationship model together and then worked on queries for the database seperately. Where I developed the four following queries: 
### Measure of Bartender Popularity

```
 SELECT 
  CONCAT(Employees.employeeFName,' ', Employees.employeeLName) AS Bartender, 
  SUM(Payments.paymentTips) / 
    (SQRT(SUM(LineItem.qtyOrdered)) * 
     SUM(TIMESTAMPDIFF(HOUR, ShiftLog.startTime, ShiftLog.endTime))) AS Popularity
FROM Employees
JOIN ShiftLog ON Employees.employeeID = ShiftLog.employeeID 
JOIN Orders ON Employees.employeeID = Orders.Employees_employeeID
JOIN LineItem ON Orders.orderID = LineItem.orderID
JOIN Payments ON Payments.paymentID = Orders.Payments_paymentID 
WHERE Employees.employeePosition = "Bartender" OR "Bar Supervisor" 
GROUP BY Employees.employeeFName, Employees.employeeLName
ORDER BY Popularity DESC;
```

To measure the popularity of each bartender, we used the amount of tips earned and then divided it by the square root of drinks served multiplied by the number of hours worked. This is because although tips show how likable a bartender is, the number of tips a bartender earns can be inflated by their working longer than other bartenders or serving more drinks overall. This shows bar managers which of their best-performing bartenders are.

### Where do we experience the most ingredient shrinkage?

```

WITH ExpectedConsumption AS (
SELECT Ingredients.ingredientID, Ingredients.ingredientName, SUM(LineItem.qtyOrdered*(Drink_has_Ingredients.drink_amtUsed*(Ingredients.casePrice/Ingredients.weightPerCase))) AS DrinksCost
FROM Drink_has_Ingredients
JOIN Ingredients ON Drink_has_Ingredients.ingredientID = Ingredients.ingredientID
JOIN LineItem ON Drink_has_Ingredients.drinkID = LineItem.DrinkMenu_drinkID
GROUP BY Ingredients.ingredientID, Ingredients.ingredientName) 
SELECT Ingredients.ingredientName, SUM(ConsumptionLog.total_amtUsed) - ExpectedConsumption.DrinksCost AS Shrinkage
FROM Ingredients
JOIN ExpectedConsumption ON Ingredients.ingredientID = ExpectedConsumption.ingredientID
JOIN ConsumptionLog ON Ingredients.ingredientID = ConsumptionLog.ingredientID
GROUP BY Ingredients.ingredientName, ExpectedConsumption.DrinksCost;

```

Ingredient shrinkage refers to the difference between how much of an ingredient we expect to use based on drinks served vs how much of each ingredient was actually used. This shows us how many unnecessary inventory losses bars are experiencing, if any. Some loss is normal, as spills or other accidents happen. However, this can also be a great indicator of theft. Other times, bartenders will intentionally pour more alcohol than they are allowed to earn more tips, a practice known as overpouring.
### When does the bar have the most sales?

```

SELECT 
 DAYNAME(Orders.orderTime) AS Weekday,
  CASE
    WHEN TIME(Orders.orderTime) BETWEEN '00:00:00' AND '02:00:00' THEN '12AM - 2AM'
    WHEN TIME(Orders.orderTime) BETWEEN '21:00:00' AND '23:59:59' THEN '9PM - 12AM'
    WHEN TIME(Orders.orderTime) BETWEEN '16:00:00' AND '20:59:59' THEN '4PM - 9PM'
    ELSE 'Undefined'
  END AS `Time of Day`, 
  SUM(LineItem.qtyOrdered) AS Sold
FROM LineItem
JOIN Orders ON Orders.orderID = LineItem.orderID
GROUP BY 
  DAYNAME(Orders.orderTime),
  CASE
    WHEN TIME(Orders.orderTime) BETWEEN '00:00:00' AND '02:00:00' THEN '12AM - 2AM'
    WHEN TIME(Orders.orderTime) BETWEEN '21:00:00' AND '23:59:59' THEN '9PM - 12AM'
    WHEN TIME(Orders.orderTime) BETWEEN '16:00:00' AND '20:59:59' THEN '4PM - 9PM'
    ELSE 'Undefined'
  END
ORDER BY Sold;

```
The time of night that a bar is most popular can help guide decisions on how long the bar should stay open and when. 

### How frequently do ingredients appear in our recipes?

```

SELECT Ingredients.ingredientName, COUNT(Drink_has_Ingredients.ingredientID) AS RecipesUsing
FROM Ingredients
JOIN Drink_has_Ingredients ON Ingredients.ingredientID = Drink_has_Ingredients.ingredientID
GROUP BY Ingredients.ingredientName
ORDER BY RecipesUsing;
```

Understanding what ingredients are used least, especially if those ingredients are in less popular drinks, can guide decisions on what drinks should stay on the menu and which ones shouldn't. 
