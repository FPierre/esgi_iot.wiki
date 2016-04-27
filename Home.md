# Objets communiquants

## Semaine thématique IAM - Avril 2016

*Groupe* : Thierry Allard saint albin, Nicolas Journaud, Pierre Flauder

*Enseignant* : M Richard Urunela

## Compte-rendu d'activités

* [Projet](https://github.com/FPierre/esgi_iot/wiki/Projet)
* [Série](https://github.com/FPierre/esgi_iot/wiki/TP-W1-2----S%C3%A9rie)
* [Processing](https://github.com/FPierre/esgi_iot/wiki/TP-W1-3---Processing)
* [Bouton](https://github.com/FPierre/esgi_iot/wiki/TP-W1-4---Bouton)
* [PWM](https://github.com/FPierre/esgi_iot/wiki/TP-W1-5---PWM)
* [Segment](https://github.com/FPierre/esgi_iot/wiki/TP-W1-6---segment)

### Lundi 25 Avril 2016

* Cours sur IoT
* Installation de l'environnement de développement
* Premiers tests de codes sur l'Arduino

#### Blink

```c 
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