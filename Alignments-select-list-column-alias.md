* Select list
  * Column alias
    
    ```SQL
    SELECT DISTINCT 
           p.name      AS product, 
           p.listprice AS 'List Price', 
           p.discount  AS 'discount' 
    FROM   production.product p 
    ```
