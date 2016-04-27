# TP W1-6 - Led 7 segments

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