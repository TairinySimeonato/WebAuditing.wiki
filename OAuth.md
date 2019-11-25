### What is OAuth?

* OAuth is an authorization protocol that allows a user’s account information to be used by a third-party service, such as Facebook or Google, without the user typing the password. 
* OAuth provides an access token that allows some user information to be shared with the service. This data can be username, date of birth and profile picture, for example. 
* OAuth uses access tokens to authorize users to access resources.  
* When a user logs in the application using their Google account, the Google authorization server will issue an access token to that website after the user agrees to log in using OAuth.  
* The web application can access some user information hosted in the resource server. The resource server can be the one hosting your photos, contacts list, Gmail inbox, calendar, etc.  
* Because any application can access some user data (some sensitive data too), the Authorization Server needs to give the application an access token beforehand. 
* OAuth can also be used for authentication, however it needs to be carefully implemented, since it can be very easy to commit mistakes.

### OAuth Roles
OAuth has 4 different roles:
* **Authorization Server** – the server that authorizes user information to be shared with a 3rd party application (client). Responsible to issue access token to the client. Example: Google
* **Resource Server** – server that hosts protected resources. Example: Gmail
* **Resource Owner** – User that agrees to have their resources accessed in order to gain authorization to a client
* **Client** – 3rd party application that requests access to a resource server

![](https://www.researchgate.net/profile/Gianluigi_Ferrari/publication/279063057/figure/fig5/AS:391776062984203@1470418100803/Interaction-between-the-four-roles-of-the-OAuth-protocol-flow.png)

### OAuth Tokens


### Reports (migrate this to oauth security page)
* https://hackerone.com/reports/405100
* https://bit.ly/2rcz2wj
* https://medium.com/@Jacksonkv22/oauth-misconfiguration-lead-to-complete-account-takeover-c8e4e89a96a


### References
* https://tools.ietf.org/id/draft-ietf-oauth-security-topics-05.html
* https://tools.ietf.org/html/rfc6819
* https://www.owasp.org/images/d/d4/OWASP-NL_Chapter_Meeting201501015_OAuth_Jim_Manico.pdf
* https://ldapwiki.com/wiki/OAuth%202.0%20Vulnerabilities

