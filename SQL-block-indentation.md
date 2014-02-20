* If SQL block of create function/procedure is a single statement

  ```SQL
  CREATE PROCEDURE humanresources.Uspgetallemployees  
  AS  
     SELECT lastname, 
            firstname, 
            jobtitle, 
            department  
     FROM   humanresources.vemployeedepartment;  
  ```

* SQL block with BEGIN/END keyword

  ```SQL
  CREATE PROCEDURE humanresources.Uspgetallemployees  
  AS  
  BEGIN  
    SELECT lastname, 
           firstname, 
           jobtitle, 
           department  
    FROM   humanresources.vemployeedepartment;  
  END  
  ```
  
  * Specify indentation size of BEGIN/END keyword, indentation size of SQLs inside block related to BEGIN/END keyword.

    ```SQL
    CREATE PROCEDURE humanresources.Uspgetallemployees  
    AS  
      BEGIN  
        SELECT lastname, 
               firstname, 
               jobtitle, 
               department  
        FROM   humanresources.vemployeedepartment;  
      END  
    ```

  * BEGIN keyword can be specified not on a new line (Apply to BEGIN keyword in if/while/loop statement only )

    ```SQL
    IF @cost <= @compareprice BEGIN  
      PRINT 'These products can be purchased for less than '  
      END  
    ELSE  
      PRINT 'The prices for all products in this category exceed '
    ```
