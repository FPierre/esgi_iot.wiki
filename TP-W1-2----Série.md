# TP W1-2 -  Série

Le but de ce TP est de récupérer des informations via le port série en utilisant un script python.

## Code

Programme python pour la récupération des données sur une machine.

```python
#!/usr/bin/python

from serial import Serial
import time
# Bibliothéque pour la fonction sleep
serial_port = Serial(port='/dev/tty.wchusbserial1420',baudrate=9600)
#ouverture du port lié au arduino

# IDE doit être fermé pour que le port soit fermé
try:
	while True :
		# Lecture de l'entrée sur le port
		line=serial_port.readline()	
		# Vérification de la donnée. Si celle-ci est nul, on affiche rien
		if line is not None:
			print(line);
		# Vide le buffer au niveau du port
		serial_port.flush();

except KeyboardInterrupt:
	pass
	serial_port.close()
	# Fermeture du port en cas de ctrl +c
```

Programme Arduino pour la transmission du temps depuis l'allumage de l'Arduino.

```c
unsigned long tempsDepart;

void setup() {
  // Initialisation de la fréquence de transmission des symboles
  Serial.begin(9600);
  // Récupération du nombre de milliseconde au setup
  tempsDepart = millis();

  // Tant que le port série n'est pas disponible
  // Dans le cadre de l'atelier, la boucle n'a jamais été parcourue.
  while (!Serial) {
    Serial.println(" ok init finish");
  }
}

void loop() {
      Serial.print(" $$> ");
      Serial.print(tempsDepart);
      Serial.print("\n");
      delay(500);
  tempsDepart = millis();
}
```

## Problèmes rencontrés

* Installation de pip et de pyserial sous mac : [Tutoriel](https://pip.pypa.io/en/stable/installing/) 
* Fermeture du port après un signal SIGINT : [lien](http://stackoverflow.com/questions/13180941/how-to-kill-a-while-loop-with-a-keystroke )