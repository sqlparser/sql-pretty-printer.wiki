* Subquery at the same line with IN keyword

  ```SQL
  SELECT SUM (Sales) FROM Store_Information
  WHERE Store_Name IN (SELECT Store_Name FROM Geography
                       WHERE Region_Name = 'West');
  ```

* Subquery in new line after IN keyword

  ```SQL
  SELECT SUM (Sales) FROM Store_Information
  WHERE Store_Name IN 
         (SELECT Store_Name FROM Geography
          WHERE Region_Name = 'West');
  ```

* Subquery in the same line with EXISTS keyword

  ```SQL
  SELECT SUM(Sales) FROM Store_Information
  WHERE EXISTS (SELECT * FROM Geography
                WHERE Region_Name = 'West');
  ```

* Subquery in new line after EXISTS keyword

  ```SQL
  SELECT SUM(Sales) FROM Store_Information
  WHERE EXISTS 
        (SELECT * FROM Geography
         WHERE Region_Name = 'West');
  ```

* Subquery in the same line with comparison operator

  ```SQL
  SELECT SUM (Sales) FROM Store_Information
  WHERE Store_Name = (SELECT Store_Name FROM Geography
                       WHERE Region_Name = 'West');
  ```

* Subquery in new line after comparison operator

  ```SQL
  SELECT SUM (Sales) FROM Store_Information
  WHERE Store_Name =
         (SELECT Store_Name FROM Geography
          WHERE Region_Name = 'West');
  ```

* Put comparison operator after subquery into new line
  ```SQL
  SELECT [CategoryID] AS [CategoryId], 
  FROM   [dbo].[Categories] 
  WHERE  (SELECT Sum([LPA_L1].[UnitsInStock]) AS [LPAV_] 
               FROM   (SELECT [CategoryID] AS [CategoryId], 
                       FROM   [dbo].[Products] 
                       WHERE  [Products].[CategoryID] 
                            = [Categories].[CategoryID] ) [LPA_L1])
         > @p2 
  ``` 
