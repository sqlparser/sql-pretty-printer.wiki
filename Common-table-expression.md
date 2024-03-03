![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/da3cfb69-36c4-4675-a24e-1f5a0680b910)

### Delphi
- gfmtopt.CTE_NewlineBeforeAs, type of boolean, default is true
- gfmtopt.CTEComma, type of TLinefeedsCommaOption, default is after comma
- gfmtopt.CTE_StackColumnList, type of boolean, default is false


### Java 
- TODO

### Uniform   

* AS keyword in the same line with WITH keyword
    > *Option:*  **fmt082_cte_as_in_newline** = **false**, type: **TFmtBoolean**.

  ```SQL
  WITH mycte(x) AS (SELECT x = Convert( VARCHAR(1000), 'hello' ) 
                    UNION ALL  
                    SELECT Convert( VARCHAR(1000), x + 'a' )  
                    FROM   mycte  
                    WHERE  Len( x ) < 10 
                    UNION ALL  
                    SELECT Convert( VARCHAR(1000), x + 'b' )  
                    FROM   mycte  
                    WHERE  Len( x ) < 10) 
  SELECT x  
  FROM   mycte  
  ORDER  BY Len( x ), 
            x;  
  ```

* AS keyword in new line
    > *Option:*  **fmt082_cte_as_in_newline** = **true**, type: **TFmtBoolean**.

    > *Option:*  **fmt083_cte_as_indent** = **n**, type: **int**.

  ```SQL
  WITH mycte(x) 
       AS (SELECT x = Convert( VARCHAR(1000), 'hello' ) 
           UNION ALL  
           SELECT Convert( VARCHAR(1000), x + 'a' )  
           FROM   mycte  
           WHERE  Len( x ) < 10 
           UNION ALL  
           SELECT Convert( VARCHAR(1000), x + 'b' )  
           FROM   mycte  
           WHERE  Len( x ) < 10) 
  SELECT x  
  FROM   mycte  
  ORDER  BY Len( x ), 
            x;  
  ```