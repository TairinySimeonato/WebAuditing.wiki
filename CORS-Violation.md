# Cross Origin Resource Sharing
* Same Origin Policy - TODO
* Relevant HTTP headers - TODO
  * Origin
  * Access-Control-Allow-Origin
```
Access-Control-Allow-Origin,
Access-Control-Allow-Credentials,
Access-Control-Expose-Headers,
Access-Control-Max-Age,
Access-Control-Allow-Methods,
Access-Control-Allow-Headers
```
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

CORS

1. Components
Vulnerable site
Attacker controlled website
Victim


2. Action
* Victim visits attacker controlled website
* The site has malicious HTML code that is triggered when the victim access it
  * For example, a hidden form transferring money from victim to attacker account
  * if the attacker is able to successfully send this request, it may be a CSRF
  * if the attacker is able to see the response, this is a violation of CORS
  * If the attacker is not able to see the response of that request, this is NOT a CORS violation


  * Wildcard CORS vs CSRF - TODO

  
# CSP Directives
* https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/base-uri
```
CSP: base-uri
CSP: block-all-mixed-content
CSP: child-src
CSP: connect-src
CSP: default-src
CSP: font-src
CSP: form-action
CSP: frame-ancestors
CSP: frame-src
CSP: img-src
CSP: manifest-src
CSP: media-src
CSP: object-src
CSP: plugin-types
CSP: referrer
CSP: report-uri
CSP: require-sri-for
CSP: sandbox
CSP: script-src
CSP: style-src
CSP: upgrade-insecure-requests
CSP: worker-src
report-to
```

# Resources
* liveoverflow [CSRF + same origin policy](https://www.youtube.com/watch?v=KaEj_qZgiKY)
* https://en.wikipedia.org/wiki/List_of_HTTP_header_fields
* https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
* https://en.wikipedia.org/wiki/Cross-origin_resource_sharing
* https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
* https://spring.io/understanding/CORS
* https://www.codecademy.com/articles/what-is-cors
* https://supportcenter.checkpoint.com/supportcenter/portal?eventSubmit_doGoviewsolutiondetails=&solutionid=sk119372
*