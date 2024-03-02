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
* [Case Expression](#Case-Expression)
* [Comments](#Comments)
* [Create table](#Create-table)
* [CTE](#CTE)
* [Declare](#Declare)
* [Default option](#Default-option)
* [Execute](#Execute)
* [Expression](#Expression)
* [Identation](#Identation)
* [Insert](#Insert)
* [Line number](#Line-number)
* [Line width](#Line-width)
* [Parameter](#Parameter)
* [Refactor](#Refactor)
* [Select](#Select)
* [Subquery](#Subquery)
* [Syntax highlighting](#Syntax-highlighting)
* [Update](#Update)
* [Whitespace](#Whitespace)
* [Output Type](#Output-Type)
* [Preprocessor](#Preprocessor)


### Alignments
 * [Main keywords](Alignments-main-keywords)
 * [Oracle PL/SQL operators](Align-oracle-PLSQL-operators)
 * [Field in create table](Alignment-create-table-field) 


- gfmtopt.TrueLeft, type of boolean

### Blank lines(vertical spacing)
 * [Generic rules](Blank-lines(vertical-spacing)-in-multiple-SQLs)
 * [PL/SQL vertical spacing best practices standards](PL-SQL-Vertical-Spacing-Best-Practices-Standards)
 * [No blank lines between continuously SQL Server set statement](SQL-Server-set-statement)
 * [Add a blank line after SQL Server GO statement](SQL-Server-Go-Statement)
 
- gfmtopt.EmptyLines, type of TEmptyLinesOption
- gfmtopt.InsertBlankLineInBatchSqls, type of boolean
- gfmtopt.NoEmptyLinesBetweenMultiSetStmts, type of boolean
- gfmtopt.OnlyInsertBlankAfterGo, type of boolean 

### [Capitalisation](https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-capitalization-alias)
 * [Keywords](SQL-capitalization-keywords)
 * [Identifier](SQL-capitalization-identifier) 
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


### [Case expression](Case-expression)
- gfmtopt.CaseWhenThenInSameLine, type of boolean
- gfmtopt.Indent_CaseFromSwitch, type of integer,default is 2
- gfmtopt.Indent_Case_Then, type of integer, default is 0
- gfmtopt.CaseElseExprInNewline, type of boolean
- gfmtopt.CaseThenExprInNewline, type of boolean
- gfmtopt.CaseWhenInSamelineAsCase, type of boolean
	
### Comments
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/dd310d8f-915f-48c1-a2ce-6fd744f57ee4) -->

- gfmtopt.WSGap_EndLineComment, type of integer,default is 2
- gfmtopt.CMT_AlignContinuouslyEndOfLineComment, type of boolean
- gfmtopt.remove_comment, type of boolean
	

### [Create table](https://github.com/sqlparser/sql-pretty-printer/wiki/Create-table-statement)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/10f1ee12-8cb0-4c9d-b5fc-86ca04d0e24d) -->

- gfmtopt.BEStyle_createtable_leftBEOnNewline, type of boolean
- gfmtopt.BEStyle_createtable_leftBEIndentSize, type of integer,default is 0

- gfmtopt.BEStyle_createtable_rightBEOnNewline, type of boolean
- gfmtopt.BEStyle_createtable_rightBEIndentSize, type of integer,default is 0

- gfmtopt.Createtable_ListitemInNewLine, type of boolean
- gFmtOpt.Createtable_fields_alignWithCreateKeyword, type of boolean

- gfmtopt.Createtable_Fieldlist_Align_option, type of TAlignOption
- gFmtOpt.Createtable_Fieldlist_Style, type of TAlignStyle
- gFmtOpt.Createtable_Fieldlist_Comma_option, type of TLinefeedsCommaOption

### [CTE](Common-table-expression)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/da3cfb69-36c4-4675-a24e-1f5a0680b910) -->
- gfmtopt.CTE_NewlineBeforeAs, type of boolean
- gfmtopt.CTEComma, type of TLinefeedsCommaOption
- gfmtopt.CTE_StackColumnList, type of boolean

### Declare
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/4ef9ff95-d8ef-4d8b-aeba-89e5e71266db) -->

- gfmtopt.LinebreakAfterDeclare, type of boolean
- gfmtopt.declare_list_style, type of TAlignStyle
- gfmtopt.declare_comma_option, type of TLinefeedsCommaOption

### Default option
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/bf4bc1c9-95a7-42dc-8bbb-beff6e90b179) -->

- gfmtopt.DefaultAlignType, type of TAlignStyle
- gfmtopt.DefaultCommaOption, type of TLinefeedsCommaOption

### Execute
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/db90cc5e-7cf6-4adb-94fc-6928242c9464) -->

- gfmtopt.exec_first_paramater_in_newline, type of boolean
- gfmtopt.exec_parameters_align_value, type of boolean
- gfmtopt.exec_parameters_style, type of TAlignStyle
- gfmtopt.exec_parameters_comma_option, type of TLinefeedsCommaOption


### [Expression](SQL-expression)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/cdec0551-dd28-43da-96fa-60c65ccf3b1f) -->

- gfmtopt.expr_remove_redundant_brackets, type of boolean
- gfmtopt.expr_parenthesis_innewline, type of boolean
- gfmtopt.expr_concat_string_max_length, type of integer, default is 40

 
### [Identation](https://github.com/sqlparser/sql-pretty-printer/wiki/Indentation-general-indentation-size)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/9221456b-e944-4082-9ac9-06277f4f4a1b) -->
 * [Generic rules](SQL-indentation-general)
 * [SQL block with or without BEGIN/END keyword](SQL-block-indentation)
 * [If statement](Indentation-if-statement)
 * [PL/SQL exception](Indentation-PLSQL-exception)
 
- gfmtopt.IndentLen, type of integer, default is 2
- gfmtopt.UseTab, type if boolean
- gfmtopt.TabSize, type of integer, default is 2
- gfmtopt.InputTabSize, type of integer, default is 2

- gfmtopt.BEStyle_Function_BodyIndent, type of integer, default is 2
- gfmtopt.BEStyle_Block_leftBEOnNewline, type if boolean
- gfmtopt.BEStyle_Block_leftBEIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_Block_rightBEIndentSize , type of integer, default is 2
- gfmtopt.BEStyle_BlockIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_IfElseSingleStmtIndentSize, type of integer, default is 2


### [Insert](https://github.com/sqlparser/sql-pretty-printer/wiki/Insert-statement)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/11592668-9c15-4895-8327-4c87f3ae4141) -->

- gFmtOpt.Insert_Columnlist_Style, type of TAlignStyle 
- gFmtOpt.Insert_Valuelist_Style, type of TAlignStyle 
- gFmtOpt.DefaultCommaOption, type of  TLinefeedsCommaOption 
- gfmtopt.Insert_Parenthesis_in_separate_line, type of boolean
- gfmtopt.Insert_Indent_Select, type of boolean
- gfmtopt.Insert_Columns_Per_line, type of integer, default is 0

### Line number
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/0ee6fc40-83b4-448e-8e77-fd4507ef9c1b) -->

- gfmtopt.linenumber_enabled, type of boolean
- gfmtopt.linenumber_0_based, type of boolean
- gfmtopt.linenumber_leftmargin, type of integer, default is 0
- gfmtopt.linenumber_rightmargin, type of integer, default is 2

### Line width
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/fd717fac-bf23-480f-9f2f-f539142fb131) -->

- gfmtopt.LineWidth, type of integer, default is 999
- gfmtopt.CompactMode, type of TCompactMode  

 
### [Parameter](SQL-Parameters)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/3652280b-11a0-44df-9a91-0da7fb34c711) -->

- gfmtopt.BEStyle_Function_leftBEOnNewline, type of boolean
- gfmtopt.BEStyle_Function_leftBEIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_Function_rightBEOnNewline, type of boolean
- gfmtopt.BEStyle_Function_rightBEIndentSize, type of integer, default is 2
- gfmtopt.BEStyle_Function_FirstParamInNewline, type of boolean
- gfmtopt.Parameters_Style, type of TAlignStyle
- gfmtopt.Parameters_Comma, type of TLinefeedsCommaOption
- gfmtopt.functioncall_Parameters_Style, type of TAlignStyle
- gfmtopt.functioncall_Parameters_Comma, type of TLinefeedsCommaOption
- gfmtopt.Parameters_align_datatype, type of boolean

### Refactor
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/7c968d50-11c4-4b27-a4d5-6ad23b4a1d42) -->

- gFmtOpt.addMissingSemicolon, type of boolean

The following option is not public available yet:
- gfmtopt.MDF_KeepStmtTerminator, type of integer, 0: No change, 1: Add if possible, 2: Remove is possible
- gfmtopt.MDF_WrapParenthesisIfCondition, type of boolean
- gfmtopt.MDF_WrapBeginEndIf, type of boolean


### Select 
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/f510a95f-a260-4dae-8fe5-7c58c9ef76eb) -->
   - [Select List](Select-list)
      * [Align column alias](Alignments-select-list-column-alias)
   - [Into clause](Select-into-clause)
   - [From clause](From-clause)
   - [From clause(join)](From-clause-(join))
   - [Where clause](Where-clause)
   - [Group by clause](Group-by-clause)
   - [Having clause](Having-clause)
   - [Order by clause](Order-by-clause)
   - [Select as subquery](Select-as-subquery)
   
- gfmtopt.Select_Columnlist_Style, type of TAlignStyle
- gfmtopt.Select_Columnlist_Comma, type of TLinefeedsCommaOption
- gfmtopt.SelectItemInNewLine, type of boolean
- gfmtopt.AlignAliasInSelectList, type of boolean
- gfmtopt.Select_fromclause_Style, type of TAlignStyle
- gfmtopt.Select_fromclause_Comma, type of TLinefeedsCommaOption
- gfmtopt.FromClauseInNewLine, type of boolean
- gfmtopt.Select_FromclauseJoinOnInNewline, type of boolean
- gfmtopt.AlignJoinWithFromKeyword, type of boolean
- gfmtopt.AndOrUnderWhere, type of boolean
- gfmtopt.TreatDistinctAsVirtualColumn, type of boolean
- gfmtopt.IntoClauseInNewline, type of boolean
- gfmtopt.WhereClauseInNewline, type of boolean
- gfmtopt.HavingClauseInNewline, type of boolean
- gfmtopt.GroupByClauseInNewline, type of boolean
- gfmtopt.OrderByClauseInNewline, type of boolean
- gfmtopt.Select_Groupby_Style, type of TAlignStyle
- gfmtopt.Select_Orderby_Style, type of TAlignStyle
- gFmtOpt.LinefeedsAndOr_option, type of TLinefeedsAndOrOption
- gfmtopt.AlignAndOrWithOnInJoinClause, type of boolean
- gfmtopt.AlignAliasInFromClause, type of boolean
- gfmtopt.WhereClauseAlignExpr, type of boolean
- gfmtopt.Select_FromclauseJoinConditionInNewline, type of boolean
- gFmtOpt.commaInsideList, type of boolean
- gFmtOpt.AlignJoinCondition, type of boolean
- gFmtOpt.keepCommentAfterColumn, type of boolean

### Subquery
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/c3e0fd8a-32c5-4380-9baf-95e60cd506ff) -->

- gfmtopt.Subquery_Newline_After_IN, type of boolean
- gfmtopt.Subquery_Newline_After_EXISTS, type of boolean
- gfmtopt.Subquery_Newline_After_ComparisonOperator, type of boolean
- gfmtopt.Subquery_Newline_Before_ComparisonOperator, type of boolean

### Syntax highlighting
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/704daf37-72b8-49b2-bf3f-5697e58e0442) -->

- gfmtopt.HighlightingFontname, type of String
- gfmtopt.HighlightingFontSize, type of Integer, default is 10

 
### [Update](https://github.com/sqlparser/sql-pretty-printer/wiki/Update-statement)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/b3e426bc-9bc6-4038-bda5-dbc3fbb254ab) -->

- gfmtopt.Update_Columnlist_Style, type of TAlignStyle
- gfmtopt.update_set_clause_inNewLine, type of boolean
- gfmtopt.update_from_clause_inNewLine, type of boolean

### [Whitespace](https://github.com/sqlparser/sql-pretty-printer/wiki/Space-around-operator-of-arithmetic-expression) 
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/84c9a7fb-36f7-4522-a763-fa4dc263b852) -->

 * Padding
   * [PL/SQL operators and keywords](Padding-PLSQL-operators-and-keywords)
   * [Space around operator of arithmetic expression](Space-around-operator-of-arithmetic-expression)
   * [Spaces precede and follow character(') literals](Padding-spaces-precede-and-follow-character-(')-literals.)
   * [Space inside parenthesis of parameter definition of create function/procedure](Space-inside-parenthesis-of-parameter-definition-of-create-function-procedure)
   * [Space inside parenthesis of expression](Space-inside-parenthesis-of-expression)
   * [Space inside parenthesis of subquery](Space-inside-parenthesis-of-subquery)
   * [Space inside parenthesis of function call](Space-inside-parenthesis-of-function-call)
   * [Space inside parenthesis of type name specification of create table statement](Space-inside-parenthesis-of-type-name-specification-of-create-table-statement)


- gfmtopt.WSPadding_OperatorArithmetic, type of boolean
- gfmtopt.WSPadding_ParenthesesInFunction, type of boolean
- gfmtopt.WSPadding_ParenthesesInExpression, type of boolean
- gfmtopt.WSPadding_ParenthesesOfSubQuery, type of boolean
- gfmtopt.WSPadding_ParenthesesInFunctionCall, type of boolean
- gfmtopt.WSPadding_ParenthesesOfTypename, type of boolean

### [XML-related queries](SQL-XML-related-query)
 
## Output Type
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/f6140e49-5d57-40b0-a254-1c86bfb40c70) -->

- gfmtopt.OutputFmt, type of TOutputFmt
- gfmtopt.OutputVarname, type of String

## Preprocessor
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/c4b14851-48e8-41f0-9e7e-42fc06615c93) -->

- gfmtopt.RemoveLinebreakBeforeParse, type of boolean
- gfmtopt.trimquotedcharofeachLine, type of boolean
- gfmtopt.QuotedCharOfEachLine, type of character (length = 1)
	



### [Layout reservation](SQL-layout-reservation)

### [SQL refactor](SQL-refactor)

### [HTML and RTF output](SQL-HTML-and-RTF-output)

### SQL Server
 * [Go statement](SQL-Server-Go-Statement)
 * [Set statement](SQL-Server-set-statement)
 * [Declare statement](SQL-Server-declare-statement)
 * [Execute statement](SQL-Server-execute-statement)

### Types of format option
 * [Align option](SQL-align-option)
 * [Assignment Option type](Assignment-Option-type)
 * [Boolean option](SQL-format-boolean-option)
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

### [List of format options](List-of-format-options)

### [Comparison of new and old format options](Comparison-of-new-and-old-format-options)

### [PP V3 format options](PP-V3-format-options)

### [How SQL is organized](SQL-organisation)

### Links
 * [Free online SQL formatter](http://www.dpriver.com/pp/sqlformat.htm)
 * [SQL formatter desktop version](http://www.dpriver.com/products/sqlpp/desktop_index.php)
 * [SQL formatter for SQL Server Management Studio](http://www.dpriver.com/products/sqlpp/ssms_index.php)
 * [SQL formatter for Visual Studio](http://www.dpriver.com/products/sqlpp/vs_index.php)
 * [SQL Preview](SQL-Preview)

### [SQL FaaS (SQL Format as a Service)](SQL-FaaS)