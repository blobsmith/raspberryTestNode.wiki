**Requirements:**
* An internet access.
* A Raspberry pi with Raspbian installed.
* Node.js installed from nvm and NPM updated, (nvm in the folder /home/pi/.nvm).
* Cloud9 installed in the folder /home/pi/cloud9
  
## Launcher script for Cloud9  
**Copy-past the script below in a file named "launchercloud9" in /home/pi**  
`#!/bin/bash`  
  
`# use nvm for change node version`  
`USER_PI_DIRECTORY="/home/pi"`  
`cd $USER_PI_DIRECTORY`   
`source .nvm/nvm.sh`  
`nvm use 0.8.22 > /dev/null`  
  
`# launch cloud9 in public mode`   
`MY_PROJECT_PATH="$USER_PI_DIRECTORY/nodeI2c"`  
`cd  cloud9`  
`bin/cloud9.sh -l 0.0.0.0 -w $MY_PROJECT_PATH > /dev/null &`  
  
`echo "Launch cloud9 with project $MY_PROJECT_PATH..."`  
   
`exit 0`  
  
My Node.js project is in the folder /home/pi/nodeI2c.  
  
Get the Raspberry pi IP address to access via another computer  
`ifconfig`  
(for me it's `192.168.0.15`)  
  
Put to the script the execution rights.  
`chmod 775 launchercloud9`  
  
Launch the script and check that all works.  
`./launchercloud9`  
  
## Install the script to launch it when the raspberry pi started.
   
Copy the script in init.d  
`sudo cp launchercloud9 /etc/init.d/launchercloud9`   
  
Put the script in the system starter.  
`sudo update-rc.d launchercloud9 defaults`  
  
## Check if it works  
`sudo reboot`  
  
You must see this sentence when the raspberry pi started,  
**Launch cloud9 with project /home/pi/nodeI2c...**  
  
After started you can access to cloud9 via this url.  
`http://192.168.0.15:3131`  
(192.168.0.15 is the ip address of my raspberry pi on my local network)  