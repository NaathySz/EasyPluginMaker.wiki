So you want create a submenu. Thats simple too.  
So, lets go. We will create an menu to display informations of the server. Of course that will be big and confuse, so the submenus will work perfectly here. Lets use them as sections.  
```
"!serverinfo"
{
	"title" 	"Server info"
	"closebutton" 	"1"
	"timetoclose" 	"120"
			
	"items"
	{
		"Our links"
		{
			"value"    ""
			"submenu"
                   	{
				"title"         "Links" 
				"closebutton"     "1"
				"timetoclose"     "120"
                        
				"items"
				{
					"Steam group"
					{
						"value"    "sm_steam"
					}
                            		"Website"
                            		{
                            			"value"    "sm_site" 
                            		}
                            		"Discord"
                            		{
                            			"value"    "sm_discord" 
                            		}
				}
                   	}
		}
		"Our staffs"
		{
			"value"    ""
			"submenu"
                        {
				"title"         "Staff list" 
				"closebutton"     "1"
				"timetoclose"     "120"
                        
				"items"
				{
					"Staff name"
					{
						"value"    ""
					}
                            		"Staff name"
                            		{
                            			"value"    "" 
                            		}
				}
                   	}
		}
	}
}
```

We did a small menu here. Of course you can do bigger, but i think it will not be useful to wiki.  

By the way, lets analyze this:  
We writte **"submenu"** below **"value"** and start a new menu on this. So, when player select one of these items, a new menu will open.  
Also, if we dont want execute any command when player select the item, we can just leave **"value"** empty as we did.  
Our final result:  

![Submenu](https://user-images.githubusercontent.com/97997774/189567284-5126311b-91b6-4d2d-99fa-c90700fe46a8.gif)
