# Analyse web

## Description
Description

Notre application web permettra la supervision de mini-jeux interactifs (suite logique, morse, etc.) ainsi que le contrôle du matériel connecté via une interface web moderne.

Le système communiquera avec du matériel électronique tel qu’un Raspberry Pi Pico connecté à une breadboard contenant des boutons et des LEDs.

L’objectif principal est :

de récupérer les données envoyées par les boutons,
de traiter ces données côté backend,
puis de renvoyer des informations vers les LEDs afin d’interagir avec les joueurs en temps réel.

L’application permettra :

la gestion du matériel connecté,
la récupération des données des boutons,
l’envoi d’instructions aux LEDs,
l’affichage des données et scores en temps réel,
la gestion des utilisateurs,
la sécurisation des accès via authentification.

Boutons / LEDs / Pi Pico
            ↓
        API Backend
            ↓
      Base de données
            ↓
      Frontend React


## Choix techniques
### Backend :
Nous avons choisi de développer le backend en TypeScript avec le framework [NestJS](https://nestjs.com/?utm_source=chatgpt.com)
.

Ce choix a été fait car NestJS :

possède une architecture modulaire claire,
facilite la création d’API REST,
intègre facilement Swagger,
simplifie l’authentification JWT,
est adapté aux projets modernes en TypeScript.

Le backend sera responsable :

de la communication avec le matériel,
de la gestion des scores,
de l’authentification,
de l’envoi et réception des données temps réel.

### DB : 
Nous utiliserons [Supabase](https://supabase.com/?utm_source=chatgpt.com)
 avec PostgreSQL.

La base de données contiendra :

les utilisateurs,
les scores,
les parties jouées,
les informations des appareils connectés.

Elle permettra notamment :

de sauvegarder les scores des joueurs,
d’afficher un classement des meilleurs joueurs,
de stocker l’historique des parties.

PostgreSQL a été choisi pour :

sa robustesse,
sa fiabilité,
sa bonne gestion des données relationnelles.

Celle-ci contiendra les identifiants des joueurs ainsi que leurs scores.
Elle renverra les 5 meilleurs joueurs sur la page de jeux.

### Frontend : 
Le frontend sera développé avec React et Vite.

Ce choix permet :

un développement rapide,
une interface moderne et réactive,
une bonne communication avec l’API backend,
une expérience utilisateur fluide.

Le frontend permettra :

de lancer les mini-jeux,
d’afficher les scores,
d’afficher l’état du matériel,
d’interagir avec les LEDs et boutons.

## Documentation API

L’API sera documentée avec Swagger grâce au module @nestjs/swagger.

Swagger permettra :

de documenter automatiquement les endpoints,
de tester facilement l’API,
de faciliter la communication entre frontend et backend.

## Gestion de projet

Le projet sera géré avec :

* GitHub pour le versionning,
* GitHub Projects pour l’organisation des tâches.



## Fonctionnalités

### Authentification
* inscription
* connexion
* déconnexion
* sécurisation JWT

### Mini-jeux
* jeu de suite logique
* jeu morse
* système de validation des réponses
* interaction avec LEDs et boutons

### Gestion des scores
* sauvegarde des scores
* classement des joueurs
* affichage du top 5

### Gestion du matériel
* connexion des appareils
* récupération des états des boutons
* contrôle des LEDs

### Temps réel
* affichage des données en direct
* mise à jour automatique des scores
* synchronisation frontend/backend

### API
* API REST documentée avec Swagger
* endpoints sécurisés
* communication frontend/backend
