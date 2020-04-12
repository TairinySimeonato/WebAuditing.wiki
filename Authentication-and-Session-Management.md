# Authentication

### Registration Process

* Password needs to be complex
  * minimum length
  * special characters, uppercase, lowercase and numbers
* Web App sends an email and a SMS to authenticate new account
  * ensure the account owner also owns the email and phone device 
    * mitigate spam, allow 2 factor possibility
* Passwords should never be stored in clear text. 
  * salted and hashed
  * stored in database server (application server should be separate)
* Web page should be HTTPS, not HTTP 

### Login Process

* Do not transmit credentials or session cookies over HTTP
  * Secureflag - this flag prevents a cookie for being transmitted over HTTP
  * HTTPOnly - prevents JavaScript from accessing the cookie
* Session ID should be a random value, generated uniquely each times a user logs in
* Session ID should be expired when a user logs out
* Session ID should not be submitted in GET request
* Session timeout: If period of inactivity, website should expire your session
* 2 factor authentication can improve security

### References 
* https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
___________________________________________

# Session Management

* A web session is a sequence of HTTP requests and responses related to the same client
* Some applications need to keep information or status about each user for the duration of multiple requests
* Session can identify the user on any subsequent requests and can apply appropriate security access controls, authorized access to the user private data, etc
* Session can be implemented before and after a user is authenticated
* After a authenticated session is established, the session ID (or token) is temporarily equivalent to the strongest authentication method used by the application ( such as credentials, fingerprint, etc)
* 
If you get the same session ID many times when logging in: there is a problem! If you log in from a clean browser, you should never get the same cookies twice.



### References
* https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html