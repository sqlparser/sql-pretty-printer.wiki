### Delphi
   - gfmtopt.case_keywords, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseKeywords, type of [TCaseOption](SQL-capitalization-options)

### Uniform

* upper option
  > *Option:*  **fmt100_case_keyword** = **upper**, type: **TFmtCase**.

  ```SQL
  SELECT department_id, 
	     Min( salary )  
  FROM   employees  
  GROUP  BY department_id  
  ```

  * datatype upper option
  > *Option:*  **fmt101_case_datatype** = **upper**, type: **TFmtCase**.

  ```SQL
  CREATE TABLE dept(deptno NUMBER(2), 
                    dname  VARCHAR2(14), 
                    loc    VARCHAR2(13))  
  ```

##### Customized keywords

Able to define a list of customized keywords that using the same case option as normal keyword.
