* Parameters
  * Fit into one line
    
    ```SQL
    SET @a = dbo.Func1(@param1, @param2, @param3 + 1, @param4) 
    ```

  * Stacked parameters
    * Comma at the end of line

      ```SQL
      SET @a = dbo.Func1(@param1, 
                         @param2, 
                         @param3 + 1, 
                         @param4) 
      ```

    * Comma at the begin of line

      ```SQL
      SET @a = dbo.Func1(@param1
                         ,@param2 
                         ,@param3 + 1
                         ,@param4) 
      ```

    * Comma at the begin of line, align parameters

      ```SQL
      SET @a = dbo.Func1(@param1
                        ,@param2 
                        ,@param3 + 1
                        ,@param4) 
      ```

    * Comma at the begin of line, align parameters, space between comma and space is 1 or n

      ```SQL
      SET @a = dbo.Func1( @param1
                        , @param2 
                        , @param3 + 1
                        , @param4) 
      ```
