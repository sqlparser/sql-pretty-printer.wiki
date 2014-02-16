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
        CREATE TABLE dbo.mytable ( low int,
                                   high int, 
                                   myavg AS (low + high)/2 ) ;       
        ```
