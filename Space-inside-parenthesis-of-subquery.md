* No space

  ```SQL
  SELECT last_name  
  FROM   employees  
  WHERE  salary > (SELECT salary  
                   FROM   employees  
                   WHERE  last_name = 'Abel'); 
  ```

* One space

  ```SQL
  SELECT last_name  
  FROM   employees  
  WHERE  salary > ( SELECT salary  
                    FROM   employees  
                    WHERE  last_name = 'Abel' ); 
  ```
