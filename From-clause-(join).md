* Join clause at the same level with from clause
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

* First table source in the same line as FROM keyword
 * Join keyword align with FROM keyword

 * Join keyword align with first table source
      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM Production.Product AS p
           LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
           ON p.ProductID = sod.ProductID
      ```

* First table source in a new line
 * Join keyword align with FROM keyword
    * Do not Align first table source with following table source

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM 
        Production.Product AS p
      LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
                        ON p.ProductID = sod.ProductID
      ```

    * Align first table source with following table source

      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM
        Production.Product AS p
      LEFT OUTER JOIN 
        Sales.SalesOrderDetail AS sod
          ON p.ProductID = sod.ProductID
      ```

 * Join keyword align with first table source
      ```SQL
      SELECT p.Name, sod.SalesOrderID
      FROM 
        Production.Product AS p
        LEFT OUTER JOIN Sales.SalesOrderDetail AS sod
                          ON p.ProductID = sod.ProductID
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
