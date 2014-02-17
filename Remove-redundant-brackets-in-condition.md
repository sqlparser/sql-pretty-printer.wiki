Turn this SQL

  ```SQL
  SELECT * 
  FROM   syspar 
  WHERE 
    ((( (( a = b )) 
        AND ( c = d ) ))) 
  ```

into

  ```SQL
  SELECT * 
  FROM   syspar 
  WHERE 
    ( ( a = b ) 
      AND ( c = d ) ) 
  ```
