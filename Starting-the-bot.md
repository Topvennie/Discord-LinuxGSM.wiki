# First Time
If it's the first time starting the bot run the command with root privileges \
`python3.9 discordLinuxGSM.py` \
to start the bot \
When the bot starts without any errors you can invite the bot with the link printed in the console \
Stop the bot again by pressing CTRL + C and head over to the next section \

# Background
To start the bot as a background process run the command \
`nohup python3.9 discordLinuxGSM.py &&` \
If you ever want to stop the bot run the command \
`ps aux | grep discordLinuxGSM` \
Get the number in the second column and run \
`kill {number}` \
and replace {} by the actual number \