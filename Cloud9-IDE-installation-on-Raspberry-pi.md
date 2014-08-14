**Requirements:** 
* An internet access.
* A Raspberry pi with Raspbian installed. 
* Node.js installed from nvm and NPM updated.

## Install Cloud9  
Install an old version of node.js in the Raspberry pi to run cloud9.  
`nvm install 0.8.22`

Get cloud9 from github.  
`git clone https://github.com/ajaxorg/cloud9.git`

Install all sub-modules of cloud9.  
`cd cloud9`  
`npm install`  
**Wait a very long time...**  

## Check if it works  
Get the Raspberry pi IP address to access via another computer (for me it's `192.168.0.15`)  
`ifconfig wlan0`  

Start cloud9 and listen response on all IP addresses (it could be only the IP address of your Raspberry pi...).  
`bin/cloud9.sh -l 0.0.0.0`  

**You can now go in another computer of your local network and access to cloud9 (http://192.168.0.15:3131/, put the IP of your Raspberry PI and not mine!!!).**  