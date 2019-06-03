Source Code review
File Upload - DONE
* there is a source
* start at the "Source"
	* $_FILES

SQL Injection - DONE
* sinks: 
sql_query, mysqli_query, query, prepare, execute, mysql_query
pg_query
pg_shadow
odbc_exec
mssql_query
* difference between mysql, mssql and postgres

File Inclusion - DONE
include
require

Open Redirection - DONE
$redirect_url = $_GET['url'];
header("Location: " . $redirect_url);

Deserialization - DONE
* a deserializer is the sink function
unserialize()

XSS
* What's the best way to find? Start at the "source" and see how it's used.
* $_GET["data"] - search "$_GET"
sink - print
source - user input


==============================
Stuff skipped for now
SSRF - skip
* what's the best way to find???

SSI - skip
* what's the best way to find???

XXE
skip for now

Authentication and Session Management
* any sink functions? I'm not sure

command injection - DONE
* already did
* exec(), system(), passthru().
* sinks?
