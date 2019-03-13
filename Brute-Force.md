# Brute Force and Enumeration
* goal is to gain access to a site or server that is protected by a password by trying characters combinations until the correct password is found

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

* Attacker script can beat a password-based authentication system at least.
* Risk of flood on your site with unnecessary traffic.


# Sources
* https://www.cloudways.com/blog/what-is-brute-force-attack/
* https://www.owasp.org/index.php/Brute_force_attack
* https://www.joomshaper.com/blog/simple-powerful-brute-force-protection
* https://authanvil.com/blog/2fa-double-your-defense-against-hackers
# https://www.owasp.org/index.php/Testing_for_Brute_Force_(OWASP-AT-004)