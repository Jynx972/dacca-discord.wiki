# Welcome to the dacca-discord wiki!

## About
The Dice And Cart (DAC, or Dacca) program is a Discord bot written in Python 3.12 for use in TTRPG servers.  
He was born out of a need to replace an ageing piece of A4 paper that my D&D party was using to track all the items we stored in our cart.  
I used my skills as an amateur python developer to produce a rudimentary terminal program to track items against carrying capacity.  
Eventually, I wanted the party to have access to this information, so I looked into the "discord" python package and API to make DAC able to send messages to our D&D group's Discord Server.

On this wiki you can find various development notes and explanations for DAC, feel free to browse!

## How To Run
DAC was programmed to run on Unix-Like operating Systems and will not run on Windows Systems. See the [Windows Port Milestone](https://github.com/users/Jynx972/projects/3/views/1?filterQuery=milestone%3A%22Windows+Port%22) in the [Dacca Tracca Project](https://github.com/users/Jynx972/projects/3) for all tasks working towards a Windows Port.  
DAC is also entirely self-hosted, therefore in order to use him you will need to create your own application in the [Discord Developer Portal](https://discord.com/developers/home).  
You will need to copy the token generated for your application and paste it as the first line in the "tokenfile" file.  
You should then be able to invite your bot to your desired server (provided you have the permissions to) and run the "dac_main.py" file from a terminal with Python 3.12.
### Dependencies
You will need the following minimum package versions installed to run DAC:
| Package    | Min Version |
| ---------- | ----------- |
| discord.py | 2.3.2       |
| PyYAML     | 6.0.2       |

All other packages used are default Python 3.12 packages.