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
- communiquer avec le Raspberry Pi Pico via USB.

---

## Frontend

Le frontend est développé avec :

| Technologie | Utilité |
|---|---|
| React | Création de l’interface utilisateur |
| TypeScript | Typage du code pour éviter certaines erreurs |
| Vite | Lancement rapide du projet frontend |
| CSS | Mise en forme du jeu |
| Web Serial API | Communication USB avec le Raspberry Pi Pico |

## Backend

# Objectifs du backend

Le backend permet de :

- recevoir les données des boutons depuis le Raspberry Pi Pico,
- traiter les actions des joueurs,
- gérer les scores et les parties,
- envoyer des commandes aux LEDs,
- sécuriser les accès avec une authentification JWT,
- communiquer avec le frontend en temps réel.

---

# Technologies utilisées

| Technologie | Rôle |
|---|---|
| Express | Framework backend |
| TypeScript | Langage principal |
| JWT | Authentification |
| Swagger | Documentation API |
| Supabase (PostgreSQL) | Base de données |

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
- Protection des routes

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
- Historique des parties

---

## Hardware Module

Gère la communication avec le Raspberry Pi Pico.

### Fonctionnalités
- Réception des données des boutons
- Envoi des commandes aux LEDs
- Gestion des événements en temps réel

---

# Communication avec le Raspberry Pi Pico

Le backend agit comme intermédiaire entre le matériel et le frontend.

## Flux de données

```txt
Bouton pressé → Pico → Backend → Traitement → Frontend