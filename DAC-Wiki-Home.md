# Welcome to the dacca-discord wiki!

## About
The Dice And Cart (DAC, or Dacca) program is a Discord bot written in Python 3.12 for use in TTRPG servers.  
He was born out of a need to replace an ageing piece of A4 paper that my D&D party was using to track all the items we stored in our cart.  
I used my skills as an amateur python developer to produce a rudimentary terminal program to track items against carrying capacity.  
Eventually, I wanted the party to have access to this information, so I looked into the "discord" python package and API to make DAC able to send messages to our D&D group's Discord Server.

On this wiki you can find various development notes and explanations for DAC, feel free to browse!

## How To Run
DAC was programmed to run on Unix-Like operating Systems and will not run on Windows Systems. See the [Windows Port Milestone](https://github.com/users/Jynx972/projects/3/views/1?filterQuery=milestone%3A%22Windows+Port%22) in the [Dacca Tracca Project](https://github.com/users/Jynx972/projects/3) for all tasks working towards a Windows Port.  
DAC is also entirely self-hosted, therefore in order to use him you will need to create your own application in the [Discord Developer Portal](https://discord.com/developers/home). You will want to save the generated token for the config.yaml file (described below).  
You should then be able to invite your bot to your desired server (provided you have the permissions to) and run the "dac_main.py" file from a terminal with Python 3.12.
### Dependencies
You will need the following minimum package versions installed to run DAC:
| Package    | Min Version |
| ---------- | ----------- |
| discord.py | 2.3.2       |
| PyYAML     | 6.0.2       |

All other packages used are default Python 3.12 packages.

### Config
DAC uses a config.yaml file for a few things.  
You can find the file at: `src/config/config.yaml`  
#### ****Bot Token:****  
You will need to remove the `<Bot Token>` at the `instance: token` option and replace it with the token you got when creating your application in the developer portal (make sure you keep the `"` marks).  
#### ****Admin User:****  
DAC has a few features that are only accessible by an "Admin User" (such as rigging dice rolls or manually sending an error message).  
If you would like to configure an admin user (which I do recommend) you will need to enable the developer options on your Discord account by going to `Settings -> Developer` and setting `Developer Mode` to On.  
Once Developer Mode is enabled, find the desired account you want to be the admin user for your instance of DAC (ideally this will be the user that has the bot running on their machine) in the users sidebar of any server they are in. Right click the user and select `Copy User ID`. This will copy the user's UUID to your clipboard. You may then replace the `<User ID>` with what was copied to your clipboard.  
Make sure to save the file after making any changes.  