# Wifi configuration
**Requirements**
A Raspberry pi with Raspbian installed

Go to http://elinux.org/RPi_USB_Wi-Fi_Adapters for a list of wifi adapter supported

## install the wifi specific driver
`uname -a (for me I keep 22+ #691)`
Go to http://www.raspberrypi.org/forums/viewtopic.php?p=462982 and search "#691"
It correspond to the file name "8188eu-20140616.tar.gz" (for me...)

- Connect a network cable to the Raspberry pi for this command
`wget https://dl.dropboxusercontent.com/u/80256631/8188eu-20140616.tar.gz`

- You can disconnect 
`tar -xvzf 8188eu-20140616.tar.gz`
`sudo install -p -m 644 8188eu.ko /lib/modules/3.12.22+/kernel/drivers/net/wireless`

### Plugin activation
`sudo depmod -a`
`sudo modprobe 8188eu`

## wifi configuration

### File /etc/network/interfaces
- Edit the network interface to enable wifi (wlan0) dhcp
sudo nano /etc/network/interfaces 
- copy the content of my file below, without the "---" !!
---------------------------------
`auto lo`

`iface lo inet loopback`
`iface eth0 inet dhcp`

`auto wlan0`
`iface wlan0 inet dhcp`
`wpa-conf /etc/wpa.conf`
----------------------------------

### File /etc/wpa.conf
sudo nano /etc/wpa.conf
- copy the content of my file below, without the "---" !!
- this configuration is for wifi with WPA key (be careful to case sensitive)
----------------------------------
`network={`
	`ssid="MY_WIFI_NAME"`
	`key_mgmt=WPA-PSK`
	`psk="MY_WPA_KEY"`
`}`
----------------------------------

## wifi check
- Start the wifi
`sudo reboot`
- Otherwise you can just enabled wifi with `sudo ifup wlan0` and disabled with `sudo ifdown wlan0`

- check if it works
`ping -c 1 www.raspberrypi.org`


- Warning: 
- if there is a syntax error in your files, it can appear
  "/sbin/wpa_supplicant daemon failed to start" when raspbian 
  try to load the network's configuration.
- if there is a syntax error in your wifi key, you will see
   "Operation not permitted" 
- In these to case you will see "No DHCPOFFERS received."