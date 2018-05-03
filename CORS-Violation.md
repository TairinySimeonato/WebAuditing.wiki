# Cross Origin Resource Sharing
* Same Origin Policy - TODO
* Relevant HTTP headers - TODO
  * options
* What does a wildcard (*) CORS policy allows an attacker to do? - TODO


# What is CORS?
CORS is a mechanism that allows resources on a web page to be requested from another domain.

# How CORS works?

1. Browser sends a OPTIONS request with ```Origin``` HTTP header, which value is going to be the parent domain.
For example, if ```www.test.com``` wants to access data in ```www.example.com```, the Origin HTTP header sent to ```www.example.com``` would be : ```Origin: http://www.test.com```

# Resources
* live overflow [CSRF + same origin policy](https://www.youtube.com/watch?v=KaEj_qZgiKY)