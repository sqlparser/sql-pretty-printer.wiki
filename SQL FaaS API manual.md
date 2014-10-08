SQL FaaS API exposes the following endpoints:

* URL
  + http://www.gudusoft.com/format.php

* Method 
  + POST

* Content-Type 
  + application/x-www-form-urlencoded

* Request parameters
  <table>
      <tr>
          <td>Name</td>
          <td>Description</td>
      </tr>
      <tr>
          <td>rqst_input_sql</td>
          <td>Required, String. SQL string need to be formatted.</td>
      </tr>
      <tr>
          <td>rqst_db_vendor</td>
          <td>Optional, String. SQL from this database, <a href="https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-DB-Vendor">available value</a> </td>
      </tr>
      <tr>
          <td>rqst_output_fmt</td>
          <td>Optional, String. output type of formatted SQL, <a href="https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-Output-format">available value</a> </td>
      </tr>
      <tr>
          <td>rqst_formatOptions</td>
          <td>Optional, String of json data. options used to control format style, <a href="http://www.gudusoft.com/format_option_sample.json">sample format options</a>, <a href="https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-Coding-Standard-and-Guideline">Detailed explanation</a></td>
      </tr>
      <tr>
          <td>rqst_isf_client</td>
          <td>Optional, String. Name of client who make this request.</td>
      </tr>
      <tr>
          <td>rqst_user_id</td>
          <td>Optional, String. User who make this request.</td>
      </tr>
  </table>

* Response parameters
  <table>
      <tr>
          <td>Name</td>
          <td>Description</td>
      </tr>
      <tr>
          <td>rspn_formatted_sql</td>
          <td>String. Formatted SQL string.</td>
      </tr>
      <tr>
          <td>rspn_output_fmt</td>
          <td>string, output type of formatted SQL, <a href="https://github.com/sqlparser/sql-pretty-printer/wiki/SQL-Output-format">available value</a> </td>
      </tr>
      <tr>
          <td>rspn_parse_sql_status</td>
          <td>integer. this value should be 0, otherwise, SQL doesn't formatted correctly.</td>
      </tr>
      <tr>
          <td>rspn_parse_sql_message</td>
          <td>if rspn_parse_sql_status is not 0, then this is the detailed message.</td>
      </tr>
      <tr>
          <td>rspn_db_vendor</td>
          <td>string, this sql is recognized from this database.</td>
      </tr>
      <tr>
          <td>rspn_http_status</td>
          <td>Integer, 200 means everything works fine. 2xx means sql formatted correctly, but there maybe something wrong when processing this sql. 401 means your request is unauthorized. 500 means internal server error.</td>
      </tr>
  </table>

[SQL FaaS Home](SQL-FaaS)