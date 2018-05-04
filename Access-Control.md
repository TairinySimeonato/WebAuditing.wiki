# What is Access Control?

Access control is how a web app gives access to functionalities to some users and not others. These checks are performed after authentication, and govern what ‘authorized’ users are allowed to do.

# Authentication x Authorization

**Authorization** is the process where requests to access a particular resource should be granted or denied.  Authorization includes the execution rules that determines what functionality and data the user (or Principal) may access

**Authentication** is providing and validating identity.


# Access Control Issues

* Insecure Id’s 
* Forced Browsing Past Access Control Checks
* Path Traversal 
* File Permissions
* Client Side Caching

# Permissions

* Read
* Write
* Execute
* Create
* Delete

# Registration Process

* Password needs to be complex --> Special characters, minimum number of characters, uppercase, lowercase and numbers
* Web App sends an email and a SMS to authenticate new account --> ensure the account owner also owns the email and phone device (mitigate spam, allow 2 factor possibility)
* Passwords should never be stored in clear text. They need to be salted and hashed and be stored in another server, not the main one. Database server (passwords should be stored here) and application server should be separated.
* Web page should be HTTPS, not HTTP 

# Login Process

* Do not transmit credentials or session cookies over HTTP
  * Secureflag - this flag prevents a cookie for being transmitted over HTTP
  * HTTPOnly - prevents JavaScript from accessing the cookie
* Session ID should be a random value, generated uniquely each times a user logs in
* Session ID should be expired when a user logs out
* Session ID should not be submitted in GET request
* Session timeout: If period of inactivity, website should expire your session
* 2 factor authentication can improve security



# References

* https://www.owasp.org/index.php/Access_Control_Cheat_Sheet
* https://www.owasp.org/index.php/Broken_Access_Control
* https://www.owasp.org/index.php/Category:Access_Control

