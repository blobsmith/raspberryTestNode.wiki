**Pré-requis:** 
* Un accès internet.
* Un Raspberry pi avec Raspbian installé. 
* Node.js installé avec nvm et NPM à jour.

## Installer Cloud9  
Installez une ancienne version de node.js sur le Raspberry pi pour démarrer cloud9.  
`nvm install 0.8.22`

Téléchargez cloud9 via github.  
`git clone https://github.com/ajaxorg/cloud9.git`

Installez les sous-modules de cloud9.  
`cd cloud9`  
`npm install`  
**Vous pouvez attendre un très long moment...**  

## Vérifier que tout fonctionne  
Get the Raspberry pi IP address to access via another computer (for me it's `192.168.0.15`)  
`ifconfig wlan0`  

Start cloud9 and listen response on all IP addresses (it could be only the IP address of your Raspberry pi...).  
`bin/cloud9.sh -l 0.0.0.0`  

**You can now go in another computer of your local network and access to cloud9 (http://192.168.0.15:3131/, put the IP of your Raspberry PI and not mine!!!).**  