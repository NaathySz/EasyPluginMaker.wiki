
So we are now in "Chat" Section.
For this, lets say you want create a command to display a simple chat information, like a Discord link. So you will do:

```
"!discord"  
{  
   "print"   "https://discord.gg/YourDiscordLink"  
}
```

When player writte `!discord` in chat, the plugin will show this link. Simple, no?

Now, lets say you want display player informations, like section time, steam, etc.
Plugin can do it very simple for you. You will just need put:

```
"!myinfo"
{
   "print"   "Your nick is {PLAYERNAME}, you are playing for {SECTION_TIME}, your UserID is {USERID}, your SteamID is {STEAM32}, you have {PING}ms"
}
```
With this, it will be print to chat:  
![!myinfo example](https://cdn.discordapp.com/attachments/930437394975567923/1018644039802814544/unknown.png)

Thats cool! But we can add a bit of stylish on it. What about colors? and a chat tag? So we do  
```
"!myinfo"
{
   "print"   "{darkred}[TAG] {default}Your nick is {green}{PLAYERNAME}{default}, you are playing for {green}{SECTION_TIME}{default}, {default}your UserID is {green}{USERID}{default}, your SteamID is {green}{STEAM32}{default}, {default}you have {green}{PING}ms"
} 
```
And here we go:  
![!myinfo example](https://cdn.discordapp.com/attachments/930437394975567923/1018644454028087326/unknown.png)

Much better, right? 
Thats all for chat. You can try by yourself now, its simple and very useful.  

You can see all colors available by clicking here:  
https://steamuserimages-a.akamaihd.net/ugc/1687145409422722422/6D64FF7D53574FADD931920905E160E66B9A5ACB/?  
  
  
  
 **[Back](https://github.com/NaathySz/EasyPluginMaker/wiki/Aliases)‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ [Home](https://github.com/NaathySz/EasyPluginMaker/wiki/Home) ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ ‎ [Next ](https://github.com/NaathySz/EasyPluginMaker/wiki/Menus)**