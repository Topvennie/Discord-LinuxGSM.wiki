# Discord Permissions
### Bot
The bot requires the following permissions
- Manage messages
- Send messages
### User
There are three types of staff roles
- Head admin
- Admin
- Moderator
A Head admin also has access to the commands for admins and moderators \
Admins have access to the commands for moderators \

Users with the `adminstrator` permission have the same access as someone with the head admin role

# Linux Permissions
### Files
Make sure that each file has the right permission \
- Every file requires read permission
- `.py` files require the execute permissions as well
- Files inside the `config` and `log` directory require write permissions as well and so do the directories `config` and `log`
If you don't know how to check or set permissions in linux then go inside the directory where've placed all the files of the bot and run the command
```
find . -exec chmod a+rwx {} \;
```
This will give read, write and execute permission to every file inside that directory \
Only do this if the files for the bot are in it's own directory \
If you want to learn more about file permission then I recommend you look up a [tutorial](https://www.guru99.com/file-permissions.html)
### Startup
The bot requires the permission to switch to different users as some commands require to be executed as a different user \
The easiest way to do this is by starting the bot as root