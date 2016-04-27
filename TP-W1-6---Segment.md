# TP W1-6 - Segment

## Affichage des chiffres

### Schéma et montage

![Schéma du montage](http://image.noelshack.com/fichiers/2016/17/1461687919-plan-montage.jpg)

![Montage](http://image.noelshack.com/fichiers/2016/17/1461688024-img-20160426-162752.jpg)

### Code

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

## Led à segments avec 74HC585

- Led à segments

![led-segments](http://www.electroschematics.com/wp-content/uploads/2014/01/7-segment-led-display.png)

- 74HC585

![](https://hackster.imgix.net/uploads/image/file/45030/FindNotchPin1.png?w=680&h=510&fit=max)
![](http://4.bp.blogspot.com/-IdtcSiw44XQ/TgRV7FGza4I/AAAAAAAABBg/8LSpfgd8Hx8/s1600/74HC595+Pin+Config.png)

### Montage

![](http://image.noelshack.com/fichiers/2016/17/1461747791-img-20160427-102526.jpg)

### Code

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

### Problèmes rencontrés

![](http://www.pngfactory.net/_png/_thumb/15336-DjpOner-TetedemortSkull.png)

* Faire attention au sens du montage de la 74HC585.
* Une fois le bon sens rétabli aucun problème de fonctionnement avec un effet de leds qui s'allument successivement.