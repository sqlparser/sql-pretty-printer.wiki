Define the style that how to format a list of items such as select list, order by list, parameters and etc.

### 1. Type in Delphi
```delphi
TAlignStyle = (asStacked,asWrapped);
```

### 2. Type in Java
```java
public enum TAlignStyle {
	AsStacked, AsWrapped;
}
```

### 3. Uniform Type definition
 * Type name: TFmtListStyle
 * Available values:
  * value: 0, text: fit_into_one_line
  * value: 1, text: stacked 
  * value: 2, text: fit_into_one_line_if_possible


### Samples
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

  When items were stacked and [comma in list](SQL-list-comma-option) was put before items, then there are 2 options to align items.

  * First item align with next items

  ```SQL
  SELECT Name
        ,ProductNumber
        ,ListPrice AS Price
  FROM Production.Product
  ```

  * First item align with comma

  ```SQL
  SELECT Name
         ,ProductNumber
         ,ListPrice AS Price
  FROM Production.Product
  ```
