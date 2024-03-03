### Delphi
   - gfmtopt.case_alias_name, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - TODO

### Uniform

* Alias name has a dedicated case option.
> *Option:*  **fmt108_case_alias_name** = **upper**, type: **TFmtCase**.

  ```SQL
  SELECT p.NAME      AS product, 
         p.LISTPRICE AS 'list price', 
         p.DISCOUNT  AS 'DISCOUNT'  
  FROM   production.product p  
         JOIN production.productsubcategory s  
           ON p.productsubcategoryid = s.productsubcategoryid  
  ```