# Projet

## Contexte

Objet connecté à utiliser dans une entreprise.

Utilisé dans le cadre du projet annuel de 5ème année IAM.

## Besoin initial

Prévenir les employés de l'entreprise de la disponibilité des salles de réunions et de travail.

Les personnes étant à l'intérieur ou l'extérieur d'une salle doivent pouvoir activer et désactiver un signal (lumineux à priori), afin d'indiquer l'état "ne pas déranger".

> Conséquence : système sans fil.

Les salles ayant plusieurs portes d'accès, le signal lumineux doit être visible sur toutes ces portes.

> Conséquence : système d'affichage dupliqué.

De même, un système de transfert de données par câbles (Ethernet par exemple) n'est pas envisageable pour des raisons d'esthétique.

> Conséquence : système sans fil.

Les prises électriques de l'entreprises n'étant pas forcément disponible ou bien positionnées, le système doit être alimenté par piles ou batterie.

> Conséquence : système autonome sur batterie ou pile.

## Cas d'usage

## Déroulement du projet

### Phase 1 - la désillusion

#### Démarrage

Pour remplir le besoin, il était prévu d'utiliser la technologie Bluetooth. En effet, sa capacité de connexion aux smartphones Android et

En conséquence, nous avons acheté les composants suivants :

* LED 10mm rouge x2
* [DccDuino Uno](https://www.google.fr/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=dccduino%20uno)
* [Shield BLE Mini](http://redbearlab.com/blemini/) de Redbearlab (Bluetooth 4.0)
* Piles 9v x2

#### Constat

Nous avons monté le Shield BLE Mini sur le DccDuino Uno.
Redbearlab fourni des applications Android simples, pour tester la connexion au Shield.

Après des essais de connexion entre Android et le Shield, nous nous sommes rendu compte que le protocole  Bluetooth en lui-même pouvait être complexe.

Nous avons envisagé d'autres pistes : 

* Pour rappel, le Raspberry Pi 3 a une puce Bluetooth intégrée. Il aurait été possible de connecter les Arduinos en Bluetooth au Raspberry Pi 3 et appeler le Raspberry par websocket ou autre

* Seul l'admininstrateur peut modifier l'état de disponibilité de la salle et donc un seul appareil Android.

* Partir sur une autre technologie mais elle ne pourra pas s'intégrer à notre modèle du projet annuel.

## Virage technologique

Nous voulons partir sur du FH pour le signal du raspberry vers les Arduinos. L'un des avantages est de ne pas avoir d'appairage préalable.
Donc nous connecterons l'émetteur FH sur les GPIO du raspberry.

Les parties à faire :

* Client Arduino avec montage LED (Si possible aller jusqu'à la version fonctionnant sur pile avec interrupteur).

* Serveur Rasberry Pi qui doit émettre un ```0``` ou ```1```. Celui ci doit être contrôlable depuis un site internet ou une API.

### Phase 2 - la contre-attaque

#### Démarrage

Nous avons testé la technologie FH avec un émetteur récepteur FH (cf 


```bash

Last login: Wed Apr 27 12:20:43 on ttys003
MacBook-Pro-de-thierry:Downloads thierryallardsaintalbin$ sudo apt-get install bluetooth bluez-utils blueman bluez python-gobject python-gobject-2
Password:
Sorry, try again.
Password:
sudo: 1 incorrect password attempt
MacBook-Pro-de-thierry:Downloads thierryallardsaintalbin$ sudo apt-get install bluetooth bluez-utils blueman bluez python-gobjectMacBook-Pro-de-thierry:Downloads thierryallardsaintalbin$ sudo apt-get install bluetooth bluez-utils blueman bluez python-gobject python-gobject-2
  [Restauré 28 avr. 2016 11:09:50]
Last login: Thu Apr 28 11:03:57 on console
MacBook-Pro-de-thierry:Downloads thierryallardsaintalbin$ ssh pi@169.254.176.212
pi@169.254.176.212's password: 

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Thu Apr 28 10:44:02 2016 from macbook-pro-de-thierry.local
pi@raspberrypi:~ $ ls
bluetooth_tests  Developpement  Downloads  oldconffiles  Public        Templates
Desktop          Documents      Music      Pictures      python_games  Videos
pi@raspberrypi:~ $ cd Developpement/
pi@raspberrypi:~/Developpement $ ls
ble.py     bluetooth.py   bluez.py   btcommon.py   build        __init__.pyc  msbt.py  pybluez           rf           webServer
bluetooth  bluetooth.pyc  bluez.pyc  btcommon.pyc  __init__.py  inquiry.py    osx.py   PyBluez.egg-info  testNico.py  widcomm.py
pi@raspberrypi:~/Developpement $ cd webServer/
pi@raspberrypi:~/Developpement/webServer $ ../rf/433Utils/
Arduino_sketches/ .git/             RPi_utils/        
pi@raspberrypi:~/Developpement/webServer $ ../rf/433Utils/
Arduino_sketches/ .git/             RPi_utils/        
pi@raspberrypi:~/Developpement/webServer $ ../rf/433Utils/RPi_utils/
codesend   RFSniffer  send       
pi@raspberrypi:~/Developpement/webServer $ ../rf/433Utils/RPi_utils/
-bash: ../rf/433Utils/RPi_utils/: Is a directory
pi@raspberrypi:~/Developpement/webServer $ cd ../rf/433Utils/RPi_utils/
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ ls
codesend      codesend.o  RCSwitch.cpp  RCSwitch.o  RFSniffer      RFSniffer.o  send.cpp
codesend.cpp  Makefile    RCSwitch.h    README.md   RFSniffer.cpp  send         send.o
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ pwd
/home/pi/Developpement/rf/433Utils/RPi_utils
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ "/home/pi/Developpement/rf/433Utils/RPi_utils/codesend 1
> ^C
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ /home/pi/Developpement/rf/433Utils/RPi_utils/codesend 1
wiringPiSetup: Must be root. (Did you forget sudo?)
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo /home/pi/Developpement/rf/433Utils/RPi_utils/codesend 1
sending code[1]
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo /home/pi/Developpement/rf/433Utils/RPi_utils/codesend 2
sending code[2]
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ /home/pi/Developpement/rf/433Utils/RPi_utils/codesend 1
wiringPiSetup: Must be root. (Did you forget sudo?)
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ less /etc/sh
shadow   shadow-  shells   
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ less /etc/sh
shadow   shadow-  shells   
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ less /etc/sh
shadow   shadow-  shells   
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ less /etc/sh
shadow   shadow-  shells   
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ less /etc/shadow
/etc/shadow: Permission denied
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo less /etc/shadow
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ nano /etc/
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ nano /etc/shadow
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo nano /etc/shadow
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo su nobody
This account is currently not available.
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo nano /etc/shadow
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo chsh -s /bin/bash nobody
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo su nobody
nobody@raspberrypi:/home/pi/Developpement/rf/433Utils/RPi_utils$ ^C
nobody@raspberrypi:/home/pi/Developpement/rf/433Utils/RPi_utils$ exit
exit
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo passwd root
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo passwd nobody
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ whoami
pi
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ whichgrp
-bash: whichgrp: command not found
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ whi
which     while     whiptail  
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ whi
which     while     whiptail  
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ whi
which     while     whiptail  
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ whi
which     while     whiptail  
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ who
who     whoami  
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ who
who     whoami  
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ who
pi       tty1         2016-04-27 17:28
pi       :0           2016-04-27 17:28 (:0)
pi       pts/0        2016-04-27 17:33 (macbook-pro-de-thierry.local)
pi       pts/1        2016-04-28 10:44 (macbook-pro-de-thierry.local)
pi       pts/2        2016-04-28 10:54 (macbook-pro-de-thierry.local)
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ sudo adduser nobody sudo
Adding user `nobody' to group `sudo' ...
Adding user nobody to group sudo
Done.
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ su nobody
Password: 
nobody@raspberrypi:/home/pi/Developpement/rf/433Utils/RPi_utils$ exit
exit
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ su
Password: 
root@raspberrypi:/home/pi/Developpement/rf/433Utils/RPi_utils# exit
exit
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ reboot
==== AUTHENTICATING FOR org.freedesktop.login1.reboot ===
Authentication is required for rebooting the system.
Multiple identities can be used for authentication:
 1.  ,,, (pi)
 2.  root
Choose identity to authenticate as (1-2): sudo reboot
Invalid response `sudo reboot'.
==== AUTHENTICATION CANCELED ===
Failed to execute operation: Access denied
Must be root.
pi@raspberrypi:~/Developpement/rf/433Utils/RPi_utils $ Connection to 169.254.176.212 closed by remote host.
Connection to 169.254.176.212 closed.
MacBook-Pro-de-thierry:Downloads thierryallardsaintalbin$ ssh pi@169.254.176.212
pi@169.254.176.212's password: 

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Thu Apr 28 11:46:32 2016 from macbook-pro-de-thierry.local
pi@raspberrypi:~ $ ls
bluetooth_tests  Developpement  Downloads  oldconffiles  Public        Templates
Desktop          Documents      Music      Pictures      python_games  Videos
pi@raspberrypi:~ $ less /etc/sudoers
/etc/sudoers: Permission denied
pi@raspberrypi:~ $ sudo less /etc/sudoers
pi@raspberrypi:~ $ sudo nano /etc/sudoers
pi@raspberrypi:~ $ sudo rebootConnection to 169.254.176.212 closed by remote host.
Connection to 169.254.176.212 closed.
MacBook-Pro-de-thierry:Downloads thierryallardsaintalbin$ ssh pi@169.254.176.212
pi@169.254.176.212's password: 

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Thu Apr 28 11:57:16 2016 from macbook-pro-de-thierry.local
pi@raspberrypi:~ $ ls
bluetooth_tests  Developpement  Downloads  oldconffiles  Public        Templates
Desktop          Documents      Music      Pictures      python_games  Videos
pi@raspberrypi:~ $ sudo less /etc/sudoers

Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

# Host alias specification

# User alias specification

# Cmnd alias specification

# User privilege specification
root    ALL=(ALL:ALL) ALL

# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL

# See sudoers(5) for more information on "#include" directives:

#includedir /etc/sudoers.d

pi ALL=(ALL) NOPASSWD: ALL
nobody ALL=(ALL) NOPASSWD:/home/pi/Developpement/rf/433Utils/RPi_utils/codesend 
(END)
```