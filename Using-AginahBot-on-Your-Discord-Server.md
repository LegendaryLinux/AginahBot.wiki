# Using AginahBot on Your Discord Server

## Add AginahBot to your server
[Click here to add AginahBot to your server.](https://discord.com/oauth2/authorize?client_id=682767791585099776&scope=bot&permissions=406160927824)

## Command Prefix
To send a command to AginahBot, you must first type his command prefix into any channel in which the bot is present.  
The command prefix is `!aginah`.

## Turn on the features you want
### Role-Request System
The role request system creates a channel called `#role-request` on your server. From there, users may react to messages to grant themselves pingable roles.

To create roles, you must first create a role category. Once a category has been created, you may add roles and their assigned reactions to that category. You may have any number of categories, and those categories may contain any number of roles.

In the following example the role request system is enabled, a category called `Fun Roles` is created, and a role called `Fun Person` is added to that category.
```
!aginah init-role-system
!aginah create-role-category "Fun Roles"
!aginah create-role "Fun Roles" "Fun Person" :tada: This is an example description.
```

### Dynamic voice and text channels
The dynamic channel system allows you to create a category containing a `#planning` text channel and a `Start Game` voice channel. When a user enters the voice channel, a new voice and text channel are created with matching names, and the user in the `Start Game` voice channel is automatically moved to the new voice channel. Any users in the new voice channel are granted rights to its corresponding text channel. When all users have left the voice channel, both the voice and text channel are destroyed, including the history of the text channel. You may create any number of dynamic channel categories on your server.

To create a dynamic channel category called "Play Fun Games" on your server, use the following command:
```
!aginah create-room-system "Play Fun Games"
```

### Event Scheduling
You may schedule events to occur on your server, and ping a role associated with those events. To schedule an event for a specific time, use the following command (the role is optional):
```
!aginah schedule 17:00 America/New_York @MyRole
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
You can use the bot to generate games from the Archipelago website. To generate a game, use the `generate`, command. If the game has racing support, you may also generate a racing seed.
```
!aginah generate [uploaded-file]
!aginah generate race [uploaded-file]
```

### Mod Contact
If you wish users to be able to contact your moderator team privately, and without the pressure of directly messaging a moderator, you should enable the Mod Contact feature. Doing so will create a category called `Mod Contact` on your server which will contain a channel called `mod-contact`. There, users can click a button which will create a new text channel visible only to the moderator team and that user. To enable this feature, an administrator should issue the following command:
```
!aginah init-mod-contact
```

### Get more info about a command
You may issue the following command to get a list of all commands you have access to. AginahBot will send you a DM so your users don't try to use administrator commands (even though they don't have permission to). You may also ask for more information about a specific command.
```
!aginah help
!aginah help commandName
```