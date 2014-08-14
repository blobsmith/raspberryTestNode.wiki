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
Récupérez l'adresse IP du Raspberry pi pour pouvoir y accéder à travers le réseau via via un autre ordinateur   
`ifconfig wlan0`  
(pour moi c'est `192.168.0.15`)  

Démarrez Cloud9 en le faisant écouter sur n'importe quelle adresse IP (on pourrai stipuler uniquement l'adresse IP du Raspberry pi...).  
`bin/cloud9.sh -l 0.0.0.0`  

**Vous pouvez aller maintenant sur un autre ordinateur de votre réseau local pour accéder à Cloud9 (http://192.168.0.15:3131/, tapez l'adresse IP de votre Raspberry PI et non du mien!!!).**  