* Fields fit into one line
  * Fields in the same line as CREATE TABLE keyword

    ```SQL
    CREATE TABLE dbo.mytable ( low int, high int, myavg AS (low + high)/2 ) ;
    ```
  * Fields in new line, indent by 1 or n

    ```SQL
    CREATE TABLE dbo.mytable 
      ( low int, high int, myavg AS (low + high)/2 ) ;
    ```

* Stacked fields
  * Fields in the same line as CREATE TABLE keyword
    * Comma in the end of line
      
        ```SQL
        CREATE TABLE dbo.mytable ( low  int,
                                   high int, 
                                   myavg AS (low + high)/2 ) ;       
        ```

    * Comma in the begin of line
      
        ```SQL
        CREATE TABLE dbo.mytable ( low   int
                                   ,high int 
                                   ,myavg AS (low + high)/2 ) ;       
        ```

    * Comma in the begin of line, align with fields
      
        ```SQL
        CREATE TABLE dbo.mytable ( low  int
                                  ,high int 
                                  ,myavg AS (low + high)/2 ) ;       
        ```

    * Comma in the begin of line, align with fields, space between comma and field in 1 or n
      
        ```SQL
        CREATE TABLE dbo.mytable (  low  int
                                  , high int 
                                  , myavg AS (low + high)/2 ) ;       
        ```

  * Fields in new line, indented by 0 or n.
    * Comma in the end of line
      
        ```SQL
        CREATE TABLE dbo.mytable ( 
          low  int,
          high int, 
          myavg AS (low + high)/2 ) ;       
        ```

    * Comma in the begin of line
      
        ```SQL
        CREATE TABLE dbo.mytable ( 
          low   int
          ,high int 
          ,myavg AS (low + high)/2 ) ;       
        ```

    * Comma in the begin of line, align with fields
      
        ```SQL
        CREATE TABLE dbo.mytable ( 
           low  int
          ,high int 
          ,myavg AS (low + high)/2 ) ;       
        ```

    * Comma in the begin of line, align with fields, space between comma and field in 1 or n
      
        ```SQL
        CREATE TABLE dbo.mytable (  
           low  int
         , high int 
         , myavg AS (low + high)/2 ) ;       
        ```

  * Left/right parentheses in new line
    * Comma in the end of line
      
        ```SQL
        CREATE TABLE dbo.mytable 
          ( 
             low  int,
             high int, 
             myavg AS (low + high)/2 
          ) ;       
        ```

    * Comma in the begin of line
      
        ```SQL
        CREATE TABLE dbo.mytable 
          ( 
             low   int
             ,high int 
             ,myavg AS (low + high)/2 
          ) ;       
        ```
    * Comma in the begin of line, align with fields
      
        ```SQL
        CREATE TABLE dbo.mytable 
          ( 
              low  int
             ,high int 
             ,myavg AS (low + high)/2 
          ) ;       
        ```
    * Comma in the begin of line, align with fields, space between comma and field in 1 or n
      
        ```SQL
        CREATE TABLE dbo.mytable 
          ( 
               low  int
             , high int 
             , myavg AS (low + high)/2 
          ) ;       
        ```

* Create table as select, indent AS keyword from 0 to n
    
    ```SQL
    CREATE TABLE suppliers
      AS (SELECT *
          FROM companies
          WHERE id > 1000);
    ```
