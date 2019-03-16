# HTTP Protocol

* The Hypertext Transfer Protocol (HTTP) is designed to facilitate communications between clients and servers.
* HTTP works as a request-response protocol between both parties. 
* The client can be a web browser (Mozilla, Chrome, IE, Safari, etc) and the application on a computer hosting the website can be the server. 

# HTTP Methods

* HTTP Request methods indicate what kind of action the a given resource should perform. 

**GET**

* GET requests data from a specified resource.
* One of the most common HTTP request methods.
* GET requests may be cached and bookmarked.
* GET requests remain in the browser history. 
* GET requests should never be used to deal with sensitive data (value is sent over url)
* GET requests have length restrictions
* GET requests should only retrieve data (not modify)
* The URL of a GET request contain variable:values pairs

```example.com/test.php?var1=value1&var2=value2```

**POST**

* 


# Sources
* https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
* https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html
* https://www.w3schools.com/tags/ref_httpmethods.asp
