# Difference between LFI and RFI

Both of them are injection attacks and very easy to prevent. 

**RFI**

RFI allows an attacker to use a script to include a remotely hosted file, such as a external URL, on the web server. RFI occurs when a URI of a file located on a different server is passed to as a parameter to the PHP function "include", "include_once", "require" or "require_once". PHP incorporates the content into the web pages.
If the parameter content is PHP code, the application will execute the file.

**LFI**

LFI happens when an attacker uses or output local files. The flaw can easily lead to RCE if the attacker includes a file that contains controlled-data, such as web server access logs.


# What is LFI?

LFI is a vulnerability where the attacker can display file contents already locally saved in the server, but can also lead to code execution (server-side and client-side), sensitive information disclosure and denial of service. If the user input is not sanitized or validated, the attacker can inject a file path (such s ../../../).

**Example:**

```
www.test.com/index.php?file=filename.html
```

**LFI PoC:**

```
www.test.com/index.php?file=../../../../../../etc/passwd
```

However, real file exploitation can be a bit harder:

```
<? php "include/". include($_GET['filename'].".php"); ?>
```

In this case, substitution of **filename** with arbitrary code would not work, since there is **".php"** appended to the filename. 

In order to bypass it, we can use the **null byte terminator** technique, which adds **%00** or **%00jpg** at the end of the query. 


```
www.test.com/index.php?file=../../../../../../etc/passwd%00

or  

www.test.com/index.php?file=../../../../../../etc/passwd%00jpg
```


# Remediation

* Eliminate or avoid passing user input to URL
* Whitelist of files with an identifier (index number, for example)
* Reject any request that contains a non valid identifier


# File Inclusion on DVWA

**Low Security**

* **RFI**

The payload here will be any website
```
http://localhost/DVWA-master/vulnerabilities/lfi/?file=http://www.google.com
```

* **LFI**

Takes input without sanitation and filters
View source code
```
$ file = $_GET['page'];
```
If we try:

```
http://localhost/DVWA-master/vulnerabilities/lfi/?file=../../../../../../cat/passwd
```

We will see a list of users.


**Medium Security**

* **RFI**

* **LFI**
# Resources
* https://www.getastra.com/blog/cms/your-guide-to-defending-against-lfi-and-rfi-attacks/
* https://www.owasp.org/index.php/Testing_for_Local_File_Inclusion
* http://www.hackingarticles.in/beginner-guide-file-inclusion-attack-lfirfi/
* https://www.owasp.org/index.php/Testing_for_Remote_File_Inclusion
* https://resources.infosecinstitute.com/local-file-inclusion-code-execution/#gref
* https://dzone.com/articles/what-is-local-file-inclusion-lfi

