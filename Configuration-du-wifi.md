_(adapteur usb TP-Link TL-WN725N)_  

**Pré-requis:**  
* Un accès filaire à internet.
* Un Raspberry pi avec Raspbian installé.
* Un adapteur usb wifi compatible avec le Raspberry pi (allez sur la page [http://elinux.org/RPi_USB_Wi-Fi_Adapters](http://elinux.org/RPi_USB_Wi-Fi_Adapters) pour consulter la liste des adapteurs wifi supporté).  

## Installer le driver le l'adapteur
Tapez la commande ci-dessous pour récupérer le numéro de version de Raspbian.  
`uname -a` (pour moi je garde le numéro #691)

Allez à l'url [http://www.raspberrypi.org/forums/viewtopic.php?p=462982](http://www.raspberrypi.org/forums/viewtopic.php?p=462982) et recherchez le numéro `#691`.  
Pour moi, ça correspond au nom de fichier 8188eu-20140616.tar.gz.

Connect a network cable (with internet access...) to the Raspberry pi for this command.  
`wget https://dl.dropboxusercontent.com/u/80256631/8188eu-20140616.tar.gz`  

You can disconnect your cable now.  
Extract and install the downloaded driver.  
`tar -xvzf 8188eu-20140616.tar.gz`  
`sudo install -p -m 644 8188eu.ko /lib/modules/3.12.22+/kernel/drivers/net/wireless`  

### Plugin activation
You can tap this 2 lines to activate the plugin.  
`sudo depmod -a`  
`sudo modprobe 8188eu`  

## Wifi configuration

### Edit the file /etc/network/interfaces
Edit the network interface to enable the wifi (wlan0)  
`sudo nano /etc/network/interfaces`  

You can find the content of my interface file below.  
`auto lo`  

`iface lo inet loopback`  
`iface eth0 inet dhcp`  

`auto wlan0`  
`iface wlan0 inet dhcp`  
`wpa-conf /etc/wpa.conf`  

### Edit the file /etc/wpa.conf
`sudo nano /etc/wpa.conf`  
You can find the content of my wpa.conf file below.
This configuration is for wifi with WPA key (be careful to case sensitive).  

`network={`   
	`ssid="MY_WIFI_NAME"`  
	`key_mgmt=WPA-PSK`  
	`psk="MY_WPA_KEY"`  
`}`  

## Wifi check
You can now start the wifi.  
`sudo reboot`  
Otherwise you can just enabled wifi with (`sudo ifup wlan0`) and disabled with (`sudo ifdown wlan0`)  

**Check if it works**  
`ping -c 1 www.raspberrypi.org`  

**Warning:**  
* If there is a syntax error in your files, it can appear **/sbin/wpa_supplicant daemon failed to start** when raspbian try to load the network's configuration.  
* If there is a syntax error in your wifi key, you will see **Operation not permitted**.  
* In these to cases you will see **No DHCPOFFERS received.**.  