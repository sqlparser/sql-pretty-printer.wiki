# THIS PAGE IS NOT USED, [PLEASE USE THIS PAGE INSTEAD](SQL-Coding-Standard-and-Guideline).

## Overview of current supported format options:
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/53a7a5d8-f91a-42f7-b1c7-d7ea3de3fde5) -->

* [Alignments](#Alignments)
* [BlankLines](#BlankLines)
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

### [Alignments](https://github.com/sqlparser/sql-pretty-printer/wiki/Alignments)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/51b752a6-56f1-4b1a-ae2f-9b6100ae8ff4) -->

- gfmtopt.Select_keywords_alignOption, type of TAlignOption
- gfmtopt.TrueLeft, type of boolean

### [BlankLines](https://github.com/sqlparser/sql-pretty-printer/wiki/Blank-lines(vertical-spacing)-in-multiple-SQLs)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/e0227ed7-eb5a-4a9b-9aae-b3d240735de1) -->

- gfmtopt.EmptyLines, type of TEmptyLinesOption
- gfmtopt.InsertBlankLineInBatchSqls, type of boolean
- gfmtopt.NoEmptyLinesBetweenMultiSetStmts, type of boolean
- gfmtopt.OnlyInsertBlankAfterGo, type of boolean

### [Capitalisation](https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-capitalization-alias)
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

### [Case Expression](https://github.com/sqlparser/sql-pretty-printer/wiki/Case-expression)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/94286985-3fee-4c99-b298-b0aaa6f06d69) -->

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

### [Create table](https://github.com/sqlparser/sql-pretty-printer/wiki/PPV3-Create-Table), [ref](https://github.com/sqlparser/sql-pretty-printer/wiki/Create-table-statement)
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

### CTE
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

### Expression
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/cdec0551-dd28-43da-96fa-60c65ccf3b1f) -->

- gfmtopt.expr_remove_redundant_brackets, type of boolean
- gfmtopt.expr_parenthesis_innewline, type of boolean
- gfmtopt.expr_concat_string_max_length, type of integer, default is 40

### [Identation](https://github.com/sqlparser/sql-pretty-printer/wiki/Indentation-general-indentation-size)
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/9221456b-e944-4082-9ac9-06277f4f4a1b) -->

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

### Parameter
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

- gfmtopt.WSPadding_OperatorArithmetic, type of boolean
- gfmtopt.WSPadding_ParenthesesInFunction, type of boolean
- gfmtopt.WSPadding_ParenthesesInExpression, type of boolean
- gfmtopt.WSPadding_ParenthesesOfSubQuery, type of boolean
- gfmtopt.WSPadding_ParenthesesInFunctionCall, type of boolean
- gfmtopt.WSPadding_ParenthesesOfTypename, type of boolean

## Output Type
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/f6140e49-5d57-40b0-a254-1c86bfb40c70) -->

- gfmtopt.OutputFmt, type of TOutputFmt
- gfmtopt.OutputVarname, type of String

## Preprocessor
<!-- ![image](https://github.com/sqlparser/sql-pretty-printer/assets/1305435/c4b14851-48e8-41f0-9e7e-42fc06615c93) -->

- gfmtopt.RemoveLinebreakBeforeParse, type of boolean
- gfmtopt.trimquotedcharofeachLine, type of boolean
- gfmtopt.QuotedCharOfEachLine, type of character (length = 1)


## Format options in prevous version

Here is the previous version of this document: http://www.dpriver.com/ppv3/index.php
