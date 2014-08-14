**Pré-requis:** 
* Un Raspberry pi avec Raspbian installé. 
* Un accès internet.

## Mise à jour de Raspbian
`sudo apt-get update`  
`sudo apt-get upgrade`  
**Wait a very long time...**  

## Install npm  
_(Node packaged modules, [https://www.npmjs.org/](https://www.npmjs.org/))_  
 
`sudo apt-get install npm`  

## Install nvm  
_(Node Version Manager, [https://github.com/creationix/nvm](https://github.com/creationix/nvm))_  

Download the last version of nvm from github and put it in the folder `.nvm`.  
`git clone https://github.com/creationix/nvm.git ~/.nvm`  

`sudo nano ~/.bashrc`  
**You have to add the line `source ~/.nvm/nvm.sh` at the end of this file.**  

`sudo nano ~/.profile`  
**You have to add the line `source ~/.nvm/nvm.sh` at the end of this file.**  

`sudo reboot`  

## Check if installation work
`npm -v`  
Should return you version of npm installed. (for me 1.1.4)  

`nvm --version`  
Should return you version of nvm installed. (for me 0.13.1)

## Install Node.js
You can see all available version of node js at this url [http://nodejs.org/dist/](http://nodejs.org/dist/).   When you click on [http://nodejs.org/dist/v0.10.26/](http://nodejs.org/dist/v0.10.26/), you can see that it was compiled for the raspberry pi (you can see the file: `node-v0.10.26-linux-arm-pi.tar.gz`).   

Install node.js recent version to upgrade npm.  
`nvm install 0.10.26`  
`npm update -g npm`  