Table name has a dedicated case option.

  ```SQL
  SELECT department_id, 
         Min( salary )  
  FROM   employees  
  GROUP  BY department_id  
  ```
