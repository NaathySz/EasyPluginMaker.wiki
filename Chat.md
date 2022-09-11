
Lets start by "Chat" first.
For this, lets say you want create a command to display a simple chat information, like a Discord link. So you will do:

```
"!discord"  
{  
   "print"   "https://discord.gg/YourDiscordLink"  
}
```

When player writte `!discord` in chat, the plugin will show this link.

Now, lets say you want display player informations, like section time, steam, etc.
Plugin can do it very simple for you. You will just need put:

```
"!myinfo"
{
   "print"   "You are playing for {SECTION_TIME} | Your UserID is {USERID} | Your SteamID is {STEAM32} | You have {PING}ms"
}
```
With this, it will be print to chat:  
![!myinfo example](https://cdn.discordapp.com/attachments/930437394975567923/1018625182266576966/unknown.png)

Thats cool! But we can add a bit of stylish on it. What about colors? and a chat tag?      
```
"!myinfo"
{
   "print"   "{darkred}[TAG] {default}Your name is {green}{PLAYERNAME} {red}| {default}You are playing for {green}{SECTION_TIME} {red}| {default}Your UserID is {green}{USERID} {red}| {default}Your SteamID is {green}{STEAM32} {red}| {default}You have {green}{PING}ms"
}
```