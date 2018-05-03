# Cross Origin Resource Sharing
* Same Origin Policy - TODO
* Relevant HTTP headers - TODO
  * Origin
  * Access-Control-Allow-Origin
* What does a wildcard (*) CORS policy allows an attacker to do? - TODO


# What is CORS?
CORS is a mechanism that allows resources on a web page to be requested from another domain.

# How CORS works?

1. Browser sends a OPTIONS request with ```Origin``` HTTP header, which value is going to be the parent domain.
For example, if ```www.test.com``` wants to access data in ```www.example.com```, the Origin HTTP header sent to ```www.example.com``` would be : 
```Origin: http://www.test.com```

2. The server of the requested page (```www.example.com```) may respond with 3 distinct ways:
  * 2.1) A response with an ```Access-Control-Allow-Origin```  (ACAO) header showing the origin websites allowed.
  * 2.2) If the server does not allow the cross origin request, it can give an error page.
  * 2.3) An ACAO header with a wildcard ```*```, allowing every domain.

Example:
``` Access-Control-Allow-Origin: * ```

# Wildcard CORS policy
A wildcard same-origin policy is appropriately used when a page or API response is considered completely public content and it is intended to be accessible to everyone. 



# Resources
* liveoverflow [CSRF + same origin policy](https://www.youtube.com/watch?v=KaEj_qZgiKY)