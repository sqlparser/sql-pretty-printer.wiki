* Main keywords in select/insert/delete/update statement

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

* Select list
  * Column alias
* Join clause: ON keyword
* Logical condition operator: AND, OR, NOT