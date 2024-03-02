Comma option is used to set style of comma in list items, so it's valid only when used with [list option](SQL-list-style).

### 1. Type in Delphi
```delphi
TLinefeedsCommaOption = (lfAfterComma,lfBeforeComma,lfbeforeCommaWithSpace,lfNolinebreakComma);
```

### 2. Type in Java
```java
public enum TLinefeedsCommaOption {
	LfAfterComma, LfbeforeCommaWithSpace, LfBeforeComma;
}
```

### 3. Uniform Type definition
* Type name: TFmtCommaOption
* Available values:
  * value: 0, text: after_item
  * value: 1, text: after_item_with_1_space
  * value: 2, text: before_item_inside_list
  * value: 3, text: before_item_outside_list
  * value: 4, text: before_item_outside_list_with_n_space

### Samples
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

* Before item and inside list

  ```SQL
  SELECT Name
         ,ProductNumber
         ,ListPrice AS Price
  FROM Production.Product
  ```

* Before item and outside list

  ```SQL
  SELECT Name
        ,ProductNumber
        ,ListPrice AS Price
  FROM Production.Product
  ```

* Before item and outside list and preceded by 1 or n space(s) 

  ```SQL
  SELECT Name
       , ProductNumber
       , ListPrice AS Price
  FROM Production.Product
  ```