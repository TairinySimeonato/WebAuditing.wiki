**Same-origin policy** is a security mechanism that restricts how a script loaded from one origin can interact with a script from another origin. It can reduce attack vectors by isolating potentially malicious documents.


# What is Origin?
Two URLs have the same origin if the scheme/host/port tuple are the same for both of them.

Example:

``` http://www.example.com/dir/index.html```

```http://www.example.com/dir2/other.html``` --> Same origin (Only the path differs)

```https://www.example.com/``` --> Failure (Different protocol)

```http://www.example.com:81/dir/page.html``` --> Failure (Different port)
```http://test.example.com``` --> Failure (Different host)



# Sources
* https://en.wikipedia.org/wiki/Same-origin_policy
* https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy
