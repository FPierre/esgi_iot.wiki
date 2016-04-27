# TP W1-4 - Processing

Utilisation de code Java pour l'Arduino

## Code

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