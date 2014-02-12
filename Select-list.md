#### All items in a single line if possible
* select list in the same line as SELECT keyword
```SQL
SELECT Name, ProductNumber, ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

* select list in a newline 
```SQL
SELECT 
  Name, ProductNumber, ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

#### Stacked select list
* select list in the same line as SELECT keyword
```SQL
SELECT Name, 
       ProductNumber, 
       ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

* select list in new line
```SQL
SELECT 
  Name, 
  ProductNumber, 
  ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

```SQL
SELECT Name
       ,ProductNumber
       ,ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

```SQL
SELECT Name
      ,ProductNumber
      ,ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

```SQL
SELECT Name
     , ProductNumber
     , ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```
