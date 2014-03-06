* Condition in the same line as HAVING keyword
    
    > *Option:*  **fmt025_having_condition_in_newline** = **false**, type: **TFmtBoolean**.

    ```SQL
    SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders FROM (Orders
    INNER JOIN Employees
    ON Orders.EmployeeID=Employees.EmployeeID)
    GROUP BY LastName
    HAVING COUNT(Orders.OrderID) > 10;
    ```

* Condition in new line, indent from 1 to n

    > *Option:*  **fmt025_having_condition_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt026_having_condition_indent** = **n**, type: **int**.

    ```SQL
    SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders FROM (Orders
    INNER JOIN Employees
    ON Orders.EmployeeID=Employees.EmployeeID)
    GROUP BY LastName
    HAVING 
      COUNT(Orders.OrderID) > 10;
    ```