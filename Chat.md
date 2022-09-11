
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
   "print"   "You are playing for {SECTION_TIME} | Your UserID is {USERID} | Your SteamID is {STEAM32} | Your have {PING}ms"
}
```
With this, it will be print to chat:
[IMAGES SOON]