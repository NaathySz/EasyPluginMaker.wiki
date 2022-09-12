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
"title" is menu title.  
"closebutton" is if menu can have a button to close or not. You can put `0` to not and `1` to yes.
"timetoclose" is in seconds, when menu should close automatically. In our case, after 30 seconds menu will be closed. You can set `0` to only close when player click the closebutton.  

"items" is menu items, so we dont change this.  
"item_1"  is our first item, so can change it by whatever you want and same with below items. You can also put more items on it, by adding `"item_4"`, etc  

Our final result:  
![Welcome panel](https://cdn.discordapp.com/attachments/930437394975567923/1018623861773832244/unknown.png)