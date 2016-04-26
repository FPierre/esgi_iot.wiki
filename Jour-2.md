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