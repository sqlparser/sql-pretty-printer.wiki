* Order by items in one line
 - First item in the same line as ORDER BY keyword

    ```SQL
    SELECT * FROM Customers
    ORDER BY Country,CustomerName;
    ```

 - First item in new line, indented from 1 to n
    ```SQL
    SELECT * FROM Customers
    ORDER BY 
      Country,CustomerName;
    ```

* Stacked order by items