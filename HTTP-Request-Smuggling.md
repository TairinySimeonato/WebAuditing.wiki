# What is HTTP request smuggling?

* HTTP request smuggling targets the way a web page processes sequences of HTTP requests (received from one or more users).
* It's a result of a device failure to properly handle deformed HTTP requests
* Attacker can smuggle a request to a device without that device knowing it
* **Critical**: attacker can bypass security controls, compromise other users, etc.
* Commonly, websites use chains of HTTP servers between users and the ultimate application logic. 
* Users send requests to a front-end server and this server forwards requests to one or more back-end servers. 
* This is very common and unavoidable in cloud-based websites.
* An HTTP request smuggling attack is trigged by a malicious actor sending messages that are **chunked** and also specify a **content-length**
* Messages must be interpreted differently by the front end and back end systems in order for the attack to work.
* HTTP requests are sent one after another, and the receiving server parses the HTTP request headers to determine where one request ends and the next one begins:

![](https://portswigger.net/web-security/images/forwarding-http-requests-to-back-end-server.svg) 

* The front-end and back-end systems need to have boundaries between requests.
* An attacker can send a crafted request and the back-end might interpret that as two different requests.
* The attacker can include arbitrary content at the start of the next legit user's request.

![](https://portswigger.net/web-security/images/smuggling-http-request-to-back-end-server.svg)

* In the example above, the attacker causes a portion of his request to be interpreted by the back-end server as the beginning of the next request.


# How does this vulnerability happen?

* HTTP provides two different ways to specify where a request ends: the **Content-Length** header and the **Transfer-Encoding** header.
* **Content-Length** header specifies the length of the message body in bytes. For example:

```
POST /search HTTP/1.1
Host: normal-website.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 11

q=smuggling
```

* **Transfer-Encoding** header can be used to specify that the body uses chunked encoding. 
*  Each chunk consists of the chunk size in bytes (expressed in hexadecimal), followed by a newline, followed by the chunk contents. 
* The message is terminated with a chunk of size zero. For example:
```
POST /search HTTP/1.1
Host: normal-website.com
Content-Type: application/x-www-form-urlencoded
Transfer-Encoding: chunked

b
q=smuggling
0
```

*  A single message can use both methods at same time, such that they conflict with each other. 
*  if both the Content-Length and Transfer-Encoding headers are present, then the Content-Length header should be ignored.
* This can avoid ambiguity on a single server website, but not when there are multiples servers chained together, for two reasons:
    * Some servers do not support the Transfer-Encoding header in requests.
    * Some servers that support the Transfer-Encoding header can not to process it if the header is obfuscated in some way.

# Performing a  HTTP Request Smuggling Attack

* Basically, by placing both the Content-Length header and the Transfer-Encoding header into a single HTTP request and manipulating these so that the front-end and back-end servers process the request differently.
* The attack will depend on the behavior of the two servers:
* **CL.TE** --> front-end: Content-Length and back-end: Transfer-Encoding 
* **TE.CL** --> front-end:Transfer-Encoding and back-end: Content-Length 
* **TE.TE** --< both front-end and back-end servers both support the Transfer-Encoding header. One of them can be induced not to process it by obfuscating the header in some way.

# CL.TE Vulnerabilities
```
POST / HTTP/1.1
Host: vulnerable-website.com
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED
```

* The back-end server processes the Transfer-Encoding header, and uses chunked encoding to process the message body. 
* It processes the first chunk (0) and ends the request. 
* The following bytes, **SMUGGLED**, are left unprocessed, and the back-end server will treat these as being the start of the next request in the sequence.

# TE.CL Vulnerabilities

```
POST / HTTP/1.1
Host: vulnerable-website.com
Content-Length: 3
Transfer-Encoding: chunked

8
SMUGGLED
0
```

* The front-end server processes the Transfer-Encoding header.
*  This request is forwarded on to the back-end server.
* The back-end server processes the Content-Length header and determines that the request body is 3 bytes long. 
* The following bytes, starting with SMUGGLED, are left unprocessed, and the back-end server will treat these as being the start of the next request in the sequence.

# TE.TE behavior: obfuscating the TE header
* The front-end and back-end servers both support the Transfer-Encoding header, but one of the servers can be induced not to process it by obfuscating the header in some way.
* Below are some ways to bypass that obfuscation:
```
Transfer-Encoding: xchunked

Transfer-Encoding : chunked

Transfer-Encoding: chunked
Transfer-Encoding: x

Transfer-Encoding:[tab]chunked

[space]Transfer-Encoding: chunked

X: X[\n]Transfer-Encoding: chunked

Transfer-Encoding
: chunked
```

# Finding HTTP Request smuggling vulnerabilities

* **Finding HTTP request smuggling vulnerabilities using timing techniques**

    * Finding CL.TE vulnerabilities using timing techniques
        * front end uses Content-Length header, so the X is going to be out of the request. 
        * The back-end server uses the Transfer-Encoding header, processes the first chunk, and then waits for the next chunk to come. 
        * This will cause an observable time delay.

POST / HTTP/1.1

Host: vulnerable-website.com

Transfer-Encoding: chunked

Content-Length: 4

1

A

X



   * **Finding TE.CL vulnerabilities using timing techniques**

POST / HTTP/1.1

Host: vulnerable-website.com

Transfer-Encoding: chunked

Content-Length: 6

0

X


* Front-end server uses the Transfer-Encoding header, it will forward only part of this request, omitting the X. 
* The back-end server uses the Content-Length header, expects more content in the message body, and waits for the remaining content to arrive.

# Prevention
* Each back-end request is sent over a separate network connection.
* Use HTTP/2 for back-end connections (this prevents ambiguity about the boundaries between requests).
* Use exactly the same web server software for the front-end and back-end servers, so that they agree about the boundaries between requests.


# Reports
* https://hackerone.com/reports/526880
* https://hackerone.com/reports/510152
* https://hackerone.com/reports/498052
* https://hackerone.com/reports/488147

# References
* https://portswigger.net/web-security/request-smuggling
* https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn
* https://www.owasp.org/index.php/Testing_for_HTTP_Splitting/Smuggling_(OTG-INPVAL-016)
* http://projects.webappsec.org/w/page/13246928/HTTP%20Request%20Smuggling
* https://www.cgisecurity.com/lib/HTTP-Request-Smuggling.pdf
* https://portswigger.net/web-security/request-smuggling/finding
* https://www.slideshare.net/apijay/http-requesting-smuggling
* https://portswigger.net/daily-swig/ancient-technique-tears-a-hole-through-modern-web-stacks-at-black-hat-2019
* https://en.wikipedia.org/wiki/Chunked_transfer_encoding
* https://portswigger.net/web-security/request-smuggling/exploiting