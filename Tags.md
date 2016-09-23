## Tags
Tags are a generic "button" that allows dynamic functionality to be built into the plugin.

There are several types of tags included in the plugin:
##### Selectable tags
These tags are really a container for multiple tags. For example:
```
tags {
  selectable {
    tag1 {
      ...
    }
    tag2 {
      ...
    }
  }
  ...
}
```
Players are allowed to select which tag is displayed when the variable {tag:selectable} is parsed with them as the sender. For example, Wundero might have selected tag1, and Notch tag2. In game:
```
Notch [Mojang]: Hi
Wundero [Ray]: Hello
```
Config:
```
format: {displayname} {tag:selectable}: {message}
...
tags {
  selectable {
    tag1 {
      ... [Mojang] text
    }
    tag2 {
      ... [Ray] text
    }
  }
}
```
TODO in-game builder + how to
##### Social media tags
These tags are tags that will hold information about the player's social media account links. TODO this.
##### OTHERS [TODO]