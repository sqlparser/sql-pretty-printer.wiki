* No space
  > *Option:*  **fmt098_space_padding_function_call** = **false**, type: **TFmtBoolean**.

  ```SQL
  SELECT department_id, 
         Min(salary)  
  FROM   employees  
  GROUP  BY department_id  
  ```

* One space
  > *Option:*  **fmt098_space_padding_function_call** = **true**, type: **TFmtBoolean**.

  ```SQL
  SELECT department_id, 
         Min( salary )  
  FROM   employees  
  GROUP  BY department_id  
  ```
