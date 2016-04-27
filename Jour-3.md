# Mercredi 27 Avril 2016

## Ateliers
 - Led à segments avec 74HC595
 - PWM


### Led à segments avec 74HC585

- Led à segments
![led-segments](http://www.electroschematics.com/wp-content/uploads/2014/01/7-segment-led-display.png)

- 74HC585

![](https://hackster.imgix.net/uploads/image/file/45030/FindNotchPin1.png?w=680&h=510&fit=max)
![](http://4.bp.blogspot.com/-IdtcSiw44XQ/TgRV7FGza4I/AAAAAAAABBg/8LSpfgd8Hx8/s1600/74HC595+Pin+Config.png)

#### Montage
![](http://image.noelshack.com/fichiers/2016/17/1461747791-img-20160427-102526.jpg)

#### Code 
```c
int SER_Pin = 8;
int RCLK_Pin = 9;
int SRCLK_Pin = 10;
#define number_of_74hc595s 1

#define numOfRegisterPins number_of_74hc595s * 8
boolean registers[numOfRegisterPins];

void setup() {
  pinMode(SER_Pin, OUTPUT);
  pinMode(RCLK_Pin, OUTPUT);
  pinMode(SRCLK_Pin, OUTPUT);
  clearRegisters();
  writeRegisters();

}
void clearRegisters() {
  for(int i = numOfRegisterPins - 1; i >= 0; i--){
    registers[i] = LOW;
  }
}

void writeRegisters() {
  digitalWrite(RCLK_Pin, LOW);
    for(int i = numOfRegisterPins - 1; i >= 0; i--){
      digitalWrite(SRCLK_Pin, LOW);
      int val = registers[i];
      digitalWrite(SER_Pin, val);
      digitalWrite(SRCLK_Pin, HIGH);
    }
  digitalWrite(RCLK_Pin, HIGH);
}

void setRegisterPin(int index, int value){
  registers[index] = value;
}

void loop() {
  // put your main code here, to run repeatedly:
  setRegisterPin(2, HIGH);
  setRegisterPin(3, HIGH);
  setRegisterPin(4, LOW);
  setRegisterPin(5, HIGH);
  setRegisterPin(7, HIGH);
  writeRegisters();
}
```

#### Problèmes rencontrés 
   ![](http://www.pngfactory.net/_png/_thumb/15336-DjpOner-TetedemortSkull.png) - Faire attention au sens du montage de la 74HC585.

Une fois le bon sens rétabli aucun problème de fonctionnement avec un effet de leds qui s'allument successivement.

Le TP sur les segments est terminé.

### PWM
 Le but de ce TP est de piloter l'intensité d'une LED en analogique.

#### Réalisation

  Avec un montage de LED classique mais connecté à l'Arduino sur une broche analogique (Sur notre nano la 9) nous pouvons envoyer la valeur de l'intensité [Compris entre 0 et 255] et la faire varier.

![](http://image.noelshack.com/fichiers/2016/17/1461748491-img-20160426-145710.jpg)

#### Code 
```c
int brightness = 128;
int fadeAmount = 35;
int led = 9; 
void setup() {
  // put your setup code here, to run once:
  
  pinMode(led, OUTPUT);

}

void loop() {
  // put your main code here, to run repeatedly:
  analogWrite(led, brightness);
  brightness = brightness + fadeAmount;
  if(brightness == 0 || brightness == 255) {
    fadeAmount = --fadeAmount;
  }

  delay(500);
  
}
```

#### Problèmes rencontrés 

Aucun problème

## TP W1-4 - Bouton et interruptions

Montage

TODO Photos

Code pour contrôle de la LED par interruption, déclenchée par un bouton :

```c
int pin = 13;
volatile int state = LOW; // Déclaration d'une variable volatile

void setup() {
  Serial.begin(9600);
  
  pinMode(pin, OUTPUT);
  attachInterrupt(0, blink, CHANGE); // Attache l'interruption externe n°0 (pin 2) à la fonction blink 
}

void loop() {
  digitalWrite(pin, state); // LED reflète l'état de la variable 
}

// Fonction appelée par l'interruption externe n°0
void blink() {
  Serial.println("blink");
  state = !state;
}
``` 

## TP W1-1 - port série et tick

Le but de ce TP et de récupérer des informations via le port série en utilisant un script python

code python pour la récupération des données sur une machine
```python
#!/usr/bin/python
from serial import Serial
import time
#bibliothéque pour la fonction sleep
serial_port = Serial(port='/dev/tty.wchusbserial1420',baudrate=9600)
#ouverture du port lié au arduino
#l'IDE doit être fermé pour que le port soit fermé
try:
	while True :
		#lecture de l'entrée sur le port
		line=serial_port.readline()	
		#verification de la donnée. si celle ci est nul, on affiche rien
		if line is not None:
			print(line);
		#vide du buffer au niveau du port
		serial_port.flush();

except KeyboardInterrupt:
	pass
	serial_port.close()
	#Fermeture du port en cas de ctrl +c

```


Code c Arduino pour la transmission du  temps depuis l'allumage de l'Arduino
```c
// the setup function runs once when you press reset or power the board 
unsigned long tempsDepart;
void setup() {
  //initialisation de la fréquence de transmission des symboles
  Serial.begin(9600);
  //récupération du nombre de milliseconde au setup
  tempsDepart = millis();
  //tant que le port série n'est pas disponible
  //Dans le cadre de l'atelier, la boucle n'a jamais été parcourue.
  while(!Serial){
    Serial.println(" ok init finish");
  }
}

// the loop function runs over and over again forever
void loop() {
      Serial.print(" $$> ");
      Serial.print(tempsDepart);
      Serial.print("\n");
      delay(500);
  tempsDepart = millis();
}
```


#### Problèmes rencontrés 
* Installation de pip et de pyserial sous mac : https://pip.pypa.io/en/stable/installing/
    
* Fermeture du port après un signal SIGINT : http://stackoverflow.com/questions/13180941/how-to-kill-a-while-loop-with-a-keystroke 
    

