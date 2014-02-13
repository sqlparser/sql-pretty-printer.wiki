* First table source item in the same line as FROM keyword
 * comma after item

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM   employees e,
           departments d
    WHERE  e.department_id = d.department_id 
    ```
 * comma before item, first item align with comma

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM   employees e
           ,departments d
    WHERE  e.department_id = d.department_id 
    ```

 * comma before item, first item align following items.

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM   employees e
          ,departments d
    WHERE  e.department_id = d.department_id 
    ```
 * comma before item, first item align following items, space between comma and item is 1 or n.

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM   employees e
         , departments d
    WHERE  e.department_id = d.department_id 
    ```

* First table source item in a new line, indent from 1 to n.
 * comma after item

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM   
      employees e,
      departments d
    WHERE  e.department_id = d.department_id 
    ```
 * comma before item, first item align with comma

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM   
      employees e
      ,departments d
    WHERE  e.department_id = d.department_id 
    ```

 * comma before item, first item align following items.

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM
       employees e
      ,departments d
    WHERE  e.department_id = d.department_id 
    ```
 * comma before item, first item align following items, space between comma and item is 1 or n.

    ```SQL
    SELECT e.employee_id,
           e.last_name,
           e.department_id
    FROM
      employees e
    , departments d
    WHERE  e.department_id = d.department_id 
    ```
