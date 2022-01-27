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

2. Install Python dependencies
```
python3.9 -m pip install -r requirements.txt
```
# Configuration
### settings.json
3. Open `servers.json` located in the directory `configs` \
4. Set a custom prefix \
5. Set a bot token. If you don't know how to get one follow this (tutorial)[https://www.writebots.com/discord-bot-token/] but do **not** invite the bot to your server \
6. Set the server id \
7. Set at least one staff role (head admin, admin or moderator)

### commands.json
Don't change anything for now
### servers.json
Don't change anything for now