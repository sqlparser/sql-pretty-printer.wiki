* Fit into one line if possible

    ```SQL
    INSERT INTO dbo.Points (PointValue) VALUES (CONVERT(Point, '3,4'));
    ```

* Column list/value list fit into one line if possible
    * VALUES keyword left align with INSERT keyword
 
        ```SQL
        INSERT INTO MyLinkServer.AdventureWorks2008R2.HumanResources.Department (Name, GroupName)
        VALUES (N'Public Relations', N'Executive General and Administration');
        ```
    * VALUES keyword right align with INTO keyword
 
        ```SQL
        INSERT INTO MyLinkServer.AdventureWorks2008R2.HumanResources.Department (Name, GroupName)
             VALUES (N'Public Relations', N'Executive General and Administration');
        ```

* Stacked column list
  * Comma at the end of line

    ```SQL
     INSERT INTO Sales.SalesHistory WITH (TABLOCK)
         (SalesOrderID,                   
          SalesOrderDetailID,             
          CarrierTrackingNumber,                                
          ModifiedDate)                   
     SELECT * FROM Sales.SalesOrderDetail;
    ```

  * Comma at the begin of line

    ```SQL
     INSERT INTO Sales.SalesHistory WITH (TABLOCK)
         (SalesOrderID                   
          ,SalesOrderDetailID             
          ,CarrierTrackingNumber                               
          ,ModifiedDate)                   
     SELECT * FROM Sales.SalesOrderDetail;
    ```

  * Comma at the begin of line, align columns

    ```SQL
     INSERT INTO Sales.SalesHistory WITH (TABLOCK)
         ( SalesOrderID                   
          ,SalesOrderDetailID             
          ,CarrierTrackingNumber                               
          ,ModifiedDate)                   
     SELECT * FROM Sales.SalesOrderDetail;
    ```

  * Comma at the begin of line, align columns, space between comma and column is 1 or n

    ```SQL
     INSERT INTO Sales.SalesHistory WITH (TABLOCK)
         (  SalesOrderID                   
          , SalesOrderDetailID             
          , CarrierTrackingNumber                               
          , ModifiedDate)                   
     SELECT * FROM Sales.SalesOrderDetail;
    ```

* Stacked value list
  * Comma at the end of line

    ```SQL
    INSERT INTO Production.Location WITH (XLOCK)(Name, CostRate, Availability)
    VALUES 
      (N'Final Inventory', 
       15.00, 
       80.00);
    ```

  * Comma at the begin of line

    ```SQL
    INSERT INTO Production.Location WITH (XLOCK)(Name, CostRate, Availability)
    VALUES 
      (N'Final Inventory' 
       ,15.00, 
       ,80.00);
    ```

  * Comma at the begin of line, align columns

    ```SQL
    INSERT INTO Production.Location WITH (XLOCK)(Name, CostRate, Availability)
    VALUES 
      ( N'Final Inventory' 
       ,15.00, 
       ,80.00);
    ```

  * Comma at the begin of line, align columns, space between comma and column is 1 or n
    
    ```SQL
    INSERT INTO Production.Location WITH (XLOCK)(Name, CostRate, Availability)
    VALUES 
      (  N'Final Inventory' 
       , 15.00, 
       , 80.00);
    ```
