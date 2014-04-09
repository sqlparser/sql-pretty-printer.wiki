* Whole statement([sqlid:10083004](https://gist.github.com/sqlparser/10083004))
  * fmt039_insert_fit_into_one_line
    * false
    * **true**

* Column list([sqlid:10084441](https://gist.github.com/sqlparser/10084441))
  * fmt040_insert_column_list_style
    * **fit_into_one_line**
    * stacked
      * fmt042_insert_column_list_comma_option
        * before_item_outside_list_with_n_space
          * fmt043_insert_column_list_comma_space(default:1)

* Value list([sqlid:10084465](https://gist.github.com/sqlparser/10084465))
  * fmt041_insert_value_list_style
    * **fit_into_one_line**
    * stacked
      * fmt161_insert_value_list_comma_option
        * before_item_outside_list_with_n_space
          * fmt162_insert_value_list_comma_space(default:1)

* Parenthesis and first column option([sqlid:10084951](https://gist.github.com/sqlparser/10084951))
  * fmt044_insert_column_list_start_parenthesis_in_newline 
    * **false**
    * true
      * fmt045_insert_column_list_start_parenthesis_indent(default:2) 
  * fmt046_insert_column_list_end_parenthesis_in_newline 
    * **false**
    * true
      * fmt047_insert_column_list_end_parenthesis_indent(default:2)
  * fmt048_insert_column_list_first_column_in_newline
    * **false**
    * true
      * fmt049_insert_column_list_first_column_indent(default:2) 

* Parenthesis and first value option([sqlid:10238849](https://gist.github.com/sqlparser/10238849))
  * fmt050_insert_value_list_start_parenthesis_in_newline
    * **false**
    * true
      * fmt051_insert_value_list_start_parenthesis_indent(default:2) 
  * fmt052_insert_value_list_end_parenthesis_in_newline
    * **false**
    * true
      * fmt053_insert_value_list_end_parenthesis_indent(default:2)
  * fmt054_insert_value_list_first_value_in_newline
    * **false**
    * true
      * fmt055_insert_value_list_first_value_indent(default:2) 

* Insert subquery indentation([sqlid:10085055](https://gist.github.com/sqlparser/10085055))
  * fmt056_insert_subquery_indent(default:2)

