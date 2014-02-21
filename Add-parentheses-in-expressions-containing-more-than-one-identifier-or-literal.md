Always use parentheses in expressions containing more than one identifier or literal. This clarifies code for inexperienced developers who are not familiar with operator precedence.

  Original SQL:
  
  ```SQL
  IF nSSN < 2.5 THEN
     <statements>
  END IF;
  ```

  Formatted SQL:

  ```SQL
  IF (nSSN < 2.5) THEN
      <statements>
  END IF;
  ```