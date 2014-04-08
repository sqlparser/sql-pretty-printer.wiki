* Whole statement fit into one line([sqlid:10098765](https://gist.github.com/sqlparser/10098765))
  * fmt068_createtable_fit_into_one_line 
    * false
    * **true**

* Field list style([sqlid:10098765](https://gist.github.com/sqlparser/10098765))
  * fmt069_createtable_field_list_style 
    * **fit_into_one_line**
    * stacked
      * fmt070_createtable_field_list_comma_option 
        * before_item_outside_list_with_n_space
          * fmt071_createtable_field_list_comma_space(default:1)

* Style of field list block([sqlid:10098765](https://gist.github.com/sqlparser/10098765))
  * fmt072_createtable_field_list_start_parenthesis_in_newline
    * **false**
    * true
      * fmt073_createtable_field_list_start_parenthesis_indent(default:2)
  * fmt074_createtable_field_list_end_parenthesis_in_newline 
    * **false**
    * true
      * fmt075_createtable_field_list_end_parenthesis_indent (default:2)
  * fmt076_createtable_field_list_first_field_in_newline 
    * **false**
    * true
      * fmt077_createtable_field_list_first_field_indent (default:2)

* Subquery in create table([sqlid:10098815](https://gist.github.com/sqlparser/10098815))
  * fmt078_createtable_subquery_as_in_newline
    * false
    * **true**
      * fmt079_createtable_subquery_as_indent(default:2)