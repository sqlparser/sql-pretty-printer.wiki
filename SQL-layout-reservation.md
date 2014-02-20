Keep part of SQL code layout unchanged while formatting other queries. Using **--begin_no_format** and **--end_no_format** to keep layout between these 2 tags.

Original SQL:

  ```SQL
  CREATE PROCEDURE uspnresults 
  AS 
  SELECT COUNT(contactid) FROM person.contact 
  --begin_no_format 
  SELECT COUNT(customerid) FROM sales.customer; 
  --end_no_format 
  GO 
  ```

After format:

  ```SQL
  CREATE PROCEDURE Uspnresults  
  AS  
   SELECT Count( contactid )  
   FROM   person.contact  
  
  --begin_no_format  
  SELECT Count(customerid) FROM sales.customer; 
  --end_no_format  
  GO  
  ```