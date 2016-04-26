# Mardi 26 Avril 2016

* Installation de 2 [Arduinos Nano](https://www.arduino.cc/en/Guide/ArduinoNano) (v2 et v3)
* Installation du driver Virtual Com Port de FTDI :
 * [driver](http://www.ftdichip.com/Drivers/VCP.htm)
 * dans l'IDE Arduino, sélectionner le type de carte dans **Tool** > **Board** > Arduino Nano ATmega328 ou **Tool** > **Board** > Arduino Nano ATmega168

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