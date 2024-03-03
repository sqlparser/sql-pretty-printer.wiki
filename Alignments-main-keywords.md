 Main keywords in select/insert/delete/update statement

### Delphi option
- gfmtopt.Select_keywords_alignOption, type of [TAlignOption](SQL-align-option)

### Java option
- public TAlignOption selectKeywordsAlignOption, type of [TAlignOption](SQL-align-option)
 
### Unifrom option 

  * Left align:  
    > *Option:*  **fmt088_align_main_keyword** = **left**, type: **TFmtAlign**.

    ```SQL
    DELETE FROM job_history jh  
    WHERE  employee_id = (SELECT employee_id  
                          FROM   employee e  
                          WHERE  jh.employee_id = e.employee_id  
                                 AND start_date = (SELECT Min(start_date)  
                                                   FROM   job_history jh  
                                                   WHERE  jh.employee_id = e.employee_id)  
                                 AND 5 > (SELECT Count( * )  
                                          FROM   job_history jh  
                                          WHERE  jh.employee_id = e.employee_id  
                                          GROUP  BY employee_id  
                                          HAVING Count( * ) >= 4)); 
    ```
  
    ```SQL
    INSERT INTO employees 
                (employee_id, 
                 first_name, 
                 department_id)  
    VALUES     (113, 
                'Louis', 
                100); 
                
    ```
  
    ```SQL
    UPDATE employees  
    SET    department_id = 70  
    WHERE  employee_id = 113;  
    ```
  
  * Right align:
    > *Option:*  **fmt088_align_main_keyword** = **right**, type: **TFmtAlign**.

    ```SQL
    DELETE FROM job_history jh  
     WHERE employee_id = (SELECT employee_id  
                            FROM employee e  
                           WHERE jh.employee_id = e.employee_id  
                                 AND start_date = (SELECT Min(start_date)  
                                                     FROM job_history jh  
                                                    WHERE jh.employee_id = e.employee_id)  
                                 AND 5 > (SELECT Count( * )  
                                            FROM job_history jh  
                                           WHERE jh.employee_id = e.employee_id  
                                           GROUP BY employee_id  
                                          HAVING Count( * ) >= 4));  
    
    ```  
  
    ```SQL
    INSERT INTO employees 
                (employee_id, 
                 first_name, 
                 department_id)  
         VALUES(113, 
                'Louis', 
                100);  
    ```
  
    ```SQL
    UPDATE employees  
       SET department_id = 70  
     WHERE employee_id = 113; 
    ```