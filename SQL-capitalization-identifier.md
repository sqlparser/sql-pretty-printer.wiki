Set identifier to preferred [case option](SQL-capitalization-options).

    ```SQL
    SELECT department_id, 
           Min( salary )  
    FROM   employees  
    GROUP  BY department_id  
    ```

   * Quoted identifier
   * Prefixed identifier
   * Table name
   * Column name
   * Function name
     * Builtin function name
   * Alias
     * Column alias
   * Datatype
   * Variable
