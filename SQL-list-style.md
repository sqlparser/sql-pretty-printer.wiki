Define the style that how to format a list of items such as select list, order by list, parameters and etc.

* Fit into one line 

  All list items in the same line when length of total characters less than line with(80 characters), or start from the second line at the same column.  

  ```SQL
  SELECT Name, ProductNumber, ListPrice AS Price
  FROM Production.Product 
  ORDER BY Name ASC;
  ```

* Stacked

  ```SQL
  SELECT Name, 
         ProductNumber, 
         ListPrice AS Price
  FROM Production.Product
  ```