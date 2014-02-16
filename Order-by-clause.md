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
 - First item in the same line as ORDER BY keyword
    + Comma at the end of line

        ```SQL
        SELECT * FROM Customers
        ORDER BY Country,
                 CustomerName;
        ```

    + Comma at the begin of line, comma align with first item.

        ```SQL
        SELECT * FROM Customers
        ORDER BY Country
                 ,CustomerName;
        ```

    + Comma at the begin of line, align items.

        ```SQL
        SELECT * FROM Customers
        ORDER BY Country
                ,CustomerName;
        ```

    + Comma at the begin of line, align items, space between comma and item from 1 to n.

        ```SQL
        SELECT * FROM Customers
        ORDER BY Country
               , CustomerName;
        ```

 - First item in new line, indented from 1 to n
    + Comma at the end of line

        ```SQL
        SELECT * FROM Customers
        ORDER BY 
           Country,
           CustomerName;
        ```

    + Comma at the begin of line, comma align with first item.

        ```SQL
        SELECT * FROM Customers
        ORDER BY 
            Country
            ,CustomerName;
        ```

    + Comma at the begin of line, align items.

        ```SQL
        SELECT * FROM Customers
        ORDER BY 
            Country
           ,CustomerName;
        ```

    + Comma at the begin of line, align items, space between comma and item from 1 to n.

        ```SQL
        SELECT * FROM Customers
        ORDER BY 
           Country
         , CustomerName;
        ```
