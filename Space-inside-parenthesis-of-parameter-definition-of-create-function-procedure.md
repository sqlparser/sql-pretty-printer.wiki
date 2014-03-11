* No space inside parenthesis
  > *Option:*  **fmt095_space_around_parameter_declaration** = **false**, type: **TFmtBoolean**.

  ```SQL
  CREATE FUNCTION sales.Fn_salesbystore 
    (@storeid INT)  
  RETURNS TABLE  
  AS  
    RETURN 0; 
  ```

* One space inside parenthesis
  > *Option:*  **fmt095_space_around_parameter_declaration** = **true**, type: **TFmtBoolean**.

  ```SQL
  CREATE FUNCTION sales.Fn_salesbystore 
    ( @storeid INT )  
  RETURNS TABLE  
  AS  
    RETURN 0; 
  ```
