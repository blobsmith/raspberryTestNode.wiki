**Pré-requis:** 
* Un accès internet.
* Un Raspberry pi avec Raspbian installé. 
* Node.js installé avec nvm et NPM à jour, (nvm dans le dossier /home/pi/.nvm).
* Cloud9 installé dans le dossier /home/pi/cloud9
  
## Script de démarrage de Cloud9
**Copiez le script ci-dessous et collez-le dans un fichier nommé "launchercloud9" dans /home/pi**  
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
  
Le projet Node.js que je démarre est dans la dossier /home/pi/nodeI2c.  
Récupérez l'adresse IP du Raspberry pi pour pouvoir y accéder à travers le réseau via un autre ordinateur  
`ifconfig`  
(pour moi c'est `192.168.0.15`)  
  
Donnez les droits d'execution au script.  
`chmod 775 launchercloud9`  
  
Démarrez le script pour vérifier que tout fonctionne.  
`./launchercloud9`   
  
## Installer le script pour qu'il s'execute au démarrage du raspberry pi.
  
Copiez le script dans init.d  
`sudo cp launchercloud9 /etc/init.d/launchercloud9`  
  
Déclarez le script au démarrage du système.  
`sudo update-rc.d launchercloud9 defaults`  
  
## Vérifier que tout fonctionne  
`sudo reboot`  
  
Vous devriez voir inscrit au démarrage du raspberry pi la phrase,  
**Launch cloud9 with project /home/pi/nodeI2c...**  
  
Après redémarrage vous pouvez accéder à cloud9 via l'url  
`http://192.168.0.15:3131`  
(192.168.0.15 étant l'ip de mon raspberry pi sur mon réseau local)  