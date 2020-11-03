# Command Categories:
**WARNING: This documentation refers to a set of commands which are not yet released. When these features are fully implemented, this warning will be removed.**  
Aginah Bot's commands are broken into categories. These categories are displayed to the user in a DM when the `!aginah help` command is issued.

**Help:**  
`help`: Get a list of all available commands and a brief description of each.  

**Helpful Messages:**  
`setup`: Get instructions on how to start playing a specified game.  
`website`: Get the link to the website for a specified game.  
`code`: Get the link to the code repositories associated with this project.  

**Role Requestor:**  
`init-role-system`: Create a #role-request channel for users to interact with AginahBot and request roles.  
`destroy-role-system`: Delete the role-request channel and all categories and permissions created by this bot.  
`create-role-category`: Create a category for roles to be added to.  
`delete-role-category`: Delete a role category.  
`create-role`: Create a pingable role.  
`modify-role-reaction`: Alter the reaction associated with a role created by this bot.  
`modify-role-description`: Alter the description associated with a role created by this bot.  
`delete-role`: Delete a role created by this bot.

**Dynamic Room Systems:**  
`create-room-system`: Add a dynamic room system to this server. It will automatically create voice and text channels on demand.  
`destroy-room-system`: Remove a role system system from this server.  

**Event Scheduling:**  
`schedule`: View upcoming events or schedule a new one  

**Game Generator:**  
`generate`: Generate a game based on a preset or uploaded file.  
`presets`: Get a list of presets or download a preset file.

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

## Helpful Messages
### `setup game`
Print a link to the setup guide for a specified game.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| game | Yes | None | The short name of the game to get the setup guide for. |

### `website game`
Print a link to the website for a specified game.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| game | Yes | None | The short name of the game to get the website for. |

### `code [game]`
Print the URL of the code repositories associated with this project or another game.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| game | No | None | The short name of the game to get the repositories for. |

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

## Game Generator
### `generate game (preset|yamlFile|zipFile) [race]`
Generate a game given a preset or uploaded file. Also capable of generating games as a race if the game supports that functionality.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| game | Yes | None | The short name of the game to generate. |
| preset | Yes | None | The name of a preset provided by the `presets` command. |
| configFile | Yes | None | A player settings file, if supported. |
| zipFile | Yes | None | A zip file containing player settings files, if multiplayer games are supported. |
| race | No | None | If the game supports racing, including this argument will enable racing functionality. |

### `presets game [presetName]`
Get a list of presets for a game, or get a preset file directly.

**Aliases:**  
- None

**Arguments:**
| Argument | Required | Default | Description |
| -------- | -------- | ------- | :---------- |
| game | Yes | None | The game to get preset information for. |
| preset | Yes | None | The name of a preset provided by the `presets` command. If present, the bot will attach the preset file to a message. |