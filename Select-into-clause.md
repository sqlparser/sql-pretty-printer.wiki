Align AS keyword in select list.

### Delphi
- gfmtopt.IntoClauseInNewline, type of boolean

### Java 
- TODO

### Uniform

* into item in the same line as INTO keyword

  > *Option:*  **fmt005_select_into_clause_in_newline** = **false**, type: **TFmtBoolean**.

    ```SQL
    SELECT Lastname, 
           Firstname 
    INTO   Persons_backup 
    FROM   Persons 
    ```
* into item in new line, indented by 1 to n

  > *Option:*  **fmt005_select_into_clause_in_newline** = **true**, type: **TFmtBoolean**.

  > *Option:*  **fmt006_select_into_clause_indent** = **n**, type: **int**.

    ```SQL
    SELECT Lastname, 
           Firstname 
    INTO   
      Persons_backup 
    FROM   Persons 
    ```
