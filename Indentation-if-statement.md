Original SQL:

```SQL
IF (x < 7) THEN
IF (y < 0) THEN
<statements>
END IF;
ELSIF (x > 10) THEN
<statements>
ELSE
<statements>
END IF;
```

Formatted SQL:

```SQL
IF (x < 7) THEN
   IF (y < 0) THEN
      <statements>
   END IF;
ELSIF (x > 10) THEN
   <statements>
ELSE
   <statements>
END IF;
```

Reference: http://www.dba-oracle.com/t_plsql_indentation_standards.htm