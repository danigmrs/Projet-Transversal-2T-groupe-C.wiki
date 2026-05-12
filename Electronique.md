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
- il reçoit des commandes pour allumer ou éteindre les LEDs.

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

Le backend peut envoyer une commande au Raspberry Pi Pico afin :

- d’allumer une LED,
- d’éteindre une LED,
- de créer des effets lumineux.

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

Les résistances protègent les LEDs contre une surtension.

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

## Architecture globale

```txt
Boutons / LEDs / Raspberry Pi Pico
                ↓
          API Backend
                ↓
        Base de données
                ↓
        Frontend React