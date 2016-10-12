### Format Contexts
Format contexts define triggers for when formats fire. By default, these are the supported triggers; however, if you would like, you can fire formats based off of events or commands dynamically, and create the triggers you would like based off of that.

##### Chat
This is where messages sent to the server by players go by default.
[scr]
##### Private message
This is formatting handled internally by the plugin with it's /msg and /r commands. This context is split into three subcontexts: send message, receive message, and message spy.
[scrs]
##### Join/leave
These contexts are called when players join and leave the server.
[scr]
##### Welcome
This context is fired on the first time a player joins and is sent to everyone.
[scr]
##### Message of the day [MOTD]
This context is fired when a player joins and is only sent to the joining player.
[scr]
##### Achievement
This context is fired when someone earns an achievement.
[scr]
##### Kick
This context is fired when a player is kicked.
[scr]
##### Announcement
This context is fired when at least one player is on the server; it has a separate in-game builder as well, which builds the context such that it will work like standard announcements.
[scr]