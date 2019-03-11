# Server-Side Request Forgery

* Server interacts with a URL supplied by attacker to read or update its internal resources
* Attacker can supply a URL or modify a URL using path transversal, for example
* Attacker can use SSRF attacks to target internal systems that are behind firewalls
* Attacker may services available through the loopback interface (127.0.0.1) of the exploited server. 
* Attacker may be able to read server-side configuration, extract authentication keys, connect and/or perform POST requests to internal services, read files using ```file://URL```, etc.

# Mitigation

* whitelist the DNS name or IP address that your application needs to access
* To prevent response data leaking, make sure the received response is as expected
* Only allow HTTP and HTTPS schemes
* Enable authentication for services on the local network


# Sources
* https://www.owasp.org/index.php/Server_Side_Request_Forgery
* https://www.acunetix.com/blog/articles/server-side-request-forgery-vulnerability/
* https://www.netsparker.com/blog/web-security/server-side-request-forgery-vulnerability-ssrf/
* https://www.hackerone.com/blog-How-To-Server-Side-Request-Forgery-SSRF