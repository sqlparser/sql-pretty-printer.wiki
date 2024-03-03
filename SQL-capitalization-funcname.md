### Delphi
   - gfmtopt.case_funcname, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseFuncname, type of [TCaseOption](SQL-capitalization-options)

### Uniform

* funcname lower
   > *Option:*  **fmt107_case_function_name** = **lower**, type: **TFmtCase**.
    ```SQL
    SELECT department_id, 
           udf1( arg1,arg2)  
    FROM   employees  
    GROUP  BY department_id  
    ```

* funcname upper
    > *Option:*  **fmt103_case_quoted_identifier** = **upper**, type: **TFmtCase**.
    ```SQL
    SELECT department_id, 
           UDF1( arg1,arg2) 
    FROM   employees  
    GROUP  BY department_id  
      ```
