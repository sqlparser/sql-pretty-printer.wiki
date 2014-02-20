Function name has a dedicated case option.

  ```SQL
  SELECT DEPARTMENT_ID, 
         Min(SALARY)  
  FROM   employees 
  GROUP  BY DEPARTMENT_ID  
  ```

##### Builtin function name

User can set dedicated case option for databases related builtin function, this make builtin function differs from user defined function.