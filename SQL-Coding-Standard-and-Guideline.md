Formatting refers to the indentation, alignment, and use of white space to lay out your SQL script to increase its **readability** by others.

**Consistency** is the key to producing readable code. While many can argue to merits of 3 versus 4 spaces of indentation, placement of parenthesis, etc., the real key is to adopt a formatting style and keep to it.

In the real-world, organizations adopting a standard for formatting **increase programmer productivity** by reducing variations and trivial decisions among teams of programmers. By following formatting standards, DBA   and SQL developers do not need to individually decide on the relatively trivial matters of formatting. Instead, they can spend their time and energy on the harder problems of the code solution.

#### Common SQL
 * Select statement
   - [Select List](Select-list)
   - [Into clause](Select-into-clause)
   - [From clause](From-clause)
   - [From clause(join)](From-clause-(join))
   - [Where clause](Where-clause)
   - [Group by clause](Group-by-clause)
   - [Having clause](Having-clause)
   - [Order by clause](Order-by-clause)
   - [Select as subquery](Select-as-subquery)
 * [Insert statement](Insert-statement)
 * [Update statement](Update-statement)
 * [Create table statement](Create-table-statement)
 * [Case expression](Case-expression)
	- gfmtopt.CaseWhenThenInSameLine, type of boolean
	- gfmtopt.Indent_CaseFromSwitch, type of integer,default is 2
	- gfmtopt.Indent_Case_Then, type of integer, default is 0
	- gfmtopt.CaseElseExprInNewline, type of boolean
	- gfmtopt.CaseThenExprInNewline, type of boolean
	- gfmtopt.CaseWhenInSamelineAsCase, type of boolean

 * [Common table expression](Common-table-expression)
 * [SQL expression/condition](SQL-expression)
 * [SQL parameters](SQL-Parameters)
 * [XML-related queries](SQL-XML-related-query)

#### Alignments
 * [Main keywords](Alignments-main-keywords)
 * [Select list column alias](Alignments-select-list-column-alias)
 * [Oracle PL/SQL operators](Align-oracle-PLSQL-operators)
 * [Field in create table](Alignment-create-table-field) 

- gfmtopt.Select_keywords_alignOption, type of TAlignOption
- gfmtopt.TrueLeft, type of boolean

#### Blank lines(vertical spacing)
 * [Generic rules](Blank-lines(vertical-spacing)-in-multiple-SQLs)
 * [PL/SQL vertical spacing best practices standards](PL-SQL-Vertical-Spacing-Best-Practices-Standards)
 * [No blank lines between continuously SQL Server set statement](SQL-Server-set-statement)
 * [Add a blank line after SQL Server GO statement](SQL-Server-Go-Statement)
 
- gfmtopt.EmptyLines, type of TEmptyLinesOption
- gfmtopt.InsertBlankLineInBatchSqls, type of boolean
- gfmtopt.NoEmptyLinesBetweenMultiSetStmts, type of boolean
- gfmtopt.OnlyInsertBlankAfterGo, type of boolean 

#### [Capitalisation](https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-capitalization-alias)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/cb8c5da0-0340-4a20-98b3-866e6b25b2d1) -->

- gfmtopt.case_keywords, type of TCaseOption
- gfmtopt.case_identifier, type of TCaseOption
- gfmtopt.case_quoted_identifier, type of TCaseOption
- gfmtopt.case_funcname, type of TCaseOption
- gfmtopt.case_builtinfunc, type of TCaseOption
- gfmtopt.case_datatype, type of TCaseOption

- gfmtopt.case_table_name, type of TCaseOption
- gfmtopt.case_column_name, type of TCaseOption
- gfmtopt.case_alias_name, type of TCaseOption
- gfmtopt.case_column_alias, type of TCaseOption
- gfmtopt.case_variable_name, type of TCaseOption
- gfmtopt.case_prefix_identitfer, type of TCaseOption

- gfmtopt.identifier_prefix_list, type of String

- gfmtopt.DictionaryFile, type of String
- gfmtopt.tableOrColumnCaseMappingFile, type of String
- gFmtOpt.wordSeparator, type of String

#### Whitespace
 * Padding
   * [PL/SQL operators and keywords](Padding-PLSQL-operators-and-keywords)
   * [Space around operator of arithmetic expression](Space-around-operator-of-arithmetic-expression)
   * [Spaces precede and follow character(') literals](Padding-spaces-precede-and-follow-character-(')-literals.)
   * [Space inside parenthesis of parameter definition of create function/procedure](Space-inside-parenthesis-of-parameter-definition-of-create-function-procedure)
   * [Space inside parenthesis of expression](Space-inside-parenthesis-of-expression)
   * [Space inside parenthesis of subquery](Space-inside-parenthesis-of-subquery)
   * [Space inside parenthesis of function call](Space-inside-parenthesis-of-function-call)
   * [Space inside parenthesis of type name specification of create table statement](Space-inside-parenthesis-of-type-name-specification-of-create-table-statement)



#### Indentation
 * [Generic rules](SQL-indentation-general)
 * [SQL block with or without BEGIN/END keyword](SQL-block-indentation)
 * [If statement](Indentation-if-statement)
 * [PL/SQL exception](Indentation-PLSQL-exception)

#### Capitalization
 * [Keywords](SQL-capitalization-keywords)
 * [Identifier](SQL-capitalization-identifier) 

#### [Layout reservation](SQL-layout-reservation)

#### [SQL refactor](SQL-refactor)

#### [HTML and RTF output](SQL-HTML-and-RTF-output)

#### SQL Server
 * [Go statement](SQL-Server-Go-Statement)
 * [Set statement](SQL-Server-set-statement)
 * [Declare statement](SQL-Server-declare-statement)
 * [Execute statement](SQL-Server-execute-statement)

#### Types of format option
 * [Capitalization options](SQL-capitalization-options)
 * [List style](SQL-list-style)
   * [Comma option](SQL-list-comma-option)
 * [Align option](SQL-align-option)
 * [Boolean option](SQL-format-boolean-option)
 * [Int option](SQL-format-int-option)
 * [Logical condition operator AND OR option](SQL-logical-condition-operator-AND-OR-option)
 * [Vertical spacing](SQL-format-vertical-spacing)
 * [Database vendor](SQL-DB-Vendor)
 * [Output format](SQL-Output-format)

#### [List of format options](List-of-format-options)

#### [Comparison of new and old format options](Comparison-of-new-and-old-format-options)

#### [PP V3 format options](PP-V3-format-options)

#### [How SQL is organized](SQL-organisation)

#### Links
 * [Free online SQL formatter](http://www.dpriver.com/pp/sqlformat.htm)
 * [SQL formatter desktop version](http://www.dpriver.com/products/sqlpp/desktop_index.php)
 * [SQL formatter for SQL Server Management Studio](http://www.dpriver.com/products/sqlpp/ssms_index.php)
 * [SQL formatter for Visual Studio](http://www.dpriver.com/products/sqlpp/vs_index.php)
 * [SQL Preview](SQL-Preview)

#### [SQL FaaS (SQL Format as a Service)](SQL-FaaS)