![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/a6c5cf82-6347-4c3b-a744-266c2e7673e2)


### Delphi option
- gfmtopt.Select_keywords_alignOption, type of [TAlignOption](SQL-align-option), default is left
- gfmtopt.TrueLeft, type of boolean, default is false

### Java option
- gfmtopt.selectKeywordsAlignOption, type of [TAlignOption](SQL-align-option), default is left
- TODO
 
### Unifrom option 

* Main keywords in select/insert/delete/update statement
 
  * Left align:  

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

* Select list
  * Column alias
    
    ```SQL
    SELECT DISTINCT 
           p.name      AS product, 
           p.listprice AS 'List Price', 
           p.discount  AS 'discount' 
    FROM   production.product p 
    ```

* Join clause: ON keyword
  * Left align with JOIN keyword
    
    ```SQL
    SELECT DISTINCT 
           p.name      AS product, 
           p.listprice AS 'List Price', 
           p.discount  AS 'discount' 
    FROM   production.product p 
    JOIN   production.productsubcategory s 
    ON     p.productsubcategoryid = s.productsubcategoryid 
    AND    p.id = s.id 
    ```

  * Right align with JOIN keyword

    ```SQL
    SELECT DISTINCT 
           p.name      AS product, 
           p.listprice AS 'List Price', 
           p.discount  AS 'discount' 
    FROM   production.product p 
    JOIN   production.productsubcategory s 
      ON   p.productsubcategoryid = s.productsubcategoryid 
     AND   p.id = s.id 
    ```

* Logical condition operator: AND, OR, NOT
  * Left align with WHERE keyword
    
    ```SQL
    SELECT DISTINCT 
           p.name      AS product, 
           p.listprice AS 'List Price', 
           p.discount  AS 'discount' 
    FROM   production.product p 
    JOIN   production.productsubcategory s 
    ON     p.productsubcategoryid = s.productsubcategoryid 
    AND    p.id = s.id 
    WHERE  s.name LIKE @product 
    AND    p.listprice < @maxprice 
    AND    EXISTS(SELECT * 
                  FROM   apps.per_assignments_f asg 
                  WHERE  asg.assignment_type NOT IN ( 'B' ) 
                  AND    b > 1 
                  OR     c > 2) 
    OR     p.price     = 100; 
    ```

  * Right align with WHERE keyword
    
    ```SQL
    SELECT DISTINCT 
           p.name      AS product, 
           p.listprice AS 'List Price', 
           p.discount  AS 'discount' 
    FROM   production.product p 
    JOIN   production.productsubcategory s 
      ON p.productsubcategoryid = s.productsubcategoryid 
     AND p.id = s.id 
    WHERE  s.name LIKE @product 
       AND p.listprice < @maxprice 
       AND EXISTS(SELECT * 
                  FROM   apps.per_assignments_f asg 
                  WHERE  asg.assignment_type NOT IN ( 'B' ) 
                     AND b > 1 
                      OR c > 2) 
        OR p.price     = 100;     
    ```