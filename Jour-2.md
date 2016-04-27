# Mardi 26 Avril 2016

* Installation de 2 [Arduinos Nano](https://www.arduino.cc/en/Guide/ArduinoNano) (v2 et v3)
* Installation du driver Virtual Com Port de FTDI :
 * [driver](http://www.ftdichip.com/Drivers/VCP.htm)
 * dans l'IDE Arduino, sélectionner le type de carte dans **Tool** > **Board** > Arduino Nano ATmega328 ou **Tool** > **Board** > Arduino Nano ATmega168

## Mesure de l'intervalle de temps entre 2 instructions dans une boucle

```c
void setup() {
  Serial.begin(9600);
}

void loop() {
  unsigned long tempsFin;
  unsigned long tempsDepart = micros();

  tempsFin = micros();

  // Affichage de l'intervalle de temps
  Serial.println(tempsFin - tempsDepart);
}
```

## Blink avec une LED

![Montage Blink](http://image.noelshack.com/fichiers/2016/17/1461743928-p-20160426-120502.jpg)

```c
int led = 9;

void setup() {                
  pinMode(led, OUTPUT);     
}

void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}
```

## TP W1-6 - Led 7 segments

### Affichage des chiffres

Schéma et montage :

 ![Schéma du montage](http://image.noelshack.com/fichiers/2016/17/1461687919-plan-montage.jpg)

![Montage](http://image.noelshack.com/fichiers/2016/17/1461688024-img-20160426-162752.jpg)

Code :

```c
int ledCentrale = 2;
int ledHG = 3;
int ledH = 4;
int ledHD = 5;
int ledPoint = 6;
int ledB = 7;
int ledBD = 8;
int ledBG = 9;
int inputByte;

void setup() {
 Serial.begin(9600);
}

void loop() {
  if (Serial.available() > 0) {
                // read the incoming byte:
                inputByte = Serial.read();

                // say what you got:
                Serial.println(inputByte, DEC);
                    digitalWrite(ledCentrale, LOW);
      digitalWrite(ledHG, LOW);
      digitalWrite(ledH, LOW);
      digitalWrite(ledHD, LOW);
      digitalWrite(ledPoint, LOW);
      digitalWrite(ledBG, LOW);
      digitalWrite(ledBD, LOW);
      digitalWrite(ledB, LOW);
        }
        switch (inputByte) {
    case '0':
      
       digitalWrite(ledHG, HIGH);
       digitalWrite(ledBG, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledHD, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
    case '1':
       digitalWrite(ledHD, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
    case '2':
       digitalWrite(ledHD, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledBG, HIGH);
      break;
          case '3':
           digitalWrite(ledHD, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
          case '4':
           digitalWrite(ledHD, HIGH);
       digitalWrite(ledHG, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
          case '5':
           digitalWrite(ledHG, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
          case '6':
           digitalWrite(ledHG, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledBG, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
          case '7':
       digitalWrite(ledHD, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
          case '8':
          digitalWrite(ledHG, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledHD, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledBD, HIGH);
       digitalWrite(ledBG, HIGH);
      break;
          case '9':
          digitalWrite(ledHG, HIGH);
       digitalWrite(ledH, HIGH);
       digitalWrite(ledHD, HIGH);
       digitalWrite(ledCentrale, HIGH);
       digitalWrite(ledB, HIGH);
       digitalWrite(ledBD, HIGH);
      break;
    default:
      digitalWrite(ledCentrale, LOW);
      digitalWrite(ledHG, LOW);
      digitalWrite(ledH, LOW);
      digitalWrite(ledHD, LOW);
      digitalWrite(ledPoint, LOW);
      digitalWrite(ledBG, LOW);
      digitalWrite(ledBD, LOW);
      digitalWrite(ledB, LOW);
    break;
  }
}
```

## TP W1-4 - Processing

Utilisation de code Java pour l'Arduino

```java
import processing.serial.*;
import cc.arduino.*;
Arduino arduino;
int ledPin = 13;

void setup() {
   arduino = new Arduino(this, Arduino.list()[1], 57600);
   arduino.pinMode(13, Arduino.OUTPUT);
   println(Arduino.list());
}

void draw() {
  arduino.digitalWrite(ledPin, Arduino.HIGH);
  delay(1000);
  arduino.digitalWrite(ledPin, Arduino.LOW);
  delay(1000);
}
```