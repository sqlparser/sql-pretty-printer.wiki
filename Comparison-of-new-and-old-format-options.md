* fmt001_select_list_style ===> Select_Columnlist_Style
* fmt002_select_list_in_newline ===> SelectItemInNewLine
* fmt003_select_list_comma_option ===> Select_Columnlist_Comma
* fmt004_select_list_comma_space 
* fmt005_select_into_clause_in_newline ===> IntoClauseInNewline
* fmt006_select_into_clause_indent
* fmt007_select_table_list_style ===> Select_fromclause_Style
* fmt008_select_list_indent 
* fmt009_select_table_in_newline ===> FromClauseInNewLine
* fmt010_select_table_indent 
* fmt011_select_table_list_comma_option ===> Select_fromclause_Comma
* fmt012_select_table_list_comma_space 
* fmt013_join_indent ===> AlignJoinWithFromKeyword
* fmt014_join_table_in_newline
* fmt015_join_table_indent
* fmt016_join_on_in_newline ===> **Select_FromclauseJoinOnInNewline**
* <=== AlignAndOrWithOnInJoinClause 
* fmt017_where_condition_in_newline ===> WhereClauseInNewline
* fmt018_where_condition_indent
* fmt019_where_condition_andor ===> LinefeedsAndOr_option
* <=== AndOrUnderWhere
* <=== WhereClauseAlignExpr
* fmt020_groupby_list_style ===> Select_Groupby_Style
* fmt021_groupby_list_in_newline ===> GroupByClauseInNewline
* fmt022_groupby_list_indent
* fmt023_groupby_list_comma_option
* fmt024_groupby_list_comma_space
* fmt025_having_condition_in_newline ===> HavingClauseInNewline
* fmt026_having_condition_indent 
* fmt027_orderby_list_style ===> Select_Orderby_Style
* fmt028_orderby_list_in_newline ===> OrderByClauseInNewline
* fmt029_orderby_list_indent
* fmt030_orderby_list_comma_option
* fmt031_orderby_list_comma_space
* fmt032_subquery_in_newline 
* fmt033_subquery_start_parenthesis_in_newline ===> Subquery_Newline_After_IN, Subquery_Newline_After_EXISTS, Subquery_Newline_After_ComparisonOperator, Subquery_Newline_Before_ComparisonOperator
* fmt034_subquery_start_parenthesis_indent
* fmt035_subquery_end_parenthesis_in_newline
* fmt036_subquery_end_parenthesis_indent
* fmt037_subquery_select_keyword_in_newline
* fmt038_subquery_select_keyword_indent
* <=== TreatDistinctAsVirtualColumn
* fmt039_insert_fit_into_one_line
* fmt040_insert_column_list_style ===> Insert_Columnlist_Style
* fmt041_insert_value_list_style ===> Insert_Valuelist_Style
* fmt042_insert_column_list_comma_option
* fmt043_insert_column_list_comma_space
* fmt044_insert_column_list_start_parenthesis_in_newline ===> Insert_Parenthesis_in_separate_line
* fmt045_insert_column_list_start_parenthesis_indent
* fmt046_insert_column_list_end_parenthesis_in_newline  ===> Insert_Parenthesis_in_separate_line
* fmt047_insert_column_list_end_parenthesis_indent
* fmt048_insert_column_list_first_column_in_newline
* fmt049_insert_column_list_first_column_indent
* fmt050_insert_value_list_start_parenthesis_in_newline ===> Insert_Parenthesis_in_separate_line
* fmt051_insert_value_list_start_parenthesis_indent
* fmt052_insert_value_list_end_parenthesis_in_newline ===> Insert_Parenthesis_in_separate_line
* fmt053_insert_value_list_end_parenthesis_indent
* fmt054_insert_value_list_first_value_in_newline
* fmt055_insert_value_list_first_value_indent
* fmt056_insert_subquery_indent
* <=== Insert_Columns_Per_line
* fmt057_update_table_in_new_line
* fmt058_update_from_table_in_new_line
* fmt059_update_set_clause_in_new_line
* fmt060_update_where_condition_in_new_line
* fmt061_update_table_indent
* fmt062_update_from_table_indent
* fmt063_update_set_clause_indent
* fmt064_update_where_condition_indent
* fmt065_update_set_clause_list_style ===> **Update_Columnlist_Style**
* fmt066_update_set_clause_list_comma_option
* fmt067_update_set_clause_list_comma_space
* fmt068_createtable_fit_into_one_line
* fmt069_createtable_field_list_style ===> **Createtable_Fieldlist_Style**
* fmt070_createtable_field_list_comma_option ===> **Createtable_Fieldlist_Comma_option**
* fmt071_createtable_field_list_comma_space
* fmt072_createtable_field_list_start_parenthesis_in_newline ===> **BEStyle_createtable_leftBEOnNewline**
* fmt073_createtable_field_list_start_parenthesis_indent ===> **BEStyle_createtable_leftBEIndentSize**
* fmt074_createtable_field_list_end_parenthesis_in_newline ===> **BEStyle_createtable_rightBEOnNewline**
* fmt075_createtable_field_list_end_parenthesis_indent ===> **BEStyle_createtable_rightBEIndentSize**
* fmt076_createtable_field_list_first_field_in_newline ===> **Createtable_ListitemInNewLine**
* fmt077_createtable_field_list_first_field_indent
* fmt078_createtable_subquery_as_in_newline
* fmt079_createtable_subquery_as_indent
* fmt080_case_indent ===> gFmtOpt.Indent_CaseFromSwitch
* fmt081_case_then_in_newline ===> CaseWhenThenInSameLine
* fmt082_cte_as_in_newline ===> CTE_NewlineBeforeAs
* <=== Indent_Case_Then
* <=== CaseWhenInSamelineAsCase 
* <=== CaseThenExprInNewline 
* <=== CaseElseExprInNewline 
* fmt083_cte_as_indent
* fmt084_condition_with_logical_structure
* fmt085_function_call_parameter_list_style ===> FunctionCall_Parameters_Style
* fmt086_function_call_parameter_list_comma_option ===> FunctionCall_Parameters_Comma
* fmt087_function_call_parameter_list_comma_space
* fmt088_align_main_keyword ===> Select_keywords_alignOption
* fmt089_align_as_keyword_in_select_list ===> AlignAliasInSelectList
* <=== AlignAliasInFromClause
* <=== TrueLeft
* fmt090_join_on_indent
* fmt091_align_similar_operators
* fmt092_align_parameter_in_out
* fmt093_align_plsql_function_call_parameter
* fmt094_space_around_operator ===> WSPadding_OperatorArithmetic
* fmt095_space_around_parameter_declaration ===> WSPadding_ParenthesesInFunction
* fmt096_space_padding_expression_parenthesis ===> WSPadding_ParenthesesInExpression
* fmt097_space_padding_subquery_parenthesis ===> WSPadding_ParenthesesOfSubQuery
* fmt098_space_padding_function_call ===> WSPadding_ParenthesesInFunctionCall
* fmt099_space_padding_datatype_parenthesis ===> WSPadding_ParenthesesOfTypename
* fmt100_case_keyword ===> case_keywords
* fmt101_case_datatype ===> case_datatype
* fmt102_case_identifier ===> case_identifier
* fmt103_case_quoted_identifier ===> case_quoted_Identifier
* fmt104_case_prefixed_identifier ===> case_prefix_identitfer
* fmt105_case_table_name ===> case_table_name
* fmt106_case_column_name ===> case_column_name
* fmt107_case_function_name ===> case_funcname
* fmt108_case_alias_name ===> case_alias_name
* fmt109_case_table_alias_name
* fmt110_case_column_alias_name
* fmt111_case_variable ===> case_variable_name
* <=== identifier_prefix_list
* <=== case_builtinfunc 
* fmt112_vs_plsql_blank_line_before_if
* fmt113_vs_plsql_blank_line_before_else
* fmt114_vs_plsql_blank_line_before_elseif
* fmt115_vs_plsql_blank_line_before_exception
* fmt116_vs_plsql_blank_line_before_loop
* fmt117_vs_plsql_blank_line_before_each_exception_after_first
* fmt118_vs_plsql_blank_line_before_variable_declaration
* fmt119_vs_plsql_blank_line_after_variable_declaration
* fmt120_vs_plsql_blank_line_after_procedure_parameter_declaration
* fmt121_vs_generic ===> EmptyLines
* fmt122_vs_mssql_set
* fmt123_vs_mssql_blank_line_after_go
* <=== InsertBlankLineInBatchSqls
* <=== NoEmptyLinesBetweenMultiSetStmts
* fmt124_indent_generic ===> IndentLen
* fmt125_indent_use_tab ===> UseTab
* fmt126_indent_tab_size ===> TabSize
* fmt127_indent_procedure_body ===> BEStyle_Function_BodyIndent
* fmt128_indent_procedure_body_begin_keyword_in_newline
* fmt129_indent_procedure_body_begin_keyword
* fmt130_indent_procedure_body_end_keyword_in_newline
* fmt131_indent_procedure_body_end_keyword
* fmt132_indent_procedure_body_block_inside_begin_end ===> BEStyle_BlockIndentSize
* fmt133_indent_if_body ===> BEStyle_IfElseSingleStmtIndentSize
* fmt134_indent_if_body_begin_keyword_in_newline ===> BEStyle_Block_leftBEOnNewline
* fmt135_indent_if_body_begin_keyword ===> BEStyle_Block_leftBEIndentSize
* fmt136_indent_if_body_end_keyword_in_newline
* fmt137_indent_if_body_end_keyword ===> BEStyle_Block_rightBEIndentSize
* fmt138_indent_if_body_block_inside_begin_end ===> BEStyle_BlockIndentSize
* fmt139_indent_else_body ===> BEStyle_IfElseSingleStmtIndentSize
* fmt140_indent_else_body_begin_keyword_in_newline ===> BEStyle_Block_leftBEOnNewline
* fmt141_indent_else_body_begin_keyword ===> BEStyle_Block_leftBEIndentSize
* fmt142_indent_else_body_end_keyword_in_newline
* fmt143_indent_else_body_end_keyword ===> BEStyle_Block_rightBEIndentSize
* fmt144_indent_else_body_begin_end_block ===> BEStyle_BlockIndentSize
* fmt145_indent_elsif_body ===> BEStyle_IfElseSingleStmtIndentSize
* fmt146_indent_elsif_body_begin_keyword_in_newline ===> BEStyle_Block_leftBEOnNewline
* fmt147_indent_elsif_body_begin_keyword ===> BEStyle_Block_leftBEIndentSize
* fmt148_indent_elsif_body_end_keyword_in_newline
* fmt149_indent_elsif_body_end_keyword ===> BEStyle_Block_rightBEIndentSize
* fmt150_indent_elsif_body_begin_end_block ===> BEStyle_BlockIndentSize
* fmt151_parameter_list_style ===> Parameters_Style
* fmt152_parameter_list_comma_option ===> Parameters_Comma
* fmt153_parameter_list_comma_space
* fmt154_parameter_list_start_parenthesis_in_newline ===> BEStyle_Function_leftBEOnNewline
* fmt155_parameter_list_start_parenthesis_indent ===> BEStyle_Function_leftBEIndentSize
* fmt156_parameter_list_end_parenthesis_in_newline ===> BEStyle_Function_rightBEOnNewline
* fmt157_parameter_list_end_parenthesis_indent ===> BEStyle_Function_rightBEIndentSize
* fmt158_parameter_list_first_item_in_newline ===> BEStyle_Function_FirstParamInNewline
* fmt159_parameter_list_first_item_indent
* fmt160_parameter_list_align_data_type
* fmt161_insert_value_list_comma_option
* fmt162_insert_value_list_comma_space
* fmt163_mssql_declare_variables_style 
* fmt164_mssql_declare_variables_in_newline ===> LinebreakAfterDeclare
* fmt165_mssql_declare_variables_indent
* fmt166_mssql_declare_variables_comma_option
* fmt167_mssql_declare_variables_comma_space
* fmt168_mssql_execute_parameters_style 
* fmt169_mssql_execute_parameters_in_newline ===> LinebreakBeforeParamInExec
* fmt170_mssql_execute_parameters_indent
* fmt171_mssql_execute_parameters_comma_option
* fmt172_mssql_execute_parameters_comma_space
* fmt173_case_first_when_in_newline
* fmt174_case_then_expr_in_newline
* fmt175_case_else_expr_in_newline
* fmt176_createtable_field_align ===> **Createtable_Fieldlist_Style_option**
* fmt177_mssql_execute_parameters_align_value
* <=== expr_remove_redundant_brackets
* <=== expr_parenthesis_innewline
* <=== expr_concat_string_max_length
