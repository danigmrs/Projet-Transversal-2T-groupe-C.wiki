## Schéma électronique

### Montage électronique du jeu Simon

<p align="center">
  <img width="674" height="409" alt="Schéma électronique" src="https://github.com/user-attachments/assets/6d40806a-d60d-4d5c-9a26-bd451355ad5c" />
</p>

---

## Explication du schéma électronique

Ce schéma électronique représente le montage matériel utilisé pour notre jeu de type **Simon** basé sur un **Raspberry Pi Pico W**.

Le système est composé :

- de **4 LEDs** ;
- de **4 boutons poussoirs** ;
- d’un **Raspberry Pi Pico W** ;
- de résistances de protection ;
- d’une breadboard de prototypage.

---

## Raspberry Pi Pico W

Le Raspberry Pi Pico W constitue l’élément central du montage.

Il assure :

- la lecture des entrées utilisateur ;
- le contrôle des LEDs ;
- la logique du jeu Simon ;
- la communication réseau via **WiFi** et **MQTT**.

Le Pico W est connecté à l’infrastructure IoT grâce à son module WiFi intégré.

---

## Boutons poussoirs

Les quatre boutons poussoirs sont connectés aux entrées GPIO du Pico W.

Chaque bouton correspond à une couleur du jeu Simon et permet au joueur de reproduire la séquence affichée.

Lorsqu’un bouton est pressé :

1. un signal logique est envoyé au microcontrôleur ;
2. le Pico W détecte l’entrée ;
3. l’action est analysée dans la logique du jeu.

Les boutons sont utilisés comme **entrées numériques**.

---

## LEDs

Les quatre LEDs représentent les sorties lumineuses du système.

Chaque LED correspond à une couleur spécifique du jeu Simon.

Le Raspberry Pi Pico W active ou désactive les LEDs afin :

- d’afficher les séquences lumineuses ;
- d’indiquer les actions du joueur ;
- de fournir un retour visuel pendant la partie.

---

## Résistances de protection

Chaque LED est reliée à une résistance de limitation de courant.

L’utilisation de résistances constitue une bonne pratique essentielle en électronique car elle permet :

- de limiter l’intensité traversant les LEDs ;
- de protéger les GPIO du Pico W ;
- d’assurer la stabilité du montage.

Sans ces résistances, les LEDs ou le microcontrôleur pourraient être endommagés.

---

## Breadboard et prototypage

Le montage est réalisé sur une breadboard afin de faciliter :

- le prototypage rapide ;
- les tests ;
- les modifications de câblage ;
- le débogage du système.

Cette solution est particulièrement adaptée au développement d’un prototype IoT.

---

## Communication IoT

Le Raspberry Pi Pico W communique avec l’infrastructure réseau via WiFi.

Grâce au protocole MQTT, il peut :

- envoyer les informations du jeu ;
- publier l’état de la partie ;
- recevoir des commandes ;
- interagir avec l’application web.

Cette architecture permet une communication temps réel entre la partie matérielle et l’application.

---

## Choix du Raspberry Pi Pico W

Le choix du Raspberry Pi Pico W est particulièrement adapté à ce projet grâce à plusieurs avantages :

- module WiFi intégré ;
- compatibilité avec MicroPython ;
- simplicité d’utilisation ;
- faible consommation électrique ;
- nombre suffisant de GPIO ;
- bonne intégration avec MQTT.

---

## Fonctionnement global du système

Ce schéma permet au système de gérer l’intégralité des interactions physiques du jeu :

- affichage des séquences via les LEDs ;
- lecture des actions du joueur via les boutons ;
- traitement de la logique du jeu ;
- communication avec l’infrastructure MQTT ;
- interaction avec l’application web.

---

## Conclusion

L’ensemble constitue l’interface matérielle principale de notre projet IoT Simon et permet d’assurer l’interaction entre le joueur, le Raspberry Pi Pico W et l’infrastructure réseau.