* into item in the same line as INTO keyword

    ```SQL
    SELECT Lastname, 
           Firstname 
    INTO   Persons_backup 
    FROM   Persons 
    ```
* into item in new line, indented by 1 to n

    ```SQL
    SELECT Lastname, 
           Firstname 
    INTO   
      Persons_backup 
    FROM   Persons 
    ```
