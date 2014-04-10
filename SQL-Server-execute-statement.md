* Parameters fit into one line
  > *Option:*  **fmt168_mssql_execute_parameters_style** = **fit_into_one_line**, type: **TFmtListStyle**.

  ```SQL
  EXEC Sptrackmember @p_member_id,'2.2',@p_weeknum 
  ```

* First parameter in newline
  > *Option:*  **fmt169_mssql_execute_parameters_in_newline** = **true**, type: **TFmtBoolean**. 

  > *Option:*  **fmt170_mssql_execute_parameters_indent** = **n**, type: **TFmtInt**. 

  ```SQL
  EXEC Sptrackmember 
    @p_member_id,'2.2',@p_weeknum 
  ```

* Align value of parameter 
  > *Option:*  **fmt177_mssql_execute_parameters_align_value** = **true**, type: **TFmtBoolean**. 

  ```SQL
    EXEC Spr_store_note 
      @NoteId      = 0, 
      @TableTypeId = @TABLE_CUSTOMER,
      @RecordId    = @CustomerId
  ```


* Stacked parameter
  > *Option:*  **fmt168_mssql_execute_parameters_style** = **stacked**, type: **TFmtListStyle**.

  * Comma at the end of line

  ```SQL
  EXEC Sptrackmember @p_member_id,
       '2.2',
       @p_weeknum 
  ```

  * Comma at the begin of line

  ```SQL
  EXEC Sptrackmember @p_member_id
       ,'2.2'
       ,@p_weeknum 
  ```

  * Comma at the begin of line, align parameters.

  ```SQL
  EXEC Sptrackmember @p_member_id
      ,'2.2'
      ,@p_weeknum 
  ```

  * Comma at the begin of line, align parameters, space between comma and variable from 1 to n

        > *Option:*  **fmt171_mssql_execute_parameters_comma_option** = **before_item_outside_list_with_n_space**, type: **TFmtCommaOption**.
    
        > *Option:*  **fmt172_mssql_execute_parameters_comma_space** = **n**, type: **int**.

  ```SQL
  EXEC  Sptrackmember @p_member_id
      , '2.2'
      , @p_weeknum 
  ```

* Format SQL inside string literal
  
  Turn this SQL:

  ```SQL
  EXECUTE ( 'CREATE TABLE AdventureWorks.dbo.SalesTbl  
  (SalesID int, SalesName varchar(10)) ; ' ) AT seattlesales; 
  ```

  into

  ```SQL
  EXECUTE ( 'CREATE TABLE adventureworks.dbo.salestbl  
               (salesid   INT, 
                salesname VARCHAR(10));' ) AT seattlesales;
  ```