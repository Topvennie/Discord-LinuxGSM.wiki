# Installation Requirements
### Ubuntu
If you already have python 3.9+ installed skipt to step 2

1. Install Python
```
sudo add-apt-repository ppa:deadsnakes/ppa 
sudo apt update 
sudo apt install python3.9 
```
Use the command `python3.9 -V ` to verify that the installation was successful

2. Download the git repository and upload the files to your linux machine

3. Make sure that every file (that you just downloaded and uploaded) has the right permissions \
If you don't know how to check the permissions or don't know which permissions to give then follow the [permissions](https://github.com/Topvennie/Discord-LinuxGSM/wiki/Permissions#linux-permissions) wiki page

4. Install Python dependencies
```
python3.9 -m pip install -r requirements.txt
```
# Configuration
### settings.json
1. Open `servers.json` located in the directory `configs` \
2. Set a custom prefix \
3. Set a bot token. If you don't know how to get one follow this [tutorial](https://www.writebots.com/discord-bot-token/) but do **not** invite the bot to your server \
4. Set the server id \
5. Set at least one staff role (head admin, admin or moderator)

### commands.json
Don't change anything for now
### servers.json
Don't change anything for now