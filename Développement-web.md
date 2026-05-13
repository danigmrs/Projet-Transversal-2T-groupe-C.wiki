# Documentation du développement web

## Objectif de la partie web

La partie développement web permet de créer l’interface du jeu Simon et de faire le lien entre l’utilisateur, le backend, la base de données et le Raspberry Pi Pico.

L’objectif est de permettre au joueur de :
- se connecter à l’application,
- lancer une partie,
- jouer au jeu Simon depuis l’interface web ou depuis les boutons physiques,
- voir son score en temps réel,
- sauvegarder son score,
- consulter le classement des meilleurs joueurs,
- communiquer avec le Raspberry Pi Pico via un broker MQTT.

---

## Frontend

Le frontend est développé avec :

| Technologie | Utilité |
|---|---|
| React | Création de l’interface utilisateur |
| TypeScript | Typage du code pour éviter certaines erreurs |
| Vite | Lancement rapide du projet frontend |
| CSS | Mise en forme du jeu |
| Web Serial API | Communication via MQTT avec le Raspberry Pi Pico |

## Backend

Le backend permet de :

- recevoir les données des boutons depuis le Raspberry Pi Pico,
- traiter les actions des joueurs,
- gérer les scores et les parties,
- envoyer des commandes aux LEDs,
- sécuriser les accès avec une authentification JWT,
- communiquer avec le frontend en temps réel.

---

Le backend est développé avec :

| Technologie | Rôle |
|---|---|
| Express | Framework backend |
| TypeScript | Langage principal |
| JSON Web Token dans un cookie HttpOnly | Authentification |
| Swagger | Documentation API |
| SQL light | Base de données |

---

# Architecture du backend

Le backend est organisé de manière modulaire :

## Modules principaux

- **Auth Module**
- **Users Module**
- **Game Module**
- **Score Module**
- **Hardware Module**

---

# Description des modules

## Auth Module

Gère l’authentification des utilisateurs.

### Fonctionnalités
- Inscription
- Connexion
- Génération de token JWT

<img width="290" height="86" alt="image (3)" src="https://github.com/user-attachments/assets/e0d99da5-39d7-40ac-ba7f-88a2c2608729" />

Les tokens sont automatiquement réinitialiser lorsqu'on se déconnecte.

- Protection des routes
- Cookies
<img width="532" height="181" alt="image (1)" src="https://github.com/user-attachments/assets/f8339fb4-5969-43c1-b90e-11d32d1d4a4c" />


---

## Users Module

Gère les utilisateurs.

### Fonctionnalités
- Création d’utilisateur
- Récupération des profils
- Gestion des informations utilisateurs

---

## Game Module

Gère les parties de jeu.

### Fonctionnalités
- Lancement d’une partie
- Fin de partie
- Gestion de l’état du jeu
- Interaction avec les boutons

---

## Score Module

Gère les scores des joueurs.

### Fonctionnalités
- Enregistrement des scores
- Classement des joueurs
- Affichage du top 5

<img width="244" height="178" alt="image (6)" src="https://github.com/user-attachments/assets/14046a23-7d71-4203-b4e6-268337ae1bf4" />

- Historique des parties

---

## Hardware Module

Gère la communication avec le Raspberry Pi Pico.

### Fonctionnalités
- Réception des données des boutons
- Envoi des commandes aux LEDs
- Gestion des événements en temps réel

## Coverage test

<img width="574" height="443" alt="image (2)" src="https://github.com/user-attachments/assets/c795589e-ce8b-4631-af03-3de09db6727c" />

---

## Tests

<img width="213" height="188" alt="image (5)" src="https://github.com/user-attachments/assets/36425b87-0c3a-4d92-b4a8-26db8abec098" />

---

# Communication avec le Raspberry Pi Pico

Le backend agit comme intermédiaire entre le matériel et le frontend.

## Flux de données

```txt
Bouton pressé → Pico → Backend → Traitement → Frontend



