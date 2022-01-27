# Remarks
- Replace [p] with your custom prefix
- Replace {} with the required argument
- Built in commands have reserved names. This means that none of your servers can have the same name as one of the built in command

# Built In
### Reference Table
| command | arguments | description |
|---------|-----------|-------------|
| `[p]restart` | | Will restart the bot. Note that this does not restarts the linux proces but it reloads all the code |
| `[p]refresh` | | Refreshes the server.json config file. Needed after you add or remove servers |
| `[p]servers` | | Gives an overview of all the servers that you have access to |
| `[p]settings` | | Gives an overview of all your settings located in settings.json |
| `[p]setprefix {}` | prefix |Sets a new prefix |
| `[p]setactivity {} {} ` | [activity type](https://github.com/Topvennie/Discord-LinuxGSM/wiki/Configurations#reference-table), [activity text](https://github.com/Topvennie/Discord-LinuxGSM/wiki/Configurations#reference-table) | Sets a new bot activity. See the [configurations wiki](https://github.com/Topvennie/Discord-LinuxGSM/wiki/Configurations#reference-table) for the possible values of activity type
| `[p]setheadadmin {}` | Discord role id | Sets a new head admin role |
| `[p]setadmin {}` | Discord role id | Sets a new admin role |
| `[p]setmoderator {}` | Discord role id | Sets a new moderator role |
| `[p]setembedcolour` | int int int | Sets a new embed colour. Specify the rgb values by 3 numbers seperated by a space |

# Server Commands
### Remarks
- Each server added to servers.json becomes a new command
- To see all the server commands type `[p]{server name}` and replace {server name} by the server name