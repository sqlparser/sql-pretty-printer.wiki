### Delphi
   - gfmtopt.case_keywords, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseKeywords, type of [TCaseOption](SQL-capitalization-options)

### Uniform

* Set keywords to preferred [case option](SQL-capitalization-options).
  > *Option:*  **fmt100_case_keyword** = **upper**, type: **TFmtCase**.

  ```SQL
  SELECT department_id, 
	     Min( salary )  
  FROM   employees  
  GROUP  BY department_id  
  ```

   * [Datatype](SQL-capitalization-datatype)

##### Customized keywords

Able to define a list of customized keywords that using the same case option as normal keyword.
