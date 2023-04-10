# Using AginahBot on Your Discord Server

## Add AginahBot to your server
[Click here to add AginahBot to your server.](https://discord.com/oauth2/authorize?client_id=682767791585099776&scope=bot&permissions=293416987728)

## Permissions are required to access certain slash commands
Some slash commands require specific permissions to access. If a user is missing these permissions, the slash commands will not be visible to them. Required permissions are listed with each command description below. For example, the following command requires the `Administrator` permission:
```
{{Administrator}}
/role-create [Fun Roles] [Fun Person] [😄]
```

## Turn on the features you want
### Role-Request System
The role request system creates a channel called `#role-request` on your server. From there, users may react to messages to grant themselves roles.

To create roles, you must first create a role category. Once a category has been created, you may add roles and their assigned reactions to that category. You may have any number of categories, and those categories may contain any number of roles.

In the following example the role request system is enabled, a category called `Fun Roles` is created, and a role called `Fun Person` is added to that category.
```
{{Administrator}}
/role-system-enable

{{Manage Roles}}
/role-category-create [Fun Roles]
/role-create [Fun Roles] [Fun Person] [😄]
```

### Dynamic voice and text channels
The dynamic channel system allows you to create a category containing a `Start Game` voice channel. When a user enters the voice channel, a new voice and text channel are created with matching names, and the user in the `Start Game` voice channel is automatically moved to the new voice channel. Any users in the new voice channel are granted rights to its corresponding text channel. When all users have left the voice channel, both the voice and text channel are destroyed, including the history of the text channel. You may create any number of dynamic channel categories on your server.

To create a dynamic channel category called "Play Fun Games" on your server, use the following command:
```
{{Manage Channels}}
/room-system-create [Play Fun Games]
```

### Event Scheduling
You may schedule events to occur on your server, and ping a role associated with those events. To schedule an event, use the following command:
```
/schedule-new [2023-02-20] [15:00] [UTC - 5]
```

To see a list of all currently scheduled games, and the number of people who have RSVPed to them, you may use the `/schedule-view` command:
```
/schedule-view
```

### Mod Contact
If you wish users to be able to contact your moderator team privately, and without the pressure of directly messaging a moderator, you should enable the Mod Contact feature. Doing so will create a category called `Mod Contact` on your server which will contain a channel called `mod-contact`. There, users can click a button which will create a new text channel visible only to the moderator team and that user. To enable this feature, a moderator or above should issue the following command:
```
{{Administrator}}
/mod-contact-enable
```

### Tags
The bot can automatically respond to any message containing a tag with a predefined response. A tag is any word beginning with an ampersand (`&`). Tags may be defined, overwritten, or deleted. In the following example, a new tag is created:
```
{{Manage Messages}}
/tag-add [cheese] [I love cheese! My favorite type is Gouda.]
```

If any user sends a message with `&cheese ` in the body, the bot will respond with:
```
I love cheese! My favorite type is Gouda.
```

### Channel Logs
The bot can save the message history of a channel, up to 1000 messages. Those messages will be saved into a text file and presented to the user in an ephemeral message, meaning only the user who requested the logs will see the message and its attachment. To save the text log of a channel, use the following command:
```
{{Manage Messages}}
/save-log
```