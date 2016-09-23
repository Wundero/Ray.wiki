## Channels
Channels are a way of controlling who sees what messages in chat. Each channel has several options:
###### Name
This is the name of the channel; it is displayed when the "/ch" command is executed.
###### Tag
This is the in-game text tag displayed when the {channel} variable is parsed; it can only be given color and style, as click/hover is handled internally.
[scr]
###### Permission
This is a limiting factor that requires those who wish to join the channel (that is, both to send messages to and receive messages from the channel) to have the permission node specified.
###### Range
This is a limiting factor that allows the plugin to determine who, in the same world as the sender, is allowed to see a message. Anything outside of this range will be cancelled.
###### Ranged Obfuscation
This modifies the above factor by reducing message clarity beyond the range limits. Enabling this feature extends the theoretical range beyond what it was set at, but if you are about 10 times farther than the range, you will not see the message.
[scrs]
###### Auto-join
This automatically makes players who join the server receive the messages from this channel, provided they have permission to. If this is the most populated channel which can be joined by the player, they will be set to speak in the channel if they do not already have a chosen speaking channel.
###### Hidden
This prevents the channel from showing up on the "/ch" command; it's name must be explicitly entered in order to join it.

### Setup
This plugin comes with two ways of setting up channels; defaults and builder.
#### Default setup
If you execute the command "/ch setup", the channel config will be automatically loaded with a default Global channel. If you wish, there are specifiable configurations [parameters for the command]:

Simple: Just the default global channel.

Advanced: Includes 3 different chat channels:
- Global: Everyone on the server can see this
- Local: Same world within 250 blocks
- Mod: Everyone with the permission "ray.channel.mod" can see this

Level: Includes 3 chat levels for different ranges:
- whisper: Range of 50 blocks
- talk: Range of 500 blocks
- shout: Unlimited range (can speak to those on other worlds with this only)

#### Builder setup
If you execute "/ray channel", the channel building command will execute. Following the directions and setting whatever values you want will build the channel for you. Keep in mind that every option except for Name is optional.