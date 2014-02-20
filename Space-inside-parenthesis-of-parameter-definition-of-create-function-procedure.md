* No space inside parenthesis

  ```SQL
  CREATE FUNCTION sales.Fn_salesbystore 
    (@storeid INT)  
  RETURNS TABLE  
  AS  
    RETURN 0; 
  ```

* One space inside parenthesis

  ```SQL
  CREATE FUNCTION sales.Fn_salesbystore 
    ( @storeid INT )  
  RETURNS TABLE  
  AS  
    RETURN 0; 
  ```
