This will be a bit large, so im sorry if its confuse. By the way, lets start.  
Lets create a menu to navigate between our basic server commands. For it, we should do  
```
	"!commands"
	{
	"title" 	"Commands menu" 
	"closebutton" 	"1" 
	"timetoclose" 	"0" 
			
	"items"
	{
		"Our Discord"
		{
			"value" "sm_discord"
		}
		"Our Steam Group"
		{
			"value" "sm_steam"
		}
		"Our Site"
		{
			"value" "sm_site"
		}
		"See leaderboard"
		{
			"value" "sm_top"
		}
		"See your rank"
		{
			"value" "sm_rank"
		}
	}
}
```  
Let me explain step by step:  
"!commands" is what we need writte in chat to open this menu.  
"title" is our menu title  
"closebutton" is if our menu should have a button to close. (0 = no | 1 = yes)  
"timetoclose" is how many seconds menu close automatically. In our case, we did `0`, what means that never will close, unless the player do it.  
  
"items" is saying to the plugin that we start to edit our items now. Dont change this name.  

"Our Discord" is our first item name  
"value" is if player select this item, then that command will be called.  

Our final result for this:  
![Menu example](https://cdn.discordapp.com/attachments/930437394975567923/1018687931566788618/unknown.png)