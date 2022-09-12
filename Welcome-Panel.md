So, you want create a panel to your players. Thats great! lets do it together.  
In this case, we will create a very simple panel with only 3 items and the title.  
```
"welcome"
{
	"title" 	"Welcome {PLAYERNAME}!" 
	"closebutton" 	"1" 
	"timetoclose" 	"30"
			
	"items"
	{
			"item_1"    "Thank you for join us"
			"item_2"    "We hope you have fun"
			"item_3"    "In this server, you have {PING}ms"
	}
}
```  
When player join on server, he will be welcome by this panel. The plugin will save if he already see this and will not show again.  
  
Lets step by step. 
**"title"** - Menu title.  
**"closebutton"** - Menu should have a button to close? (0 = no | 1 = yes).
**"timetoclose"** - In seconds, when menu should close automatically. In our case, after 30 seconds menu will be closed. If 0 = Menu will not close until player do it.

**"items"** - Tell to plugin that we start menu items, so we dont change this.  
**"item_x"** - item number 'X'.

Our final result:  
![Welcome panel](https://cdn.discordapp.com/attachments/930437394975567923/1018623861773832244/unknown.png)