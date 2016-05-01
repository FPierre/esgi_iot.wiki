# Projet

## Contexte

Création d'un objet connecté à utiliser dans une entreprise.

Les travaux effectués en cours seront utilisés dans le cadre du projet annuel de 5ème année IAM.

## Besoin initial

* Prévenir les employés de l'entreprise de la disponibilité des salles de réunion.

> Conséquence : émission d'un signal lumineux.

* Les personnes étant à l'intérieur ou l'extérieur d'une salle de réunion doivent pouvoir activer/désactiver le signal afin d'indiquer l'état "ne pas déranger". Selon l'agencement définitif du système, les employés n'auront pas forcément un visuel du signal, depuis l'intérieur d'une salle de réunion.

> Conséquence : système sans fil

* Les salles de réunion ayant plusieurs portes d'accès, le signal lumineux doit être perceptible sur toutes ces portes.

> Conséquence : système lumineux dupliqué.

* Un système de modification du signal lumineux par câble (Ethernet par exemple) n'est pas envisageable pour des raisons d'esthétique.

> Conséquence : système sans fil.

* Les prises électriques de l'entreprise n'étant pas forcément disponibles ou bien positionnées, le système doit être alimenté par pile ou batterie.

> Conséquence : système autonome sur pile.

## Cas d'usage

Indépendamment de l'endroit où se trouve un employé, il pourra activer/désactiver le signal lumineux indiquant que la salle de réunion est disponible ou non.

## Description technique

* Client Arduino avec montage LED (Si possible aller jusqu'à la version fonctionnant sur pile avec interrupteur).

* Serveur Rasberry Pi qui doit émettre un ```0``` ou ```1```. Celui ci doit être contrôlable depuis un site internet ou une API.

## Déroulement du projet

### Phase 1 - la désillusion

#### Démarrage

Pour remplir le besoin, il était prévu d'utiliser la technologie Bluetooth.

Nous avons donc acheté les composants suivants :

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

### Phase 2 - la contre-attaque

#### Démarrage

Nous avons testé la technologie FH avec un émetteur récepteur RF (cf 

Nous voulons partir sur du FH pour le signal du raspberry vers les Arduinos. L'un des avantages est de ne pas avoir d'appairage préalable.
Donc nous connecterons l'émetteur FH sur les GPIO du raspberry.

fichier /etc/sudoers

```bash
$ sudo less /etc/sudoers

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

Logs serveur

```bash
Serveur actif sur le port : 8888
10.33.1.41 - - [28/Apr/2016 11:57:42] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:57:47] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:57:47] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:57:50] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:57:52] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:58:15] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:58:15] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:58:19] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 11:58:19] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 12:00:57] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 12:00:58] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 12:01:00] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.1.41 - - [28/Apr/2016 12:01:01] "GET /led.py?mode=2 HTTP/1.1" 200 -
10.33.2.64 - - [28/Apr/2016 12:02:31] "GET /led.py?mode=1 HTTP/1.1" 200 -
10.33.2.64 - - [28/Apr/2016 12:02:32] code 404, message No such CGI script ('//favicon.ico')
10.33.2.64 - - [28/Apr/2016 12:02:32] "GET /favicon.ico HTTP/1.1" 404 -
10.33.2.178 - - [28/Apr/2016 12:02:36] "GET /index.py HTTP/1.1" 200 -
10.33.2.178 - - [28/Apr/2016 12:02:36] code 404, message No such CGI script ('//favicon.ico')
10.33.2.178 - - [28/Apr/2016 12:02:36] "GET /favicon.ico HTTP/1.1" 404 -
10.33.2.178 - - [28/Apr/2016 12:02:44] "GET /led.py?mode=2 HTTP/1.1" 200 -
```

Serveur web python

```python

#!/usr/bin/python

import BaseHTTPServer
import CGIHTTPServer

PORT = 8888
server_address = ("", PORT)

server = BaseHTTPServer.HTTPServer
handler = CGIHTTPServer.CGIHTTPRequestHandler
handler.cgi_directories = ["/"]
print "Serveur actif sur le port :", PORT

httpd = server(server_address, handler)
httpd.serve_forever()
```

Fichier de contrôle de la LED

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*

import cgi
import subprocess

form = cgi.FieldStorage()
print("Content-type: text/html; charset=utf-8\n")
print(form.getvalue("mode"))
mode = form.getvalue("mode")
cmd = "sudo /home/pi/Developpement/rf/433Utils/RPi_utils/codesend "+mode
subprocess.call([cmd],shell=True)

html = """<!DOCTYPE html>
<head>
    <title>Mon programme</title>
</head>
<body>
 
</body>
</html>
"""

print(html)
```

Si l'utilisateur `nobody` n'est pas disponible, on le défini par password

```bash
$ passwd nobody
```

Détecter la présence de mouvements

```python
import RPi.GPIO as GPIO
import time
import subprocess
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD)
GPIO.setup(11, GPIO.IN) # Read output from PIR motion sensor
cmd = "sudo /home/pi/Developpement/rf/433Utils/RPi_utils/codesend " # cmd execute to set the led on
mode = 2    #2 led is off
            #1 led is on
while True:
        i=GPIO.input(11)
        if i==0:                 #When output from motion sensor is LOW
                print "No intruders",i
                mode = 2
        elif i==1:               #When output from motion sensor is HIGH
                print "Intruder detected",i
                mode =1
        subprocess.call([cmd + str(mode)],shell=True)
        time.sleep(0.1)
```

Partie Arduino

Montage prototype

![](http://image.noelshack.com/fichiers/2016/17/1461849273-schemamontagearduinorfled.png)
![](http://image.noelshack.com/fichiers/2016/17/1461849341-schemaarduinorfled.png)

Code

```c
/*
  RF_Sniffer
  
  Hacked from https://github.com/sui77/rc-switch
  
  by @justy to provide a handy RF code sniffer
*/

#include <RCSwitch.h>
RCSwitch mySwitch = RCSwitch();
#define led 9 
void setup() {
  pinMode(led, OUTPUT);
  digitalWrite(led, HIGH);
  Serial.begin(9600);
  mySwitch.enableReceive(0);  // Receiver on interrupt 0 => that is pin #2 for UNO and #3 for pro micro
  
  digitalWrite(led, HIGH);
  delay(500);
  digitalWrite(led, LOW);
  delay(500);  
  digitalWrite(led, HIGH);
  delay(500);
  digitalWrite(led, LOW);
  delay(500);
  digitalWrite(led, HIGH);
  delay(500);
  digitalWrite(led, LOW); 
  delay(500);
  Serial.println("En attente de réception");
}

void loop() {
  
  if (mySwitch.available()) {
    
    int value = mySwitch.getReceivedValue();
    
    if (value == 0) {
      Serial.print("Unknown encoding");
    } else {
      Serial.print("Received ");
      Serial.print( mySwitch.getReceivedValue() );
      Serial.print(" / ");
      Serial.print( mySwitch.getReceivedBitlength() );
      Serial.print("bit ");
      Serial.print("Protocol: ");
      Serial.println( mySwitch.getReceivedProtocol() );
      if(mySwitch.getReceivedValue() == 1) { 
        Serial.println("value 1");
        digitalWrite(led, HIGH);
      } else if (mySwitch.getReceivedValue() == 2) {
        digitalWrite(led, LOW);
        Serial.println("value 2");
      }
    }
    delay(500);
    mySwitch.resetAvailable(); 
  }
}
```

Montage final : 
![](http://image.noelshack.com/fichiers/2016/17/1462121160-img-20160429-141150.jpg)
Recto : 
![](http://image.noelshack.com/fichiers/2016/17/1462121533-img-20160429-130711.jpg)
Verso : 
![](http://image.noelshack.com/fichiers/2016/17/1462121605-img-20160429-130720.jpg)
