* Order items fit in the same line
  > *Option:*  **fmt027_orderby_list_style** = **fit_into_one_line**, type: **TFmtListStyle**.

  * First item in the same line as ORDER BY keyword

     ```SQL
     SELECT * FROM Customers
     ORDER BY Country,CustomerName;
     ```
  * First item in new line, indent by 1 or n

     ```SQL
     SELECT * FROM Customers
     ORDER BY 
        Country,CustomerName;
     ```
         
* Stacked order items
  * First item in the same line as ORDER BY keyword
    * Comma at the end of line 
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY Country,
                 CustomerName;
        ```    
    * Comma at the begin of line 
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY Country
                 ,CustomerName;
        ```    

    * Comma at the begin of line, align items. 
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY Country
                ,CustomerName;
        ```    

    * Comma at the begin of line, align items, space between comma and item is 1 or n
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY Country
               , CustomerName;
        ```
        
    
  * First item in new line, indent by 1 or n
    * Comma at the end of line 
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY 
          Country,
          CustomerName;
        ```    
    * Comma at the begin of line 
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY 
          Country
          ,CustomerName;
        ```    

    * Comma at the begin of line, align items. 
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY 
           Country
          ,CustomerName;
        ```    

    * Comma at the begin of line, align items, space between comma and item is 1 or n
        
        ```SQL
        SELECT * FROM Customers
        ORDER BY 
           Country
         , CustomerName;
        ```
