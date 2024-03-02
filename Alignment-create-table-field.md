### Delphi
   - gfmtopt.Createtable_Fieldlist_Align_option, type of TAlignOption
   - gFmtOpt.Createtable_Fieldlist_Style, type of TAlignStyle
   - gFmtOpt.Createtable_Fieldlist_Comma_option, type of TLinefeedsCommaOption

### Java 
- TODO

### Uniform   
* Align field name in create table statement
  * Left align:  
    > *Option:*  **fmt176_createtable_field_align** = **left**, type: **TFmtAlign**.

    ```SQL
    CREATE TABLE mytable ( low  int,
                           high int, 
                           myavg AS (low + high)/2 ) ;
    ```

  * Right align:  
    > *Option:*  **fmt176_createtable_field_align** = **right**, type: **TFmtAlign**.

    ```SQL
    CREATE TABLE mytable (   low  int,
                            high int, 
                           myavg AS (low + high)/2 ) ;
    ```
