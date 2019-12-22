## Print functions:
>You can use [printf](http://lua-users.org/wiki/LuaPrintf) functionality on all of the following commands.  
`Echo ( string:format ... ) `  
Returns nothing.  
Prints information on system console.  

`Printf ( string:format ... )`  
Returns nothing.  
Prints information on command line feedback.  
You can use [printf](http://lua-users.org/wiki/LuaPrintf) functionality.  

`ErrEcho ( string:format ... )`  
Returns nothing.  
Prints information on system console as an error (with red text).  
You can use [printf](http://lua-users.org/wiki/LuaPrintf) functionality.

`ErrPrintf ( string:format ... )`  
Returns nothing.  
Prints information on command line feedback as an error (with red text).  
You can use [printf](http://lua-users.org/wiki/LuaPrintf) functionality.


## Running commands:
`Cmd ( string:format[, light userdata:undo], ... )`  
Returns string:command execution result (Ok, Syntax Error, Illegal Command...)  
You can use [printf](http://lua-users.org/wiki/LuaPrintf) functionality.  
Example: `Cmd("Go Exec %d Page %d",exec,page)`

`CmdIndirect ( string:cmd_to_execute[,light_userdata:undo[,light_userdata:target]] )`  
Returns nothing.  
?

`CmdIndirectWait ( string:cmd_to_execute[,light_userdata:undo[,light_userdata:target]] )`  
Returns nothing.  
?

`Timer ( function:name, number:dt, number:max_count[, function:cleanup][, light userdata:context object] )`  
Returns nothing.  

`Time ()`  
Returns a float as the current time passed in seconds since the start of the software?.  