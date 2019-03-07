* CSP is an extra security layer aiming to mitigate data injection, clickjacking and cross-site scripting attacks resulting from execution of malicious input in the trusted web page. 
* It instructs the client browser from which location and/or which type of resources are allowed to be loaded, whitelisting sources of script, style, and other resources. 
* To enable CSP, the web server has to be configured to return the Content-Security-Policy HTTP response header.
* If CSP is enabled, it means some Javascript code is limited (there are others too):
* ```<script>```, DOM event handlers as HTML attributes (e.g. ```onclick```)and ```javascript:``` links are blocked.
* The risk with CSP can have 2 main sources:
   * Policies misconfiguration
   * Non-restrictive policies

# Threats
**Mitigating XSS Attacks**

* CSP has as primary objective to mitigate and report XSS attacks. 
* XSS attacks exploit the browser's trust of the content received from the server. 
* Malicious scripts are executed by the victim's browser because the browser trusts the source of the content.
* CSP specifies the domains that the browser should consider to be valid sources of executable scripts.
* A CSP compatible browser will only execute scripts loaded in source files received from those whitelisted domains. 
* Sites can opt to completely disallow script execution.

**Mitigating packet sniffing attacks**

* The server can specify which protocols are allowed to be used
* The server can specify that all content must be loaded using HTTPS. A complete data transmission security strategy includes not only enforcing HTTPS for data transfer, but also marking all cookies with the secure flag and providing automatic redirects from HTTP pages to their HTTPS counterparts. 
* Sites may also use the Strict-Transport-Security HTTP header to ensure that browsers connect to them only over an encrypted channel.


# Tools
w3af audit tools contain plugin to automatically audit web application to check if they correctly implement CSP policies. 

# Sources
* https://en.wikipedia.org/wiki/Content_Security_Policy
* https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
* https://www.owasp.org/index.php/Content_Security_Policy