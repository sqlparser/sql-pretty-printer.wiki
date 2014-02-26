#### All items in a single line if possible (**fmt0001_select_list_style = fit_into_one_line**)

> **Tip:** Using **Google Drive**, you can create collaborative documents to work in real time with other users. Just check the box `Create a real time collaborative document` in the dialog options when exporting to Google Drive.

 ```
 format option: fmt0001_select_list_in_newline
 type: TFmtBoolean
 value: 0
 ``` 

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
* First select list item in the same line as SELECT keyword
 * comma after list item

    ```SQL
    SELECT Name, 
           ProductNumber, 
           ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
 * comma before list item, first item align with comma

    ```SQL
    SELECT Name
           ,ProductNumber
           ,ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```

  * comma before list item, first item align with following items

    ```SQL
    SELECT Name
          ,ProductNumber
          ,ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
  * comma before list item, first item align with following item, space between comma and list item is 1 or n

    ```SQL
    SELECT Name
         , ProductNumber
         , ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
* First select list item in new line
 * comma after list item

    ```SQL
    SELECT 
      Name, 
      ProductNumber, 
      ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
 * comma before list item, first item align with comma

    ```SQL
    SELECT 
      Name
      ,ProductNumber
      ,ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
 * comma before list item, first item align with following items

    ```SQL
    SELECT 
      Name
     ,ProductNumber
     ,ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
 * comma before list item, first item align with following items, space between comma and list item is 1 or n

    ```SQL
    SELECT 
      Name
    , ProductNumber
    , ListPrice AS Price
    FROM Production.Product 
    ORDER BY Name ASC;
    ```
