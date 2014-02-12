* First table source item in the same line as FROM keyword

    ```SQL
    SELECT TerritoryID, Name
    FROM Sales.SalesTerritory
    ORDER BY TerritoryID ;
    ```
* First table source item in a new line, indent from 1 to n.

    ```SQL
    SELECT TerritoryID, Name
    FROM 
      Sales.SalesTerritory
    ORDER BY TerritoryID ;
    ```
