### Delphi
   - gfmtopt.IndentLen, type of Integer


### Java 
   - public Integer indentLen, type of Integer

### Uniform

* Use tab to indent
  > *Option:*  **fmt125_indent_use_tab** = **true**, type: **TFmtBoolean**.
  ```SQL
  SELECT name,
          age
  FROM   person
  WHERE  age > 30
           AND sex = 'male'
           OR grade = '1'
  ```

  > *Option:*  **fmt125_indent_use_tab** = **false**, type: **TFmtBoolean**.
  ```SQL
  SELECT name,
         age
  FROM   person
  WHERE  age > 30
         AND sex = 'male'
         OR grade = '1'
  ```