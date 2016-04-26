# Objets communiquants

> Semaine thématique IAM - Avril 2016

Groupe : Thierry Allard saint albin, Nicolas Journaud, Pierre Flauder

Enseignant : M Richard Urunela

## Lundi 25 Avril 2016

* Cours sur IoT
* Installation de l'environnement de développement
* Premiers tests de codes sur l'Arduino

### Blink

```c
/*
  Blink
  Turns on an LED on for one second, then off for one second, repeatedly.
 
  This example code is in the public domain.
 */
 
// Pin 13 has an LED connected on most Arduino boards.
// give it a name:
int led = 13;

// the setup routine runs once when you press reset:
void setup() {                
  // initialize the digital pin as an output.
  pinMode(led, OUTPUT);     
}

// the loop routine runs over and over again forever:
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}
```

## Mardi 26 Avril 2016

* Installation de 2 Arduino Nano (v2 et v3)
* Installation du driver Virtual Com Port de FTDI : [téléchargement](http://www.ftdichip.com/Drivers/VCP.htm)

Code pour mesurer l'intervale de temps entre 2 instructions dans une boucle :

```c
void setup() {
  Serial.begin(9600);
}

void loop() {
  unsigned long tempsFin;
  unsigned long tempsDepart = micros();

  tempsFin = micros();

  // Affichage de l'intervale de temps
  Serial.println(tempsFin - tempsDepart);
}
```