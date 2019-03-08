# COMMAND CHAINING

|| , && and ; → ways to break out of command injection.executing commands in sequence in linux


* &&  → only executes the 2nd command if the 1st is TRUE
* || → only executes the 2nd command if 1st is FALSE
* ; → executes the 2nd command if either the 1st is true or false. Doesnt depend one the 1st command to be executed

 There was other examples:
* | → inserts the 1st result of the 1st command into the result of the 2nd command
* & →  background process


* $() makes a command a function and will return the result of that command. It is called command substitution and it invokes a subshell.
* ```#``` makes a comment, and everything after will not matter
* ``` ```cmd``` ```


