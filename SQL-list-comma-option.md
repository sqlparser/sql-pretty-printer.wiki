Comma option is used to set style of comma in list items, so it's valid only when used with [list option](SQL-list-style).

* After item

  ```SQL
  SELECT Name,ProductNumber,ListPrice AS Price
  FROM Production.Product 
  ORDER BY Name ASC;
  ```

  ```SQL
  SELECT Name, 
         ProductNumber, 
         ListPrice AS Price
  FROM Production.Product
  ```

* After item and followed by a space 

  ```SQL
  SELECT Name, ProductNumber, ListPrice AS Price
  FROM Production.Product 
  ORDER BY Name ASC;
  ```

* Before item

  ```SQL
  SELECT Name
        ,ProductNumber
        ,ListPrice AS Price
  FROM Production.Product
  ```

* Before item and preceded by 1 or n space(s) 

  ```SQL
  SELECT Name
       , ProductNumber
       , ListPrice AS Price
  FROM Production.Product
  ```