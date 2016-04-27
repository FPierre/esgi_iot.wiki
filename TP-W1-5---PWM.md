# TP W1-5 - PWM

Le but de ce TP est de piloter l'intensité d'une LED en analogique.

## Réalisation

Avec un montage de LED classique mais connecté à l'Arduino sur une broche analogique (Sur notre nano la 9) nous pouvons envoyer la valeur de l'intensité [Compris entre 0 et 255] et la faire varier.

![](http://image.noelshack.com/fichiers/2016/17/1461748491-img-20160426-145710.jpg)

## Code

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

## Problèmes rencontrés 

Aucun problème.