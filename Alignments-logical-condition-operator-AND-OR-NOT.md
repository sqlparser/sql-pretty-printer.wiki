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