#### Parameter declaration
##### Parameter style
* Fit into one line
  > *Option:*  **fmt151_parameter_list_style** = **fit_into_one_line**, type: **TFmtListStyle**.

  ```SQL
  CREATE FUNCTION dbo.Fn_gettoporders(@custid AS INT,@n AS INT, @test AS CHAR)  
  RETURNS TABLE  
  AS  
    RETURN  
      SELECT TOP(@n) *  
      FROM   sales.salesorderheader  
      WHERE  customerid = @custid  
      ORDER  BY totaldue DESC  
  
  GO        
  ```

* Stacked
  > *Option:*  **fmt151_parameter_list_style** = **stacked**, type: **TFmtListStyle**.

  ```SQL
  CREATE FUNCTION dbo.Fn_gettoporders(
     @custid AS INT,
     @n AS INT, 
     @test AS CHAR)  
  RETURNS TABLE  
  AS  
    <function body>  
  GO        
  ```

  * Comma at the end of line
    > *Option:*  **fmt152_parameter_list_comma_option** = **after_item**, type: **TFmtCommaOption**.

    ```SQL
    CREATE FUNCTION dbo.Fn_gettoporders(
       @custid AS INT,
       @n AS INT, 
       @test AS CHAR)  
    RETURNS TABLE  
    AS  
      <function body>  
    GO        
    ```

  * Comma at the begin of line
    > *Option:*  **fmt152_parameter_list_comma_option** = **before_item**, type: **TFmtCommaOption**.

    ```SQL
    CREATE FUNCTION dbo.Fn_gettoporders(
       @custid AS INT
       ,@n AS INT 
       ,@test AS CHAR)  
    RETURNS TABLE  
    AS  
      <function body>  
    GO        
    ```

  * Comma at the begin of line, align parameters.
    > *Option:*  **fmt152_parameter_list_comma_option** = **before_item_outside_list**, type: **TFmtCommaOption**.

    ```SQL
    CREATE FUNCTION dbo.Fn_gettoporders(
        @custid AS INT
       ,@n AS INT 
       ,@test AS CHAR)  
    RETURNS TABLE  
    AS  
      <function body>  
    GO        
    ```

  * Comma at the begin of line, align parameters, space between comma and space is 1 or n
    > *Option:*  **fmt152_parameter_list_comma_option** = **before_item_outside_list_with_n_space**, type: **TFmtCommaOption**.

    > *Option:*  **fmt153_parameter_list_comma_space** = **n**, type: **int**.

    ```SQL
    CREATE FUNCTION dbo.Fn_gettoporders(
          @custid AS INT
       ,  @n AS INT 
       ,  @test AS CHAR)  
    RETURNS TABLE  
    AS  
      <function body>  
    GO        
    ```

##### Parameter list block
    > *Option:*  **fmt154_parameter_list_start_parenthesis_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt155_parameter_list_start_parenthesis_indent** = **n**, type: **int**.

    > *Option:*  **fmt156_parameter_list_end_parenthesis_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt157_parameter_list_end_parenthesis_indent** = **n**, type: **int**.
 
    > *Option:*  **fmt158_parameter_list_first_item_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt159_parameter_list_first_item_indent** = **n**, type: **int**.

  ```SQL
  CREATE FUNCTION dbo.Fn_gettoporders
    (
      @custid AS INT,
      @n      AS INT, 
      @test   AS CHAR
    )  
  RETURNS TABLE  
  AS  
    <function body>  
  GO        
  ```


##### Parameter align data type
> *Option:*  **fmt160_parameter_list_align_data_type** = **true**, type: **TFmtBoolean**.


  ```SQL
  CREATE FUNCTION dbo.Fn_gettoporders(
      @custid AS INT,
      @n      AS INT, 
      @test   AS CHAR)  
  RETURNS TABLE  
  AS  
    <function body>  
  GO        
  ```

##### [IN and OUT keywords in parameter declaration](Align-the-IN-and-OUT-keywords-of-parameter-declaration)

  
* [Create function/procedure](SQL-Server-create-function-procedure)

##### Parameter in function call
 * [SQL function](SQL-function)
 * [PL/SQL Parameters in function call](Align-parameters-in-function-call)
