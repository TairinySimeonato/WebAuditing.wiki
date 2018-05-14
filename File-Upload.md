First, the attacker needs to upload code into the system. Then, the code needs to be executed somehow.
The application should validate the extension of a file and the content/type mime.
Attacker can bypass the protection by adding two file extensions.

There are basically two ways a web application can be attacked by a malicious file upload. 

**1) Type of file uploaded:** 
A file could overwrite another file that already exists with the exact same name on the server. If this were a critical file, the new file could cause the website to function incorrectly, or not at all. The new file could be used to deface the website by replacing an existing page, or it could be used to edit the list of allowed file types in order to make further attacks simpler.

# How to mitigate?


# Content-Type
```
# images
image/jpeg


# audio

# scripts potentially
application/javascript
text/html
application/xhtml+xml
```

* https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Complete_list_of_MIME_types
* https://stackoverflow.com/questions/23714383/what-are-all-the-possible-values-for-http-content-type-header
* http://www.hackingarticles.in/5-ways-file-upload-vulnerability-exploitation/
* https://www.owasp.org/index.php/Test_Upload_of_Malicious_Files_(OTG-BUSLOGIC-009)
* https://www.owasp.org/index.php/Unrestricted_File_Upload
* https://www.computerweekly.com/answer/File-upload-security-best-practices-Block-a-malicious-file-upload