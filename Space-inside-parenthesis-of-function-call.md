* No space

  ```SQL
  SELECT department_id, 
         Min(salary)  
  FROM   employees  
  GROUP  BY department_id  
  ```

* One space

  ```SQL
  SELECT department_id, 
         Min( salary )  
  FROM   employees  
  GROUP  BY department_id  
  ```
