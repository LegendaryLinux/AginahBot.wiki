# Using AginahBot on Your Discord Server

## Add AginahBot to your server
[Click here to add AginahBot to your server.](https://discord.com/oauth2/authorize?client_id=682767791585099776&scope=bot&permissions=285240400)

## Command Prefix
To send a command to AginahBot, you must first type his command prefix into any channel in which the bot is present.  
The command prefix is `!aginah`.

## Turn on the features you want
### Role-Request System
The role request system creates a channel called `#role-request` on your server. From there, users may react to messages to grant themselves pingable roles.

To create roles, you must first create a role category. Once a category has been created, you may add roles and their assigned reactions to that category. You may have any number of categories, and those categories may contain any number of roles.

In the following example the role request system is enabled, a category called `FunRoles` is created, and a role called `FunPerson` is added to that category.
```
!aginah init-role-system
!aginah create-role-category FunRoles
!aginah create-role FunRoles FunPerson :tada: This is an optional description.
```

### Dynamic voice and text channels
The dynamic channel system allows you to create a category containing a `#planning` text channel and a `Start Game` voice channel. When a user enters the voice channel, a new voice and text channel are created with matching names, and the user in the `Start Game` voice channel is automatically moved to the new voice channel. Any users in the new voice channel are granted rights to its corresponding text channel. When all users have left the voice channel, both the voice and text channel are destroyed, including the history of the text channel. You may create any number of dynamic channel categories on your server.

To create a dynamic channel category called "Play-Fun-Games" on your server, use the following command:
```
!aginah create-room-system Play-Fun-Games
```

### Event Scheduling
You may schedule events to occur on your server, and ping a role associated with those events. To schedule an event for a specific time, use the following command:
```
!aginah schedule @GameRole 17:00 GMT
```

The following time formats are allowed:  
`X:00`: Schedule a game for the next occurrence of the provided minutes value  
`HH:MM TZ`: Schedule a game for the next occurrence of the provided time.  
`MM/DD/YYYY HH:MM TZ`: Schedule a game for the specific provided date and time.  
`YYYY-MM-DD HH:MM TZ`: Schedule a game for a specific provided date and time.

To see a list of all currently scheduled games, and the number of people who have RSVPed to them, you may use the `schedule` command without any arguments:
```
!aginah schedule
```

### Generate a game
**WARNING: This syntax for this feature is going to change in the near future.**

You can use the bot to generate games from the websites that host them. To generate a game, use the `generate`, command. If the game has racing support, you may also generate a racing seed.

**Current syntax, which will change very soon:**
```
!aginah generate presetName
!aginah generate presetName race
```

**Upcoming syntax, which will support more than just A Link to the Past:**
```
!aginah generate zelda3 presetName
!aginah generate zelda3 presetName race
```

### Game presets
**WARNING: This syntax for this feature is going to change in the near future.**

AginahBot keeps a set of game presets for each game it supports. To get the list of presets, or to get the file containing the preset data, you may issue one of the following commands:  
**Current syntax, which will be changing very soon:**
```
!aginah presets
!aginah presets presetName
```

**Upcoming syntax, which will support more than just A Link to the Past:**
```
!aginah presets zelda3
!aginah presets zelda3 presetName
```

### Get more info about a command
You may issue the following command to get a list of all commands you have access to. AginahBot will send you a DM so your users don't try to use administrator commands (even though they don't have permission to). You may also ask for more information about a specific command.
```
!aginah help
!aginah help commandName
```