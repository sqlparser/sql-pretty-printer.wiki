* No space
  > *Option:*  **fmt097_space_padding_subquery_parenthesis** = **false**, type: **TFmtBoolean**.

  ```SQL
  SELECT last_name  
  FROM   employees  
  WHERE  salary > (SELECT salary  
                   FROM   employees  
                   WHERE  last_name = 'Abel'); 
  ```

* One space
  > *Option:*  **fmt097_space_padding_subquery_parenthesis** = **true**, type: **TFmtBoolean**.

  ```SQL
  SELECT last_name  
  FROM   employees  
  WHERE  salary > ( SELECT salary  
                    FROM   employees  
                    WHERE  last_name = 'Abel' ); 
  ```
