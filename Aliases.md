Maybe the easiest to understand. Have you ever come across to see someone try a command that not exist? For example, a player who writte `!skin` instead `!ws`. So, very common and Aliases will be great for this. Its very very simple to do, lets create the command `!skin` to open `!ws` so.  
```
"aliases"
{
    "sm_ws"     "sm_skin"
}
```   
This is all you need. At the left, you put the original command. At the right, the command who will calls the original command.  
But sometimes we want to give multiples aliases to one command, so you dont need to repeat proccess again and again. You just can split commands with `;`.  
Here is an example:  
```
"aliases"
{
    "sm_ws"     "sm_skin;sm_skins;sm_weaponskin"
}
```  
Simple that way. 