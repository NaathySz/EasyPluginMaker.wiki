Well, as you can see in the previous tutorial, we did an submenu with staff list, but we still can select it. Thats not really useful for just informations without command, like our case. So lets learn now how to disable items. We will get that section and disable that items.  
```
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
                                "disabled"    "1"
			}
                        "Staff name"
                        {
                        	"value"    ""
                                "disabled"    "1"
                        }
		}
        }
}
```  
We just put **"disabled"** below our **"value"**. So much better for display only informations.  
Our final result:  
![Disabled](https://user-images.githubusercontent.com/97997774/189567899-0abee98d-8c04-491d-9825-0ff57366425a.gif)
