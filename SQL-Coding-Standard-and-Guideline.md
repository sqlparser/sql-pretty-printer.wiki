Formatting refers to the indentation, alignment, and use of white space to lay out your SQL script to increase its **readability** by others.

**Consistency** is the key to producing readable code. While many can argue to merits of 3 versus 4 spaces of indentation, placement of parenthesis, etc., the real key is to adopt a formatting style and keep to it.

In the real-world, organizations adopting a standard for formatting **increase programmer productivity** by reducing variations and trivial decisions among teams of programmers. By following formatting standards, DBA   and SQL developers do not need to individually decide on the relatively trivial matters of formatting. Instead, they can spend their time and energy on the harder problems of the code solution.

## 格式化参数的说明
- 1. [这个列表中的参数](List-of-format-options)目前并没有实现，以后作为统一参数提供给用户使用。参数的格式`fmtnnn`，形如 `fmt001`
- 2. 以 `gfmtopt` 开头的格式化参数是目前在 delphi 版本的 [SQL Pretty Printer](https://dpriver.com/dlaction.php) 中实现的,会提供对应的 DLL 文件功能调用。
- 3. GSP library Java 版本也实现了一个 SQL Formatter, 里面的格式化参数在 `GFmtOpt` 中，需要和 delphi 版本的 `gfmtopt` 参数对应起来。
- 4. 因为历史的原因，现在我们需要通过一个 SQL Formatter gateway 程序，把 delphi 版本的 SQL Pretty Printer (以DLL的形式提供) 和 GSP library Java 版本 SQL Formatter
整合起来，根据情况，调用二者之间的其中一个，给用户提供 SQL formatter 服务。
- 5. 基于第4点的原因，我们先整理 DLL 和 Java 版本的 格式化参数，把功能相同的格式化参数整理出来放在本文档中。
- 6. 提供给最终用户使用的是 第1步中列出的这些参数，然后根据实际调用的是 DLL 还是 Java的程序，把参数翻译成对应的DLL 和 Java 需要的参数。 
- 7. 以 `gfmtopt` 参数为基础进行梳理，列出对应的 `GFmtOpt` 参数和 `fmtnnn`, 后两者如果没有找到，可以先空着。
- 8. ~~参数类型的梳理，参考[Align option](SQL-align-option)~~, 这部分已完成，[见这里](#types-of-format-option)
- 9. 把本页中的每个以 `gfmtopt` 开头的格式化参数找到对应的页面（如果没有，新建一个页面），[参考这个](Alignments-main-keywords), 该详情页面中需要包含 delphi, Java 和 Uniform三种参数，
并配上演示效果用的 SQL 语句，暂时没有的，可以写上 TODO。

* [Alignments](#Alignments)
* [BlankLines](#blank-linesvertical-spacing)
* [Capitalisation](#Capitalisation)
* [Case Expression<sup>*</sup>](Case-expression)
* [Comments<sup>*</sup>](Comments)
* [Create table<sup>*</sup>](Create-table-statement)
* [CTE<sup>*</sup>](Common-table-expression)
* [Declare<sup>*</sup>](Declare)
* [Default option<sup>*</sup>](Default-option)
* [Execute<sup>*</sup>](Execute)
* [Expression<sup>*</sup>](SQL-expression)
* [Identation](#Identation)
* [Insert<sup>*</sup>](Insert-statement)
* [Line number<sup>*</sup>](Line-number)
* [Line width<sup>*</sup>](Line-width)
* [Parameter<sup>*</sup>](SQL-Parameters)
* [Refactor<sup>*</sup>](Refactor)
* [Select<sup>*</sup>](#Select)
* [Subquery<sup>*</sup>](Subquery)
* [Syntax highlighting<sup>*</sup>](Syntax-highlighting)
* [Update<sup>*</sup>](Update-statement)
* [Whitespace](#Whitespace)
* [Output Type<sup>*</sup>](Output-Type)
* [Preprocessor<sup>*</sup>](Preprocessor)


### [Alignments<sup>*</sup>](Alignments)
 * [Main keywords](Alignments-main-keywords)
 * [Oracle PL/SQL operators](Align-oracle-PLSQL-operators)



### [Blank lines(vertical spacing)<sup>*</sup>](Blank-lines)
 * [Generic rules](Blank-lines(vertical-spacing)-in-multiple-SQLs)
 * [PL/SQL vertical spacing best practices standards](PL-SQL-Vertical-Spacing-Best-Practices-Standards)
 * [No blank lines between continuously SQL Server set statement](SQL-Server-set-statement)
 * [Add a blank line after SQL Server GO statement](SQL-Server-Go-Statement)



### [Capitalisation<sup>*</sup>](SQL-capitalization)
 * [Keywords](SQL-capitalization-keywords)
 - [Identifier](SQL-capitalization-identifier) 
    * [Identifier](SQL-capitalization-case-identifier) 
    * [Quoted Identifier](SQL-capitalization-Quoted-Identifier) 
    * [Prefixed Identifier](SQL-capitalization-Prefixed-identifier) 
 * [Funcname](SQL-capitalization-function) 
 * [Builtinfunc](SQL-capitalization-builtinfunc) 
 * [Datatype](SQL-capitalization-datatype) 
 * [Table Name](SQL-capitalization-table) 
 * [Column Name](SQL-capitalization-column) 
 * [Alias](SQL-capitalization-alias) 
 * [Column Alias](SQL-capitalization-column-alias) 
 * [Variable](SQL-capitalization-variable) 


 
### [Identation<sup>*</sup>](Indentation-general-indentation-size)
 - [Generic rules](SQL-indentation-general)
    * [indent](SQL-IndentLen)
    * [Use Tab](SQL-indentation-use-tab)
    * [Tab Size](SQL-indentation-tab-size)
 * [SQL fuction BEGIN/END keyword](SQL-indentation-begin-and-end--function-indent)
 * [SQL block with or without BEGIN/END keyword](SQL-block-indentation)
 * [If statement](Indentation-if-statement)
 * [PL/SQL exception](Indentation-PLSQL-exception)


### [Select<sup>*</sup>](Select) 
   - [Select List](Select-list)
      * [select column list style](select-column-list-style)
      * [select column list comma](select-column-list-comma)
      * [Align column alias](Alignments-select-list-column-alias)
   - [Into clause](Select-into-clause)
   - [From clause](From-clause)
   - [From clause(join)](From-clause-(join))
   - [Where clause](Where-clause)
   - [Group by clause](Group-by-clause)
   - [Having clause](Having-clause)
   - [Order by clause](Order-by-clause)
   - [Select as subquery](Select-as-subquery)
   

### [Whitespace<sup>*</sup>](Whitespace) 
 * Padding
   * [PL/SQL operators and keywords](Padding-PLSQL-operators-and-keywords)
   * [Space around operator of arithmetic expression](Space-around-operator-of-arithmetic-expression)
   * [Spaces precede and follow character(') literals](Padding-spaces-precede-and-follow-character-(')-literals.)
   * [Space inside parenthesis of parameter definition of create function/procedure](Space-inside-parenthesis-of-parameter-definition-of-create-function-procedure)
   * [Space inside parenthesis of expression](Space-inside-parenthesis-of-expression)
   * [Space inside parenthesis of subquery](Space-inside-parenthesis-of-subquery)
   * [Space inside parenthesis of function call](Space-inside-parenthesis-of-function-call)
   * [Space inside parenthesis of type name specification of create table statement](Space-inside-parenthesis-of-type-name-specification-of-create-table-statement)

### SQL Server
 * [Go statement](SQL-Server-Go-Statement)
 * [Set statement](SQL-Server-set-statement)
 * [Declare statement](SQL-Server-declare-statement)
 * [Execute statement](SQL-Server-execute-statement)

### [Layout reservation](SQL-layout-reservation)

### [XML-related queries](SQL-XML-related-query)

### Types of format option
 * [Align option](SQL-align-option)
 * [Align style](Align-style)
 * [Assignment Option type](Assignment-Option-type)
 * [Boolean option](SQL-format-boolean-option)
 * [Compact Mode](Compact-mode)
 * [Capitalization options](SQL-capitalization-options)
 * [Compact option type](Compact-option-type)
 * [Database vendor](SQL-DB-Vendor)
 * [EmptyLines option type](EmptyLines-option-type)
 * [Int option](SQL-format-int-option)
 * [List style](SQL-list-style)
   * [Comma option](SQL-list-comma-option)
   * [Stacked option type](Align-Style-Stacked-option-type)
 * [Logical condition operator AND OR option](SQL-logical-condition-operator-AND-OR-option)
 * [Output format](SQL-Output-format)
 * [Vertical spacing](SQL-format-vertical-spacing)
 

## [SQL refactor](SQL-refactor)

## [HTML and RTF output](SQL-HTML-and-RTF-output)


## [List of format options](List-of-format-options)

## [Comparison of new and old format options](Comparison-of-new-and-old-format-options)

## [PP V3 format options](PP-V3-format-options)

## [How SQL is organized](SQL-organisation)

## Links
 * [Free online SQL formatter](http://www.dpriver.com/pp/sqlformat.htm)
 * [SQL formatter desktop version](http://www.dpriver.com/products/sqlpp/desktop_index.php)
 * [SQL formatter for SQL Server Management Studio](http://www.dpriver.com/products/sqlpp/ssms_index.php)
 * [SQL formatter for Visual Studio](http://www.dpriver.com/products/sqlpp/vs_index.php)
 * [SQL Preview](SQL-Preview)

## [SQL FaaS (SQL Format as a Service)](SQL-FaaS)