# Server-Side Request Forgery

* Server interacts with a URL supplied by attacker to read or update its internal resources
* Attacker can supply a URL or modify a URL using path transversal, example
* Attacker may be able to read server-side configuration, extract authentication keys, connect and/or perform POST requests to internal services, read files using ```file://URL```, etc.


# Sources
* https://www.owasp.org/index.php/Server_Side_Request_Forgery
* https://www.acunetix.com/blog/articles/server-side-request-forgery-vulnerability/
* https://www.netsparker.com/blog/web-security/server-side-request-forgery-vulnerability-ssrf/
* https://www.hackerone.com/blog-How-To-Server-Side-Request-Forgery-SSRF