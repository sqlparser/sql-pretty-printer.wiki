### Delphi
   - gfmtopt.case_funcname, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseFuncname, type of [TCaseOption](SQL-capitalization-options)

### Uniform

* Function name has a dedicated case option.
> *Option:*  **fmt107_case_function_name** = **init_cap**, type: **TFmtCase**.

  ```SQL
  SELECT DEPARTMENT_ID, 
         Min(SALARY)  
  FROM   employees 
  GROUP  BY DEPARTMENT_ID  
  ```

##### Builtin function name

User can set dedicated case option for databases related builtin function, this make builtin function differs from user defined function.