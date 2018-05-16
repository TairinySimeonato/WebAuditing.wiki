Any web application that has a SQL database can be vulnerable to SQL injection attacks, if the user input isn't validated.
Via client input, the attacker can injects a SQL statement and access the application's database.

# Impacts

* Read sensitive data (usernames and passwords, for example)
* Modify information (Insert/Update/Delete)
* Perform administration operations
* In some cases, execute commands in the OS

Example
```
txtUserId = getRequestString("UserId");
txtSQL = "SELECT * FROM Users WHERE UserId = " + txtUserId;
```


# Resources

* https://www.veracode.com/security/sql-injection
* https://www.owasp.org/index.php/SQL_Injection
* https://www.w3schools.com/sql/sql_injection.asp
* https://www.acunetix.com/websitesecurity/sql-injection/
