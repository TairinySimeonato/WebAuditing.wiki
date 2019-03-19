1. Explain the difference between DOM and reflected XSS		
dom saved on server		reponse embedded client side
reflected not on server		reponse embedded server side
		
2. How to defend against CSRF?		
csrf token	
csrf login: create a pre-session token and including csrf token in the login form	
validate referer	
double submit cookie	
		
3. Scenario: Facebook wants to use some google script. Is it possible to happen? Could it have security implications?		
it is possible, not best practice, any vuln in google script would be in facebook. Facebook should nebver use 3rd party code		

4. Explain XSS

5. Explain CSRF

6. Explain SQL injection

7. Difference between enconding, 

8. How would you test a website for security flaws?  

9. What is the difference between encoding, encrypting and hashing?

10. In your opinion, what has been the biggest advancement in technology this past year?

11. Looking at our products and services, what do you think we do better at NCC Group plc. than any of our competitors?

12. How do you keep up-to-date on new technologies and trends in this industry?

13. What is CSRF and how is it different from XSS?

14. You are performing an application penetration test and you come across a Java applet, describe what you might do with it.

15. An HTML page of a victim to get their Windows computer to send you their password hashes?

16. What tests you would perform in the following scenarios: suppose you are assessing an application, the “forgot password” process consists of 3 steps:
* Enter your username
* Answer 3 security questions
* Set a new password

16. You have found Local File Inclusion in a .php file on a webserver; you want to read the file contents of the local file config.php file on the webserver but the code is being interpreted. How do you gain access to the file contents of config.php?

17. How would you turn a Local File Inclusion against a Linux host into Command Execution?

18. Describe how and where in an application you might test for username enumeration.

19. Are there any security concerns with scoping an authorization cookie to the parent domain?

20. On a Linux host running MySQL, how would you go about gaining command execution leveraging SQL Injection? 

21. Describe what SQL Injection is and how you would test for it? @jstnkndy
22. What about Blind SQL Injection and how is it different from other kinds? @jstnkndy
23. How can SQL Injection lead to remote code execution? @morgoroth
24. How can you execute OS command with mssql injection? @enddo
25. Describe a webshell and how you would upload/use one. @enddo
26. How would you bypass uploader protections? @enddo
27. Describe Remote Command Execution (RCE). @enddo
28. How would you prevent it in PHP? @enddo
29. How would you prevent CSRF?
30. Describe the different types of Cross Site Scripting. @jstnkndy
31. How would you exploit XSS?
32. What is the purpose of the same origin policy with relation to the document object model? @jstnkndy
33. Describe the basics of input and output of a block cipher. @jstnkndy
34. How does the Heartbleed vulnerability work? @webbreacher
35. How do you exploit the Shellshock vulnerability and what can an attacker do with it? @webbreacher



