# Using AginahBot on Your Discord Server

## Add AginahBot to your server

[Click here to add AginahBot to your server.](https://discord.com/oauth2/authorize?client_id=682767791585099776&scope=bot&permissions=293416987728)

## Permissions are required to access certain slash commands

Some slash commands require specific permissions to access. Default permissions are listed with each command description below. Server administrators may change access to commands in the server's integration settings. For example, the following command requires the `Manage Roles` permission by default:

```
{{Manage Roles}}
/role-create [Fun Roles] [Fun Person] [😄]
```

## The Moderator Role

When AginahBot joins your server, it looks for a role called `Moderator` and makes note of that role. If no such role exists, it will create a role called `Moderator`. If you have a pre-existing role with a different name you would prefer to use, an administrator may issue the following command to change the role AginahBot will look for when determining if a user may take an action:

```
{{Administrator}}
/set-moderator-role [@RoleName]
```

It is safe to delete the `Moderator` role created by AginahBot after issuing this command.

For actions which check the moderator role, AginahBot also allows administrators and users whose highest role is at or above the moderator role. Access to slash commands is controlled separately by the permissions described above.

## Available Features

### Role-Request System

The role request system creates a channel called `#role-request` on your server. From there, users may click emoji buttons to grant themselves roles. Clicking the same button again removes the role.

To create roles, you must first create a role category. Once a category has been created, you may add roles and their assigned emoji to that category. Each category may contain up to twelve roles.

In the following example the role request system is enabled, a category called `Fun Roles` is created, and a role called `Fun Person` is added to that category.

```
{{Administrator}}
/role-system-enable

{{Manage Roles}}
/role-category-create [Fun Roles]
/role-create [Fun Roles] [Fun Person] [😄]
```

You may also provide a description when creating a role. Roles created by this system are pingable by default.

### Dynamic voice channels

The dynamic channel system allows you to create a category containing a `Create Room` voice channel. When a user enters this channel, a new voice channel is created, and the user is automatically moved to it. Text messages and room controls are available in the voice channel's built-in text chat. When all users have left the voice channel, it is destroyed along with its chat history.

To create a dynamic channel category called "Play Fun Games" on your server, use the following command:

```
{{Manage Channels}}
/room-system-create [Play Fun Games]
```

The user who created a room becomes its owner. The owner or a moderator may use the buttons in its chat to perform the following actions:

- Rename Channel changes the name of the voice channel.
- Close Room adds `(Closed)` to the channel name. Users may still join the channel.
- Send Event Ping sends a reminder to users who have RSVPed to a selected event. Events starting within the next two hours or which started within the last two hours are available. Room owners may select their own events, while moderators may select other users' events as well.
- Transfer Ownership assigns a new owner to the room.

Channel access follows the category's permissions. AginahBot does not change access as users join and leave the room.

### Event Scheduling

You may schedule events to occur on your server, and optionally ping a role associated with those events. To schedule an event, use the following command:

```
/schedule-new [2027-02-20] [15:00] [UTC - 5] [Fun Games] [2] [@PingableRole]
```

The options are the date, time, UTC offset, title, duration in hours, and an optional role to ping. The title and duration are required. Discord will display the scheduled time in each user's local timezone.

You may also schedule an event using a UNIX timestamp in seconds, or a number of hours and minutes from now:

```
/schedule-new-ts [unix-timestamp] [Fun Games] [2]
/schedule-new-relative [1] [30] [Fun Games] [2]
```

Both commands also accept an optional role to ping. The relative example schedules a two-hour event starting in one hour and thirty minutes.

Users may click Confirm RSVP on an event's message to RSVP, or Cancel RSVP to remove themselves from the list.

To alter the date or time of an upcoming event, the following command may be used:

```
/schedule-adjust [eventCode] [duration-in-hours] [days] [hours] [minutes]
```

The event code and duration are required. Days, hours, and minutes are optional adjustments to the existing start time. Positive values move the event later, and negative values move it earlier. To cancel an upcoming event, use the following command:

```
/schedule-cancel [eventCode]
```

An event may be adjusted or cancelled by the user who scheduled it, or by a moderator.

To see upcoming events, use the `/schedule-view` command. If the server has schedule boards, this command will instead provide links to those boards.

```
/schedule-view
```

To post a schedule board in the current channel, use the following command. The board will be pinned, and will update automatically.

```
{{Manage Messages}}
/schedule-board-post
```

To remove the schedule board from the current channel, use `/schedule-board-delete`, which also requires Manage Messages.

To automatically create a thread for each scheduled event, an administrator may issue the following command. Users who RSVP will be added to the event's thread.

```
{{Administrator}}
/schedule-option-threads [True]
```

To limit the roles which may be pinged by the scheduling commands, a user with Manage Roles may enable the role whitelist system and grant specific roles to be pinged.

```
{{Manage Roles}}
/role-whitelist-enable
/role-whitelist-add [@RoleName]
```

Use `/role-whitelist-delete [@RoleName]` to remove a role from the whitelist, or `/role-whitelist-disable` to disable the whitelist and clear its entries. Both commands require Manage Roles.

### Mod Contact

If you wish users to be able to contact your moderator team privately, and without the pressure of directly messaging a moderator, you should enable the Mod Contact feature. Doing so will create a category called `Mod Contact` on your server which will contain a channel called `mod-contact`. There, users can click a button which will create a new text channel for the moderator team and that user. Administrators may also view these channels. To enable this feature, an administrator should issue the following command:

```
{{Administrator}}
/mod-contact-enable
```

A user with Manage Channels may also open a mod-contact with a specified user:

```
{{Manage Channels}}
/mod-contact-open [@user]
```

When a conversation is finished, a user with Manage Channels may issue `/mod-contact-resolve` in that channel. This deletes the channel, so save a log first if you wish to keep its message history.

### Tags

The bot can automatically respond to a message containing a tag with a predefined response. A tag begins with an ampersand (`&`), followed by letters, numbers, or underscores. Tags may be defined, overwritten, or deleted. In the following example, a new tag is created:

```
{{Manage Messages}}
/tag-add [cheese] [I love cheese! My favorite type is Gouda.]
```

If a user sends a message with `&cheese` in the body, the bot will respond with:

```
I love cheese! My favorite type is Gouda.
```

Use `/tag-add` again with the same name to change its response, or `/tag-delete [cheese]` to remove it. Both commands require Manage Messages. Users may issue `/tag-list` to see the tags available on the server.

### Channel Logs

The bot can save the message history of a channel, up to 1000 messages. Those messages will be saved into a text file and presented to the user in an ephemeral message, meaning only the user who requested the logs will see the message and its attachment. To save the text log of a channel, use the following command:

```
{{Manage Messages}}
/save-log
```

By default, the bot saves up to 100 messages. You may specify a limit from 1 to 1000:

```
{{Manage Messages}}
/save-log [1000]
```

### Message History

If you wish to log edited and deleted messages, an administrator may enable the message history feature:

```
{{Administrator}}
/message-history-enable
```

This creates a `#message-history` channel for the moderator team. The bot posts message changes and deletions there as they occur. Deleted messages which the bot cannot retrieve are not logged, and earlier edits and deletions are not recovered.

To disable this feature and delete its log channel, an administrator may issue `/message-history-disable`.

### Pin Permissions

To grant permissions for a user to pin and unpin messages in the current channel, a user with Manage Messages may issue the following command:

```
{{Manage Messages}}
/pin-grant [@user]
```

The user may then issue the following commands in that channel. Either a message link or message ID may be used.

```
/pin [messageLink]
/unpin [messageLink]
```

To remove a user's permission or list the users with pin permissions, use the following commands:

```
{{Manage Messages}}
/pin-revoke [@user]
/pin-list
```

The grant, revoke, and list commands also accept an optional channel. If no channel is selected, they apply to the current channel. Moderators may use `/pin` and `/unpin` without a separate grant.

### Bot Profile Picture

You may change the bot's profile picture for your server without changing its picture on other servers. A user with Manage Server may issue the following command with a direct URL to an image:

```
{{Manage Server}}
/set-profile-picture [image-url]
```

To reset the bot's profile picture for your server, use the following command:

```
{{Manage Server}}
/unset-profile-picture
```
