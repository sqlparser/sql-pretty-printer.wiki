Set identifier to preferred [case option](SQL-capitalization-options).

    ```SQL
    SELECT department_id, 
           Min( salary )  
    FROM   employees  
    GROUP  BY department_id  
    ```

   * Quoted identifier

      ```SQL
      SELECT [department_id], 
             Min( [salary] )  
      FROM   [employees]  
      GROUP  BY [department_id]  
      ```

   * Prefixed identifier

     Prefixed identifier is user defined identifier. For example, you can define identifier start with fn_ as SQL Server system function. This format option apply to all prefixed identifiers.

      ```SQL
      SELECT *
      FROM fn_virtualfilestats(DB_ID(N'AdventureWorks2012'), 2);
      ```
   * [Table name](SQL-capitalization-table)
   * [Column name](SQL-capitalization-column)
   * [Function name](SQL-capitalization-function)
   * [Alias](SQL-capitalization-alias)
   * [Datatype](SQL-capitalization-datatype)
   * [Variable](SQL-capitalization-variable)
