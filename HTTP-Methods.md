# HTTP Protocol

* The Hypertext Transfer Protocol (HTTP) is designed to facilitate communications between clients and servers.
* HTTP works as a request-response protocol between both parties. 
* The client can be a web browser (Mozilla, Chrome, IE, Safari, etc) and the application on a computer hosting the website can be the server. 

# HTTP Methods

* HTTP Request methods indicate what kind of action the a given resource should perform. 
* Can be Safe or Idempotent methods. 
* Only GET, HEAD and POSt are cacheable.

**GET**

* GET requests data from a specified resource.
* One of the most common HTTP request methods.
* GET requests may be cached and bookmarked.
* GET requests remain in the browser history. 
* GET requests should never be used to deal with sensitive data (value is sent over url)
* GET requests have length restrictions (max 2048 characters)
* GET requests should only retrieve data (not modify)
* The URL of a GET request contain variable:values pairs

```example.com/test.php?var1=value1&var2=value2```

**POST**

* Used to insert data in the server, causing a change in state or side effects on the server.
* Better to deal with sensitive information (value not passed ion the URL)
* POST parameters are not stored in browser history or in web server logs.
* POST is used to send data to a server to create/update a resource.
* POST requests are never cached and cannot be bookmarked.
* POST requests do not remain in the browser history
* POST requests have no restrictions on data length
* Information sent with POST is stored in the request body of the HTTP request:
```
POST /test/demo_form.php HTTP/1.1
Host: example.com
var1=value1&var2=value2
```

**PUT**

* PUT is used to send data to a server to create/update a resource.
* Unlike POST, PUT is a idempotent request. 
* It means, requesting the same PUT request multiple times will always produce the same result. 
* Calling a POST request many times create the same resource multiple times.

**HEAD**

* HEAD is almost the same than GET, but with no response body.
* HEAD checks what a GET request will retrieve before making the GET request.

**DELETE**

* Deletes the specified resource.

**OPTIONS** 

* Describes the communication options for the specified resource.

**TRACE**

* Replies the received request so that a client can see what (if any) changes or additions have been made by intermediate servers.

**CONNECT**

* Converts the request connection to a  TCP/IP tunnel, usually to facilitate HTTPS connection through an unencrypted HTTP proxy.

**PATCH**

* Applies partial modifications to a resource

# Safe vs Idempotent Methods

**Safe**

* Work only for information retrieval and should not change the state of the server. 
* Example: GET, HEAD, OPTIONS and TRACE

**Idempotent**

* Many identical requests should have the same effect as a single request 
* Examples: PUT and DELETE
* GET, HEAD, OPTIONS and TRACE are both safe and idempotent because HTTP is a stateless protocol
* POST isn't necessarily idempotent, because sending an identical POST request multiple times may affect state or cause further side effects.

# Attack via HTTP Methods

* TRACE can be attacked via cross-site tracing. 
* This method should be disabled in the server configuration.

# Sources
* https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods
* https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
* https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html
* https://www.w3schools.com/tags/ref_httpmethods.asp
