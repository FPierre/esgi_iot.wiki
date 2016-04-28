# Projet

Achat des composants suivants :

* LED 10mm rouge x2
* Arduino
* Shield "BLE MIini" de Redbearlab (Bluetooth 4.0)
* Piles 9v

## Réflexion
Après des essais nous nous sommes rendu compte que le Bluetooth pouvais être un problème si il doit être piloté par un téléphone Android.
Nous devons envisager plusieurs pistes : 
 - Connecter les arduino en bluetooth au Raspberry Pi 3 en BLE et appeler le Raspberry par websocket ou autre
 - Seulement l'admin peut modifier l'état de la salle et donc un seul appareil Android.
 - Partir sur une autre technologie mais elle ne pourra pas s'intégrer à notre modèle du projet annuel.

## Virage technologique
Le Bluetooth fut difficile à prendre en main, et au final peut adapté à nos besoins.

Nous voulons partir sur du FH pour le signal du raspberry vers les Arduinos. L'un des avantages est de ne pas avoir d'appairage préalable.
Donc nous connecterons l'émetteur FH sur les GPIO du raspberry.
Les parties à faire :
- Client Arduino avec montage LED (Si possible aller jusqu'à la version fonctionnant sur pile avec interrupteur).
- Serveur Rasberry Pi qui doit émettre un ```0``` ou ```1```. Celui ci doit être contrôlable depuis un site internet ou une API.