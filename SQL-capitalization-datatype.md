### Delphi
   - gfmtopt.case_datatype, type of [TCaseOption](SQL-capitalization-options)


### Java 
   - public TCaseOption caseDatatype, type of [TCaseOption](SQL-capitalization-options)

### Uniform

* Datatype has a dedicated case option.
  > *Option:*  **fmt101_case_datatype** = **upper**, type: **TFmtCase**.

  ```SQL
  CREATE TABLE dept(deptno NUMBER(2), 
                    dname  VARCHAR2(14), 
                    loc    VARCHAR2(13))  
  ```

