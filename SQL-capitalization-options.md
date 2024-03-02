### 1. Type in Delphi
```delphi
TCaseOption = (coUppercase,coLowercase,coInitCap,coNoChange,coInitCapEachWord);
```

### 2. Type in Java
```java
public enum TCaseOption {
	CoUppercase, CoLowercase, CoNoChange, CoInitCap
}
```



### 3. Unifrom Type definition
* Type name: TFmtCase
* Available values:
  * value: 0, text: uppper
  * value: 1, text: lower
  * value: 2, text: no_change
  * value: 3, text: init_cap
  * value: 4, text: init_cap_start_from_second_word
