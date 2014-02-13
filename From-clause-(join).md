* First table source in the same line as FROM keyword
 * Join keyword align with FROM keyword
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
