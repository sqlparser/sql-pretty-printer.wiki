There are 2 components in SQL Formatter as a Service(SQL FaaS).

#### 1. SQL Formatter widget

SQL formatter widget can be easily embedded to your site within 3 minutes by copy the short code I give you into your website's HTML. After that, a Format SQL label will be appeared at the left/right side:

![sql formatter widget sql formatter label](http://www.gudusoft.com/img/sql_format_label.png)

After click this label, you can format SQL in this panel:

![sql formatter widget sql formatter panel](http://www.gudusoft.com/img/sql_format_panel.png)

Here is an <a href="http://www.gudusoft.com/">online demo</a>.

If you prefer, you can even use <a href="http://www.gudusoft.com/link.html">a simple text link</a> to launch sql formatter.

This SQL formatter widget is based on our widely acclaimed tool: <a href="http://www.dpriver.com/pp/sqlformat.htm">Instant sql formatter</a> which had been online 5 years and tidy more than 1 million SQLs worldwide.

<a href="mailto:support@dpriver.com?subject=Request an account for sql formatter widget">Contact us to request a free code to use this SQL formatter widget.</a>

#### 2. APIs

You can integrate this service into your application and web site by using sql formatter API.

URL: http://www.gudusoft.com/format.php

METHOD: POST

Content-Type: application/x-www-form-urlencoded.

Simple request sent to server:

```
 rqst_input_sql=select+*+from+dual
```

And you will get formatted sql in json format like this:

```json
{
  "rspn_http_status" : 200,
  "rspn_capacity" : 0,
  "rspn_db_vendor" : "generic",
  "rspn_output_fmt" : "",
  "rspn_parse_sql_status" : 0,
  "rspn_parse_sql_message" : "success",
  "rspn_formatted_sql" : "SELECT *\nFROM   DUAL \n"
}
```

Check [API manual](SQL-FaaS-API-manual).

##### 2.1 Examples use this API

###### 2.1.1 cURL

```
curl --data-urlencode "rqst_input_sql=select 1+2 from dual" http://www.gudusoft.com/format.php
```

###### 2.2.2 PHP

```PHP
<?php
	$ch = curl_init();
	curl_setopt($ch, CURLOPT_URL, 'http://www.gudusoft.com/format.php');
	curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
	curl_setopt($ch, CURLOPT_POST, 1);
	curl_setopt($ch, CURLOPT_POSTFIELDS, 'rqst_input_sql='.urlencode('select 1+2 from dual'));
	$response = curl_exec($ch);
	echo $response;
?>
```

###### 2.2.3 Java

Here is a <a href="https://github.com/sqlparser/isf_java_client">Java demo</a> illustrates how to send POST to FaaS and get formatted SQL. 


###### 2.2.4 C

Here is a <a href="https://github.com/sqlparser/isf_c_client">C demo</a> illustrates how to send POST to FaaS and get formatted SQL. 

###### 2.2.5 [Plugin for Notepad++](https://github.com/sqlparser/isf_notepad)

###### 2.2.6 [Plugin for eclipse](https://github.com/sqlparser/isf_eclipse)

###### 2.2.7 Powershell

```powershell
Invoke-RestMethod -Uri http://www.gudusoft.com/format.php -Method Post -Body @{ rqst_input_sql = 'select 1+2 from dual' }
```

#### 3. Privacy Policy

When you format SQL using this service, your SQL will be sent to our server, and analzyed
by our back-end program. If you would prefer to avoid transmitting your SQL across the network, 
please <a href="http://www.dpriver.com?ref=sql_faas">download</a> sql formatter desktop version or add-in for SSMS and VS.

#### 4. Sites who use this service

#### 5. History

[2014-08-29, v1.0.3] Update <a href="https://github.com/sqlparser/isf_java_client">java demo</a> to illustrate how to POST format options in json format.

[2014-08-29, v1.0.3] Fix a bug in ISFP to receive format options correctly.

[2014-08-29, v1.0.2] + and % character in POST request can't be handled correctly.

[2014-08-29, v1.0.1] Fixed a bug can't handle %0A character in GET request.

[2014-08-26, v1.0.0] Version 1.0 release