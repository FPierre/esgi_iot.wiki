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