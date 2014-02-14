* First item in the same line with GROUP BY keyword

    ```SQL
    SELECT SalesOrderID, SUM(LineTotal) AS SubTotal
    FROM Sales.SalesOrderDetail AS sod
    GROUP BY SalesOrderID
    ```

* First item in new line, indented by 1 or n

    ```SQL
    SELECT SalesOrderID, SUM(LineTotal) AS SubTotal
    FROM Sales.SalesOrderDetail AS sod
    GROUP BY 
      SalesOrderID
    ```
