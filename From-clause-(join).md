* Join clause at the same level with from clause

  > *Option:*  **fmt013_join_indent** = **0**, type: **int**.

    * Do not Align first table source with following table source

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM Production.Product AS p
      LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
      ON p.ProductID = sod.ProductID
      ```

    * Align first table source with following table source

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM            Production.Product AS p
      LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
      ON p.ProductID = sod.ProductID
      ```

    * Table in join clause at new line

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM            
          Production.Product AS p
      LEFT OUTER JOIN 
          Sales.SalesOrderDetail AS sod
      ON p.ProductID = sod.ProductID
      ```

* Join clause at the sub level with from clause
    * Join table not in new line

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM Production.Product AS p
           LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
           ON p.ProductID = sod.ProductID
      ```

    * Join table in new line

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM Production.Product AS p
           LEFT OUTER JOIN 
             Sales.SalesOrderDetail AS sod ON p.ProductID = sod.ProductID
      ```


* ON condition
 * On the same line with table source

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM 
        Production.Product AS p
      LEFT OUTER JOIN Sales.SalesOrderDetail AS sod ON p.ProductID = sod.ProductID
      ```

 * On a new line 
   * Align with table source

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM 
        Production.Product AS p
      LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
                      ON p.ProductID = sod.ProductID
      ```
   * Align with JOIN keyword

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM 
        Production.Product AS p
      LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
                   ON p.ProductID = sod.ProductID
      ```
