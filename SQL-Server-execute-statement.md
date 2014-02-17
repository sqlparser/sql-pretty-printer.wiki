* Parameters fit into one line

  ```SQL
  EXEC Sptrackmember @p_member_id,'2.2',@p_weeknum 
  ```

* Stacked parameter
  * Comma at the end of line

  ```SQL
  EXEC Sptrackmember @p_member_id,
       '2.2',
       @p_weeknum 
  ```

  * Comma at the begin of line

  ```SQL
  EXEC Sptrackmember @p_member_id
       ,'2.2'
       ,@p_weeknum 
  ```

  * Comma at the begin of line, align parameters.

  ```SQL
  EXEC Sptrackmember @p_member_id
      ,'2.2'
      ,@p_weeknum 
  ```

  * Comma at the begin of line, align parameters, space between comma and variable from 1 to n

  ```SQL
  EXEC  Sptrackmember @p_member_id
      , '2.2'
      , @p_weeknum 
  ```

* Format SQL inside string literal
  
  Turn this SQL:

  ```SQL
  EXECUTE ( 'CREATE TABLE AdventureWorks.dbo.SalesTbl  
  (SalesID int, SalesName varchar(10)) ; ' ) AT seattlesales; 
  ```

  into

  ```SQL
  EXECUTE ( 'CREATE TABLE adventureworks.dbo.salestbl  
               (salesid   INT, 
                salesname VARCHAR(10));' ) AT seattlesales;
  ```