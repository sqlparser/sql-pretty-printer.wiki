### Delphi
   - gfmtopt.case_identifier, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseIdentifier, type of [TCaseOption](SQL-capitalization-options)

### Uniform

> *Option:*  **fmt102_case_identifier** = **lower**, type: **TFmtCase**.

    ```SQL
    SELECT department_id, 
           Min( salary )  
    FROM   employees  
    GROUP  BY department_id  
    ```

   * Quoted identifier
     > *Option:*  **fmt103_case_quoted_identifier** = **lower**, type: **TFmtCase**.

      ```SQL
      SELECT [department_id], 
             Min( [salary] )  
      FROM   [employees]  
      GROUP  BY [department_id]  
      ```

   * Prefixed identifier
     > *Option:*  **fmt104_case_prefixed_identifier** = **lower**, type: **TFmtCase**.

     Prefixed identifier is user defined identifier. For example, you can define identifier start with fn_ as SQL Server system function. This format option apply to all prefixed identifiers.

      ```SQL
      SELECT *
      FROM fn_virtualfilestats(DB_ID(N'AdventureWorks2012'), 2);
      ```
   * [Table name](SQL-capitalization-table)
   * [Column name](SQL-capitalization-column)
   * [Function name](SQL-capitalization-function)
   * [Alias](SQL-capitalization-alias)
   * [Variable](SQL-capitalization-variable)
