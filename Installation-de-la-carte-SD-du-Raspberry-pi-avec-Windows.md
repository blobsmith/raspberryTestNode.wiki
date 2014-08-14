**Pré-requis:**  
* Un PC avec Windows installé.
* Un accès internet.
* Un Raspberry pi.
* Une carte SD.

## Ecrire la Card SD
* Vérifiez la liste des cartes SD compatible avec le Raspberry pi ([http://elinux.org/RPi_SD_cards](http://elinux.org/RPi_SD_cards))
* Téléchargez Raspbian ([http://www.raspberrypi.org/downloads/](http://www.raspberrypi.org/downloads/))
* Téléchargez Win32DiskImager ([http://sourceforge.net/projects/win32diskimager/](http://sourceforge.net/projects/win32diskimager/))
* Décompressez l'archive du fichier image Raspbian  
* Installez DiskImager comme administrateur
* Démarrez DiskImager comme administrateur
* Ouvrir le fichier image Raspbian avec DiskImager
* Choisir le lecteur de la carte SD pour écrire l'image Raspbian  
* Cliquez sur write (`Write successfull`, l'opération c'est effectué avec succès!!)

## Configurer Raspbian
Mettre la carte SD dans le Raspberry pi et démarrez-le    
* Appuyez sur `Enter` à la ligne `Expand Filesytem`
* Changez `Internationalisation Options` pour sélectionner la langue du système et le type de clavier
* Quittez et redémarrez le Raspberry pi  
* Loguez-vous après le redémarrage (username: **pi**, password: **raspberry**)