# Welcome to the first edition of "How To Configure Your Little Insect Robot"!


***
Hello, and welcome to the definitive 'Guide To This Config Nonsense'!

The config file should have been generated for you when you ran Centi for the first time and initialized all the variables you need to be able to run the bot. This wiki page describes **what each variable is**, **what it can be set to**, and **how to get the proper values**.

### `"_admins"`
list any admins or owners by user ID. these users will gain access to admin-locked commands, including editing the config file with $setval.

example: 
```
"150009845464956928": "owner",
"128423195366785024": "admin"
```

### `"_aliases"`
create any command shortcuts you want, using "%%" as a stand-in for the command prefix. i actually don't know if this still works!

example:
```
"%%egg": "%%goog egg {random}"`
```

### `"_api"`
this is **THE BIG ONE:** see [here!](https://github.com/maddoxdragon/Centipeetle/wiki/API-Setup)

### `"_colors"`
change your terminal colors to whatever you want for errors and whatnot! you can find info on getting the IDs [here.](https://misc.flogisoft.com/bash/tip_colors_and_formatting)

examples:

```      
"accent": "\u001b[92m",
"clear": "\u001b[0m",
"dark": "\u001b[90m",
"error": "\u001b[91m"
```

### `"_emoji"`
this one is mostly obsolete due to discord adding replies (and me adding reply support for these commands), but you can add quick reaction emojis to perform commands on messages. it also works with custom emojis!
example:
```
"addresp": "💬",
"aware": "📷"
```   

***

### `"bot_listening"`: true, false
whether or not centi can listen to messages from other bots.

### `"centi_del"`: true, false 
whether or not centi should attempt to delete messages, in the case of a command that hides the user input

### `"centi_logging"`: true, false
whether or not centi should write logs to /txt/centi.log

### `"centi_name"`: string
default is "Centipeetle", but you can change it to anything you want! the name is referenced in some commands.

### `"centi_toggle"`: true, false
toggles whether centi is running! this variable is automatically controlled by `$on` and `$off`.

### `"centi_version"`: string
arbitrary value that shows up on boot, or just a useful way to keep track of versioning.

### `"embed_color"`: string
hex color code value (without #) that controls the color of embed side panels.
 
### `"embed_icon"`: url
default is "https://didelph.me/img/centi/centi.png", but you can change it to any image! shows in the corner of embeds, and in help.

### `"members_intent"`: true, false
probably best to leave this on true; whether or not centi is allowed to know about server members! useful for several commands, give your bot user the same intent in the discord developer portal.

### `"prefix"`: string
default is "c", but it can be anything without spaces! controls normal user commands.

### `"prefix_admin"`: string
default is "$", but it can be anything without spaces! controls higher privileged commands.

### `"status"`: string
shows in the user list and on centi's profile while **enabled.**
 
### `"status_off"`: string
shows in the user list and on centi's profile while **disabled.** centi can be disabled using `$off`.

### `"status_toggle"`: true, false
whether or not centi has a status!

### `"status_purple"`: true, false
makes centi's status indicator **purple**, and changes the activity type to "Streaming". links to my twitch, sorry! on the bright side i don't stream, so nothing bad will happen.

### `"weather_rightalign"`: true, false
specific to `cweather` and `cwttr`; right aligning text looks nicer on most occasions.