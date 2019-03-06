Open Redirection happens when an attacker redirects a user to an untrusted site when the user visits a link located on a trusted page. 



# Safe use of redirects and forwards can be done in a number of ways:

* Avoid the use of redirects and forwards.
* Do not allow the url as user input for the destination or have a method to validate URL.
* If user input can’t be avoided, ensure that the supplied value is valid, appropriate for the application, and is authorized for the user.
* It is recommended that any such destination input be mapped to a value, rather than the actual URL or portion of the URL, and that server side code translate this value to the target URL.
* Sanitize input by creating a list of trusted URL's (lists of hosts or a regex).
* Force all redirects to first go through a page notifying users that they are going off of your site, and have them click a link to confirm.


# Sources
* https://portswigger.net/kb/issues/00500100_open-redirection-reflected
* https://www.youtube.com/watch?v=-nOih7rolX8
* https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.md
* https://dzone.com/articles/what-is-an-open-redirection-vulnerability-and-how