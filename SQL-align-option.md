Option used to align main keywords or list items.

##### Type definition
* Type name: TFmtAlign
* Available values:
  * value: 0, text: align_left
  * value: 1, text: align_right
  * value: 2, text: align_none

##### Samples
* Align left
  * Align main keywords
  
  ```SQL
  SELECT e.employee_id, 
         d.location_id  
  FROM   employees e,departments d  
  WHERE  e.department_id = d.department_id  
  ```

  * Align list items: field name

  ```SQL
  CREATE TABLE dbo.mytable ( low  int,
                             high int, 
                             myavg AS (low + high)/2 ) ;  
  ```

* Align Right
  * Align main keywords
  
  ```SQL
  SELECT e.employee_id, 
         d.location_id  
    FROM employees e,departments d  
   WHERE e.department_id = d.department_id  
  ```

  * Align list items: field name

  ```SQL
  CREATE TABLE dbo.mytable (   low int,
                              high int, 
                             myavg AS (low + high)/2 ) ;  
  ```
