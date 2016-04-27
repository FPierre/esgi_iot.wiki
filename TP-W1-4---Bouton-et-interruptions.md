# TP W1-4 - Bouton et interruptions

## Montage

TODO Photos

## Code pour contrôle de la LED par interruption, déclenchée par un bouton :

```c
int pin = 13;
volatile int state = LOW; // Déclaration d'une variable volatile

void setup() {
  Serial.begin(9600);
  
  pinMode(pin, OUTPUT);
  attachInterrupt(0, blink, CHANGE); // Attache l'interruption externe n°0 (pin 2) à la fonction blink 
}

void loop() {
  digitalWrite(pin, state); // LED reflète l'état de la variable 
}

// Fonction appelée par l'interruption externe n°0
void blink() {
  Serial.println("blink");
  state = !state;
}
```