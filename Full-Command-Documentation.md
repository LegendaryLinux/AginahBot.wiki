# Command Categories:
AginahBot's commands are broken into categories. These categories are displayed to the user in a DM when the `!aginah help` command is issued.

**Help:**  
`help`: Get a list of all available commands and a brief description of each.  

**Role Requestor:**  
`init-role-system`: Create a #role-request channel for users to interact with AginahBot and request roles.  
`destroy-role-system`: Delete the role-request channel and all categories and permissions created by this bot.  
`create-role-category`: Create a category for roles to be added to.  
`modify-role-category`: Change the name of a role category.  
`delete-role-category`: Delete a role category.  
`create-role`: Create a pingable role.  
`modify-role`: Change the name of a role.  
`modify-role-reaction`: Alter the reaction associated with a role created by this bot.  
`modify-role-description`: Alter the description associated with a role created by this bot.  
`delete-role`: Delete a role created by this bot.

**Dynamic Room Systems:**  
`create-room-system`: Add a dynamic room system to this server. It will automatically create voice and text channels on demand.  
`destroy-room-system`: Remove a role system system from this server.  

**Event Scheduling:**  
`schedule`: View upcoming events or schedule a new one.  
`cancel`: Cancel an upcoming scheduled event.
`post-schedule-board`: Create and pin in the current channel a message which contains an automatically updated list of scheduled events in the guild
`delete-schedule-board`: Delete a schedule board if it exists in the current channel

**Game Generator:**  
`generate`: Generate a game based on an uploaded file.

**Mod Contact:**  
`init-mod-contact`: Enable the Mod Contact feature on your Discord server.  
`destroy-mod-contact`: Disable this Mod Contact feature on your Discord server. This will also erase your server's mod contact history.

**Archipelago:**  
``ap-connect``: Begin monitoring an Archipelago game in the current text channel.  
``ap-disconnect``: Stop monitoring an Archipelago game in the current text channel.  
``ap-set-alias``: Associate your discord user with a specified alias.  
``ap-unset-alias``: Disassociate your discord user with a specified alias.

# Command Explanations
## Help
### `help [command]`
Send the user a list of available commands in the server the `help` command was used in.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| command | No | None | If provided, will print an extended description of the command to the current channel. |

## Role Requestor
### `init-role-system`
Create the `#role-request` channel on a server and the database entries to support it.

**Aliases:**  
- `irs`

**Arguments:**
- None

### `destroy-role-system`
Remove the `#role-request` channel from a server and remove all roles associated with it.

**Aliases:**  
- `drs`

**Arguments:**
- None

### `create-role-category categoryName`
Create a category within the role-request system on a server.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | Yes | None | The name of the role category to create on the server. |

### `modify-role-category categoryName`
Change the name of a role category.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| currentCategoryName | Yes | None | The current name of the role category to change. |
| newCategoryName | Yes | None | The new name of the role category. |

### `delete-role-category categoryName`
Remove a category from the role-request system on a server. Also removes all the roles within that category.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName| Yes | None | The name of the role category to remove from the server. |

### `create-role categoryName roleName reaction [description]`
Create a role within an existing category on a server. This role is pingable by anyone on the server.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | Yes | None | The category to add the role to. |
| roleName | Yes | None | The name of the role to create on the server. |
| reaction | Yes | None | The reaction a user will click to grant themselves a role. |
| description | No | None | Text to display after the role name in the `#role-request` channel. |

### `modify-role categoryName currentRoleName newRoleName`
Change the name of a role.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | Yes | None | The category to add the role to. |
| currentRoleName | Yes | None | The current name of the role you wish to change. Do not include an `@` symbol beforehand. |
| newRoleName | Yes | None | The name of the role you want to take the previous role's place. |


### `modify-role-reaction categoryName roleName reaction`
Change the reaction associated with a role. Users who are already assigned that role will keep it, though if they wish to remove the role, they will need to react, then un-react to the category message.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | Yes | None | The category containing the target role. |
| roleName | Yes | None | The role to after the reaction for. |
| reaction | Yes | None | The new reaction to associate with the role. |

### `modify-role-description categoryName roleName [description]`
Modify or remove the description of a role.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | Yes | None | The category containing the target role. |
| roleName | Yes | None | The role to after the description for. |
| description| No | None | The new description to use for the role. If omitted, the existing description will be removed. |

### `delete-role categoryName roleName`
Delete a role from a category. The role will also be removed from the server.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | Yes | None | The category containing the target role. |
| roleName | Yes | None | The role to delete. |

## Dynamic Room Systems
### `create-room-system categoryName`
Create a dynamic room category on your server. This category will contain a `#planning` text channel and a `Start Game` voice channel. When a user enters this voice channel, new voice and text channels with the same name will be created within the category. The user will be automatically moved to the new voice channel, and assigned a role to grant access to the text channel. Users who join the voice channel are granted access to the associated text channel, and those permissions are revoked when they leave the voice channel. When all users leave the voice channel, it will be automatically deleted, along with its associated text channel.

**Aliases:**  
- `crs`

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | No | "Dynamic Room Category" | The category name for the new dynamic room system. |

### `destroy-room-system categoryName`
Remove a dynamic room system from the server. All channels within this category will be deleted.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| categoryName | No | "Dynamic Room Category" | The category name of the dynamic room system to destroy. |

## Event Scheduling
### `schedule [role time]`
View upcoming scheduled events or schedule a new one. Users will be able to RSVP to an event by reacting to the schedule message. If this command is used with no arguments, a list of upcoming events will be displayed.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| role | No | None | A pingable role on the server. Useful for scheduling a particular game or event. |
| time | No | None | The intended time for the event to begin. Accepts several formats. |

### `cancel eventCode`
Cancel an upcoming scheduled event. A game can only be cancelled by a moderator or by the user who scheduled it.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| eventCode | Yes | None | An event code listed on a scheduled game message. |

### `post-schedule-board`
Create and pin a message containing an automatically updated list of scheduled events to this channel.

**Aliases:**  
- None

**Arguments:**
None

### `delete-schedule-board`
Delete a schedule board if it exists in this channel.

**Aliases:**  
- None

**Arguments:**
None

## Game Generator
### `generate configFile [race|tournament]`
Generate a game given a preset or uploaded file. Also capable of generating games as a race if the game supports that functionality.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| configFile | Yes | None | A player config file, or a zip file containing player config files. |
| race | No | None | Generate the game in race mode. |
| tournament | No | None | Generate the game in tournament mode. |

## Mod Contact
### `init-mod-contact`
Enable the Mod Contact feature on your Discord server.

**Aliases:**  
- None

**Arguments:**
- None

### `destroy-mod-contact`
Disable the Mod Contact feature on your Discord server. Note this will also delete your server's mod contact history.

**Aliases:**  
- None

**Arguments:**
- None

## Archipelago
### `ap-connect`
Begin monitoring an Archipelago game in the current text channel.

**Aliases:**  
- `apc`

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| server:port | Yes | None | The Archipelago server address and port (e.g. `192.168.1.101:38281`) |
| gameName | Yes | None | The proper name of the game you are playing (e.g. "A Link to the Past") |
| slotName | Yes | None | The `name` used in your config file. |

### `ap-disconnect`
Stop monitoring an Archipelago game in the current text channel.

**Aliases:**  
- `apd`

**Arguments:**
- None

### `ap-set-alias`
Associate your discord user with a specified alias.

**Aliases:**  
- `apsa`

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| alias | Yes | None | The player alias you wish to associate your Discord user with. |


### `ap-unset-alias`
Disassociate your discord user with a specified alias.

**Aliases:**  
- `apua`

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| alias | Yes | None | The player alias you wish to disassociate your Discord user with. |


### `ap-show-chat`
Show normal messages while connected to an AP game

**Aliases:**  
- `apsc`

**Arguments:**
None


### `ap-hide-chat`
Hide normal messages while connected to an AP game

**Aliases:**  
- `aphc`

**Arguments:**
None


### `ap-show-hints`
Show hint messages while connected to an AP game

**Aliases:**  
- `apsh`

**Arguments:**
None


### `ap-hide-hints`
Hide hint messages while connected to an AP game

**Aliases:**  
- `aphh`

**Arguments:**
None

### `ap-show-progression`
Show progression item messages while connected to an AP game. Hides other item messages

**Aliases:**  
- `apsp`

**Arguments:**
None


### `ap-show-items`
Show all item messages while connected to an AP game

**Aliases:**  
- `apsi`

**Arguments:**
None


### `ap-hide-items`
Hide all item messages while connected to an AP game

**Aliases:**  
- `aphi`

**Arguments:**
None