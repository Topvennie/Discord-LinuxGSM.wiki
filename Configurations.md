# General
- Every configuration file is located inside /configs/
- Inside /configs/ there's a subdirectory /configs/examples/ which gives an example on how the setup of a csgo server would look like
- Strings always need to enclosed by either dubble or single quotes. 
- Numbers can be written as an integer or as an string
- Booleans (true or false) can be written as booleans, strings or simple 1 and 0

# Settings.json
## Reference Table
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
# Servers.json