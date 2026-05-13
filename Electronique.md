# Documentation du montage électronique

## Objectif du montage

Le montage électronique permet de connecter un Raspberry Pi Pico à plusieurs boutons et LEDs afin de communiquer avec l’application web.

Le système permet :
- de récupérer les actions des joueurs via les boutons,
- d’envoyer les informations au backend,
- de contrôler les LEDs depuis l’application,
- d’afficher des interactions en temps réel pendant les mini-jeux.

---

# Matériel utilisé

## Composants principaux

| Composant | Utilité |
|---|---|
| Raspberry Pi Pico | Contrôle du système |
| Breadboard | Réalisation du montage |
| LEDs | Affichage visuel |
| Boutons poussoirs | Interaction utilisateur |
| Résistances | Protection des LEDs et boutons |
| Câbles Dupont | Connexions électriques |
| Câble USB | Alimentation et communication |

---

# Structure du montage

Le Raspberry Pi Pico est connecté à une breadboard contenant :

- plusieurs LEDs de couleurs différentes,
- plusieurs boutons poussoirs,
- des résistances pour sécuriser le circuit.

Le Pico agit comme contrôleur principal :
- il lit l’état des boutons,
- il envoie les données au backend,
- il reçoit des commandes pour allumer ou éteindre le programme.

---

# Fonctionnement général

## 1. Appui sur un bouton

Lorsqu’un joueur appuie sur un bouton :

1. Le bouton ferme le circuit.
2. Le Raspberry Pi Pico détecte l’entrée.
3. Le Pico envoie l’information au backend.
4. Le backend traite l’action.
5. Le frontend peut afficher les résultats en temps réel.

---

## 2. Contrôle des LEDs

Les LEDs permettent :
- d’indiquer des événements du jeu,
- de signaler une réponse correcte,
- d’afficher l’état du système.

---

# Étapes de réalisation du montage

## Préparation de la breadboard

- Installation de la breadboard
- Vérification des lignes d’alimentation
- Préparation des connexions

---

## Installation du Raspberry Pi Pico

- Connexion du Pico à l’ordinateur via USB
- Vérification de l’alimentation
- Préparation des GPIO

---

## Installation des LEDs

Chaque LED est reliée :
- à une sortie GPIO du Pico,
- à une résistance,
- à la masse (GND).

### Objectif des résistances

Protéger les LEDs d'une surtension.

---

## Installation des boutons

Chaque bouton est connecté :
- à une entrée GPIO,
- à la masse ou à l’alimentation,
- avec une résistance pull-down ou pull-up.

### Fonctionnement

Lorsqu’un bouton est pressé :
- le signal change d’état,
- le Pico détecte l’action.

---

# Communication avec le backend

Le Raspberry Pi Pico communique avec le backend afin :

- d’envoyer les états des boutons,
- de recevoir les commandes LEDs,
- de synchroniser les actions en temps réel.

La communication pourra être réalisée :
- via USB série,
- ou via un module réseau selon l’évolution du projet.

---

# Tests réalisés

## Tests des LEDs

- Vérification de l’allumage
- Vérification des différentes couleurs
- Vérification des résistances

## Tests des boutons

- Vérification de la détection des appuis
- Vérification de la stabilité des signaux

## Tests de communication

- Envoi des données au backend
- Réception des commandes depuis l’application

---

# Intégration dans le projet

Le montage électronique constitue la partie physique du système.

Il est connecté :
- au backend NestJS,
- à la base de données Supabase,
- au frontend React.

## Schéma électronique

## Montage électronique du jeu Simon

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