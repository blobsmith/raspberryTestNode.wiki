**Pré-requis:** 
* Un Raspberry pi avec Raspbian installé. 
* Un accès internet.

## Mise à jour de Raspbian
`sudo apt-get update`  
`sudo apt-get upgrade`  
**Attendre un très long moment...**  

## Installation de npm  
_(Node packaged modules, [https://www.npmjs.org/](https://www.npmjs.org/))_  
 
`sudo apt-get install npm`  

## Installation de nvm  
_(Node Version Manager, [https://github.com/creationix/nvm](https://github.com/creationix/nvm))_  

Téléchargez la dernière version de nvm via github et la mettre dans le dossier `.nvm`.  
`git clone https://github.com/creationix/nvm.git ~/.nvm`  

`sudo nano ~/.bashrc`  
**Vous devez ajouter maintenant la ligne `source ~/.nvm/nvm.sh` à la fin de ce fichier.**  
Puis sauvez et quittez le fichier via la commande `CTRL+X`.  

`sudo nano ~/.profile`  
**Vous devez ajouter maintenant la ligne `source ~/.nvm/nvm.sh` à la fin de ce fichier.**  
Puis sauvez et quittez le fichier via la commande `CTRL+X`.  

`sudo reboot`  

## Vérifier que l'installation fonctionne  
`npm -v`  
Doit retourner la version de npm installé. (pour moi 1.1.4)  

`nvm --version`  
Doit retourner la version de nvm installé. (pour moi 0.13.1)

## Installer Node.js
Vous pouvez voir toutes les versions de node.js à cette url [http://nodejs.org/dist/](http://nodejs.org/dist/).   Quant vous cliquez sur [http://nodejs.org/dist/v0.10.26/](http://nodejs.org/dist/v0.10.26/), Vous pouvez voir que cette version a été compilé pour Raspberry pi par la présence du fichier `node-v0.10.26-linux-arm-pi.tar.gz`.   

Installez une version récente de node.js pour mettre à jour npm.  
`nvm install 0.10.26`  
`npm update -g npm`  