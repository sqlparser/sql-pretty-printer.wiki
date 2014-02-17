* Variables fit into same line
  * First variable in the same line as DECLARE keyword

    ```SQL
    DECLARE @s VARCHAR(1000),@s2 VARCHAR(10)  
    ```

  * First variable in new line, indented by 0 or n

    ```SQL
    DECLARE 
      @s VARCHAR(1000),@s2 VARCHAR(10)  
    ```

* Stacked variables 
  * First variable in the same line as DECLARE keyword
    * Comma at the end of line

      ```SQL
      DECLARE @s VARCHAR(1000),
              @s2 VARCHAR(10)  
      ```

    * Comma at the begin of line

      ```SQL
      DECLARE @s VARCHAR(1000)
              ,@s2 VARCHAR(10)  
      ```

    * Comma at the begin of line, align variables.

      ```SQL
      DECLARE @s VARCHAR(1000)
             ,@s2 VARCHAR(10)  
      ```

    * Comma at the begin of line, align variables, space between comma and variable is 1 or n.

      ```SQL
      DECLARE @s VARCHAR(1000)
            , @s2 VARCHAR(10)  
      ```

  * First variable in new line, indented by 0 or n
    * Comma at the end of line

      ```SQL
      DECLARE 
        @s VARCHAR(1000),
        @s2 VARCHAR(10)  
      ```

    * Comma at the begin of line

      ```SQL
      DECLARE 
        @s VARCHAR(1000)
        ,@s2 VARCHAR(10)  
      ```

    * Comma at the begin of line, align variables.

      ```SQL
      DECLARE 
         @s VARCHAR(1000)
        ,@s2 VARCHAR(10)  
      ```

    * Comma at the begin of line, align variables, space between comma and variable is 1 or n.

      ```SQL
      DECLARE 
          @s VARCHAR(1000)
        , @s2 VARCHAR(10)  
      ```
