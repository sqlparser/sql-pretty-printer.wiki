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