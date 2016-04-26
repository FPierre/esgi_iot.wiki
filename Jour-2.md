# Mardi 26 Avril 2016

* Installation de 2 [Arduinos Nano](https://www.arduino.cc/en/Guide/ArduinoNano) (v2 et v3)
* Installation du driver Virtual Com Port de FTDI pour Mac : [téléchargement](http://www.ftdichip.com/Drivers/VCP.htm) et [tuto pour Mac](https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers/mac). Visiblement sous Linux, il n'y a pas besoin de cette manipulation.

Mesure de l'intervalle de temps entre 2 instructions dans une boucle :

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