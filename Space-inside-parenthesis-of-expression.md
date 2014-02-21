* No space

  ```SQL
  SELECT (((a - b) - c))  
  FROM   t 
  ```

* One space

  ```SQL
  SELECT (( ( a - b ) - c ))  
  FROM   t  
  ```

* Do not use spaces between multiple parentheses or semicolons (;). Always precede the first opening parenthesis of a set with a space.

  ```SQL
  AND (((x < 5) AND (y < 5))
  OR   ((x > 5) AND (y > 5)));
  ```

  Reference: http://www.dba-oracle.com/t_plsql_coding_spacing_standards.htm