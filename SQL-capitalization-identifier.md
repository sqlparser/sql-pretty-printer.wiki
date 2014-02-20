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

     Prefixed identifier is a user defined identifier, such as you can define identifier start with fn_ as SQL Server system function. All those identifiers obeys case option defined here.

      ```SQL
      SELECT *
      FROM fn_virtualfilestats(DB_ID(N'AdventureWorks2012'), 2);
      ```

   * Table name
   * Column name
   * Function name
     * Builtin function name
   * Alias
     * Column alias
   * Datatype
   * Variable
