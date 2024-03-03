### Delphi
   - gfmtopt.case_quoted_identifier, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseQuotedIdentifier, type of [TCaseOption](SQL-capitalization-options)

### Uniform

   * Quoted identifier
     > *Option:*  **fmt103_case_quoted_identifier** = **lower**, type: **TFmtCase**.

      ```SQL
      SELECT [department_id], 
             Min( [salary] )  
      FROM   [employees]  
      GROUP  BY [department_id]  
      ```