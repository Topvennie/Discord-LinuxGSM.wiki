# General
- Every configuration file is located inside [configs/](https://github.com/Topvennie/Discord-LinuxGSM/tree/main/configs)
- Inside [configs/](https://github.com/Topvennie/Discord-LinuxGSM/tree/main/configs) there's a subdirectory [configs/examples/](https://github.com/Topvennie/Discord-LinuxGSM/tree/main/configs/examples) which gives an example on how the setup of a csgo server would look like
- Strings always need to enclosed by either dubble or single quotes. 
- Numbers can be written as an integer or as an string
- Booleans (true or false) can be written as booleans, strings or simple 1 and 0

# Settings.json
### Reference Table
| Field | Type | Requirements | Notes |
|-------|------|--------------|-------|
| `prefix` | string | required | |
| `token` | string | required | If you don't know how to get a bot token read the [installation wiki](https://github.com/Topvennie/Discord-LinuxGSM/wiki/First-Installation#configuration) |
| `activity type` | string | required | The type of activity your bot shows. Can be either `watching` `playing` or `listening`. Leave empty to disable |
| `activity text` | string | required | The text that goes with the activity. Is required if you set an activity |
| `server` | int | required | The server id of where you want to use the commands |
| `head admin` | int | required | The role id of the head admin role. Leave empty to disable |
| `admin` | int | required | The role id of the admin role. Leave empty to disable |
| `moderator` | int | required | The role id of the head admin role. Leave empty to disable | 
| `embed colour` | list | required | The colour of the embeds that the bot sends. Has to be a list consisting of three integers each between 0 and 255 representing rgb values |

# Commands.json
### Remarks
- Extremely flexible and allows you to do close to any task as long as it ends
- Be carefull when adding new commands. If you don't have a lot of linux knowledge stick to server commands and the built in commands
- The key value is used as it's name and is the value you need to reference to inside servers.json

### Reference Table
| Field | Type | Requirements | Notes |
|-------|------|--------------|-------|
| `server_command` | boolean | required | If the command is a built in command by LinuxGSM aka it's used on the server file or it's a regular linux command |
| `command` | string | required | The actual command that's used. If you need users input you can add {}. Each set a bracket will be replaced by an input given by the user |
| `require path` | boolean | required | If the command uses a different path than the one specified by the server. Generally needed if it's a server command |
| `strip user input` | boolean | required | Whether to check the users input. Generally recommended if you require input as it prevents users from executing a command in a different directory than the intented |

# Servers.json
### Reference Table 
| Field | Type | Requirements | Notes |
|-------|------|--------------|-------|
| `name` | string | required | The name of the server |
| `user` | string | required | The name of the linux owner of the serverfiles |
| `path` | string | required | The path to the server script file |
| `head admin` | list | required | List of every command that the head admin role can use |
| `admin` | list | required | List of every command that the admin role can use |
| `moderator` | list | required | List of every command that the moderator role can use |
| `commands` | dict | required | Every command that's in head admin, admin or moderator needs to be in here |
| `name` | string | required | Name of the command as will be shown in discord |
| `user` | string | required | Linux user that needs to executed the command, leave empty to set to root |
| `command` | string | required | The name of the command as specified in commands.json |
| `path` | string | optional | The path of where the command has to be executed from