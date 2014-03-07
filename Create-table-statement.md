* Create table fit into one line
  > *Option:*  **fmt068_createtable_fit_into_one_line** = **true**, type: **TFmtBoolean**.

  Try to fit statement into one line when length less than line width, it's this option is false, then won't try to do this.

    ```SQL
    CREATE TABLE dbo.mytable ( low int, high int, myavg AS (low + high)/2 ) ;
    ```

* Field list style
  * Fit into one line
    > *Option:*  **fmt069_createtable_field_list_style** = **fit_into_one_line**, type: **TFmtListStyle**.

    ```SQL
    CREATE TABLE dbo.mytable 
      ( low int, high int, myavg AS (low + high)/2 ) ;
    ```


  * Stacked
    > *Option:*  **fmt069_createtable_field_list_style** = **stacked**, type: **TFmtListStyle**.

    ```SQL
    CREATE TABLE dbo.mytable ( low  int,
                               high int, 
                               myavg AS (low + high)/2 ) ;       
    ```

    * Comma in the end of line
      
        > *Option:*  **fmt070_createtable_field_list_comma_option** = **after_item**, type: **TFmtCommaOption**.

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
        > *Option:*  **fmt070_createtable_field_list_comma_option** = **before_item_outside_list_with_n_space**, type: **TFmtCommaOption**.

        > *Option:*  **fmt071_createtable_field_list_comma_space** = **n**, type: **int**.

        ```SQL
        CREATE TABLE dbo.mytable (  low  int
                                  , high int 
                                  , myavg AS (low + high)/2 ) ;       
        ```

* Style of field list block
    > *Option:*  **fmt072_createtable_field_list_start_parenthesis_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt073_createtable_field_list_start_parenthesis_indent** = **n**, type: **int**.

    > *Option:*  **fmt074_createtable_field_list_end_parenthesis_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt075_createtable_field_list_end_parenthesis_indent** = **n**, type: **int**.
 
    > *Option:*  **fmt076_createtable_field_list_first_field_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt077_createtable_field_list_first_field_indent** = **n**, type: **int**.

    ```SQL
    CREATE TABLE dbo.mytable 
      ( 
        low  int,
        high int, 
        myavg AS (low + high)/2 
      ) ;       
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
