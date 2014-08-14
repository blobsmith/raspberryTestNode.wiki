_(adapteur usb TP-Link TL-WN725N)_  

**Pré-requis:**  
* Un accès filaire à internet.
* Un Raspberry pi avec Raspbian installé.
* Un adapteur usb wifi compatible avec le Raspberry pi (allez sur la page [http://elinux.org/RPi_USB_Wi-Fi_Adapters](http://elinux.org/RPi_USB_Wi-Fi_Adapters) pour consulter la liste des adapteurs wifi supporté).  

## Installer le driver le l'adapteur wifi
Tapez la commande ci-dessous pour récupérer le numéro de version de Raspbian.  
`uname -a` (pour moi je garde le numéro #691)

Allez à l'url [http://www.raspberrypi.org/forums/viewtopic.php?p=462982](http://www.raspberrypi.org/forums/viewtopic.php?p=462982) et recherchez le numéro `#691`.  
Pour moi, ça correspond au nom de fichier 8188eu-20140616.tar.gz.

Connectez un cable réseaux (avec accès internet...) au Raspberry pi pour la commande suivante.  
`wget https://dl.dropboxusercontent.com/u/80256631/8188eu-20140616.tar.gz`  

Vous pouvez déconnecter le cable maintenant.  
Extraire et installez le driver téléchargé.  
`tar -xvzf 8188eu-20140616.tar.gz`  
`sudo install -p -m 644 8188eu.ko /lib/modules/3.12.22+/kernel/drivers/net/wireless`  

### Activation du plugin
Tapez les 2 comandes suivante pour activer le plugin.  
`sudo depmod -a`  
`sudo modprobe 8188eu`  

## Configuration du wifi

### Modifier le fichier /etc/network/interfaces
Modifez l'interface réseau pour activer le wifi (wlan0)  
`sudo nano /etc/network/interfaces`  

Vous pouvez trouver le contenu de mon fichier d'inerface ci-dessous.  
`auto lo`  

`iface lo inet loopback`  
`iface eth0 inet dhcp`  

`auto wlan0`  
`iface wlan0 inet dhcp`  
`wpa-conf /etc/wpa.conf`  

### Ajuter et modifier le fichier /etc/wpa.conf
`sudo nano /etc/wpa.conf`  
Vous pouvez trouver le contenu de mon fichier wpa.conf ci-dessous.
Cette configuration est écrite pour un réseau avec une clef WPA (faites attention aux majuscules et minuscules).  

`network={`   
	`ssid="MY_WIFI_NAME"`  
	`key_mgmt=WPA-PSK`  
	`psk="MY_WPA_KEY"`  
`}`  

## Vérification du wifi
Vous pouvez maintenant démarrer le wifi en redémarrant le Raspberry pi.  
`sudo reboot`  
Vous pouvez autrement juste activer le wifi avec la commande (`sudo ifup wlan0`) et le désactiver avec la commande (`sudo ifdown wlan0`)  

**Vérifiez que tout fonctionne**  
`ping -c 1 www.raspberrypi.org`  

**Attention:**  
* Si il y a une erreur de syntaxe dans un de vos fichiers, il peut apparaître l'erreur **/sbin/wpa_supplicant daemon failed to start** quant le Raspberry pi essaye de charger la configuration réseau.  
* Si il y a une erreur de syntaxe dans la saisi de votre clef wifi, vous verrez l'erreur **Operation not permitted**.  
* Dans les deux cas ci-dessus, vous verrez aussi l'erreur **No DHCPOFFERS received.**.  