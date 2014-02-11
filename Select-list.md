#### All items in a single line if possible

```SQL
SELECT Name, ProductNumber, ListPrice AS Price
FROM Production.Product 
ORDER BY Name ASC;
```

#### Stacked items
```SQL
SELECT Name, 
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
