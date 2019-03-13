# Brute Force and Enumeration
* The end goal is to gain access to a site or server that is protected by a password by trying characters combinations until the correct password is found
* These attacks are usually sent via GET and POST requests to the server
* When a webpage has no password policy, an attacker can use lists of common username and passwords to brute forc until successful authentication

# Prevention
**Password Length and Complexity**

The longer and the more complex a password (which means, using a variation of special chars, numbers and upper and lowercase letters), the longer is the delay for an attacker to discover the password.

**Limit Login Attempts**

If a web app receives a certain amount of failed login attempts, it should block that IP for a period of time to stop further attempts being made. The goal here is also delay the time to attacker to find the password.

**Modifying .htaccess file**

Allow access to admin to only specific IP addresses listed in .htaccess file.
To do so, open your .htaccess file and modify it like:
```
<Files /login>
 order deny,allow
 allow from IP1
 allow from IP2
 deny from all
 </Files>
```
IP1 and IP2 will be the IPs admin is allowed access to.

**Using Captcha**

Prevent bots from executing automated scripts

**Two Factor Authentication**

2FA is a verification process that adds one more layer of credential confirmation to a login process.
2FA requires a second piece of information that can only be provided by the authorized individual (despite the username + password)

For users, there are some more ways to prevent brute force:
* Unique password for each account
* Frequent password change
* Avoid sharing credentials through insecure channels

# Typical threats related with Brute-force attacks

* Attacker script can beat a password-based authentication system
  * Disclosure of private/personal information
  * Administration panels - admins can modify, delete, add web application content, manage user provisioning, assign different privileges to the users, etc
  * Availability of further attack vectors - web page can contain hidden pages with functionalities not public to users and contain vulnerabilities 
* Risk of flood on your site with unnecessary traffic.

# Testing

First of all, it is important to find out the type of authentication method used by the application.

The two most commonly seen methods are:

* HTTP Authentication;
  * Basic Access Authentication
  * Digest Access Authentication
* HTML Form-based Authentication;

** HTTP Authentication**
There are two ways of HTTP Access Authentication: Basic and Digest.

* **__Basic Access Authentication__**

This assumes clients will use a username/password to be authenticated in the webpage.  When a client access the site, the server responds with a 401 response and a “WWW-Authenticate” header, containing a value of “Basic” and the name of the protected page.
The client then responds to the server with an “Authorization” header, with the value “Basic” and the base64-encoded concatenation of the login name, a colon, and the password. The authentication reply can be easily decoded if there is an attacker sniffing the connection.

Steps:
1. Client sends a request to a server
2. Server states that the page should only be allowed to authenticated users
3. Server sends response with HTTP 401 Authorization Required
4. Browser shows username/password input fields to the client
5. Client resubmits HTTP Request with credentials included
6. Server compares the information provided by users with its database
7. If credentials are right, client is able to access page content
8. If credentials fail, servers resends the HTTP 401 Authorization Required response

The attacker can either get the credentials by sniffing the connection and then simply decoding the value of Authorization header or using Brute force attacks, if intercepting the connection isn't possible.






* **__Digest Access Authentication__**

# Defensive Tools
* Brute force tools - WFuzz, OWASP DirBuster and 
* Vulnerability scanners - Nessus, Nikto, Acunetix,etc 

# Sources
* https://www.cloudways.com/blog/what-is-brute-force-attack/
* https://www.owasp.org/index.php/Brute_force_attack
* https://www.joomshaper.com/blog/simple-powerful-brute-force-protection
* https://authanvil.com/blog/2fa-double-your-defense-against-hackers
# https://www.owasp.org/index.php/Testing_for_Brute_Force_(OWASP-AT-004)