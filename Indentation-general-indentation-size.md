![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/9221456b-e944-4082-9ac9-06277f4f4a1b)

### Delphi
- gfmtopt.IndentLen, type of integer, default is 2
- gfmtopt.UseTab, type if boolean, default is false
- gfmtopt.TabSize, type of integer, default is 2
- gfmtopt.InputTabSize, type of integer, default is 2

- gfmtopt.BEStyle_Function_BodyIndent, type of integer, default is 2
- gfmtopt.BEStyle_Block_leftBEOnNewline, type if boolean, default is true
- gfmtopt.BEStyle_Block_leftBEIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_Block_rightBEIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_BlockIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_IfElseSingleStmtIndentSize, type of integer, default is 2

### Java 
- gFmtOpt.indentLen, type of integer, default is 2
- gFmtOpt.useTab, type if boolean, default is false
- gFmtOpt.tabSize, type of integer, default is 2

- gFmtOpt.beStyleFunctionBodyIndent, type of integer, default is 2
- gFmtOpt.beStyleBlockLeftBEOnNewline, type if boolean, default is true
- gFmtOpt.beStyleBlockLeftBEIndentSize, type of integer, default is 2
- gFmtOpt.beStyleBlockRightBEIndentSize, type of integer, default is 2
- gFmtOpt.beStyleBlockIndentSize, type of integer, default is 2
- gFmtOpt.beStyleIfElseSingleStmtIndentSize, type of integer, default is 2

### Uniform  

* General indentation size([sqlid:10105284](https://gist.github.com/sqlparser/10105284))
  * fmt124_indent_generic(default:2)

* Use tab to indent
  * fmt125_indent_use_tab
    * **false**
    * true
      * fmt126_indent_tab_size(default:2)