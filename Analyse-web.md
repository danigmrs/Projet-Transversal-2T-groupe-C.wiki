# Analyse web

## Description
Description

Notre application web permettra la supervision de mini-jeux interactifs ainsi que le contrôle du matériel connecté via une interface web moderne.

Le système communiquera avec du matériel électronique tel qu’un Raspberry Pi Pico connecté à une breadboard contenant des boutons et des LEDs.

L’objectif principal est :

* de récupérer les données envoyées par les boutons,
* de traiter ces données côté backend,
* de renvoyer des informations vers les LEDs afin d’interagir avec les joueurs en temps réel.

L’application permettra :

* la gestion du matériel connecté,
* la récupération des données des boutons,
* l’envoi d’instructions aux LEDs,
* l’affichage des données et scores en temps réel,
* la gestion des utilisateurs,
* la sécurisation des accès via authentification.

Boutons / LEDs / Pi Pico
            ↓
        API Backend
            ↓
      Base de données
            ↓
      Frontend React


## Choix techniques
### Backend :
Nous avons choisi de développer le backend en TypeScript avec le framework NestJS.

Ce choix a été fait car NestJS :

* possède une architecture modulaire claire,
* facilite la création d’API REST,
* intègre facilement Swagger,
* simplifie l’authentification JWT,
* est adapté aux projets modernes en TypeScript.

Le backend sera responsable :

* de la communication avec le matériel,
* de la gestion des scores,
* de l’authentification,
* de l’envoi et réception des données temps réel.

### DB : 
Nous utiliserons Supabase avec PostgreSQL.

La base de données contiendra :

* les utilisateurs,
* les scores,
* les parties jouées,
* les informations des appareils connectés.

Elle permettra notamment :

* de sauvegarder les scores des joueurs,
* d’afficher un classement des meilleurs joueurs,
* de stocker l’historique des parties.

PostgreSQL a été choisi pour :

* sa robustesse,
* sa fiabilité,
* sa bonne gestion des données relationnelles.

### Frontend : 
Le frontend sera développé avec React et Vite.

Ce choix permet :

* un développement rapide,
* une interface moderne et réactive,
* une bonne communication avec l’API backend,
* une expérience utilisateur fluide.

Le frontend permettra :

* de lancer les mini-jeux,
* d’afficher les scores,
* d’afficher l’état du matériel,
* d’interagir avec les LEDs et boutons.

### Documentation API

L’API sera documentée avec Swagger grâce au module @nestjs/swagger.

Swagger permettra :

* de documenter automatiquement les endpoints,
* de tester facilement l’API,
* de faciliter la communication entre frontend et backend.

## Gestion de projet

Le projet sera géré avec :

* GitHub pour le versionning,
* GitHub Projects pour l’organisation des tâches.

# Répartition des tâches

## Développement informatique
Responsables : Manon Colard et Victor Somers

### Tâches principales
- Création du backend avec NestJS
- Création de l’API REST
- Mise en place de l’authentification JWT
- Connexion à la base de données Supabase
- Développement du frontend avec React et Vite
- Affichage des scores et des données en temps réel
- Communication entre le frontend et le backend
- Documentation de l’API avec Swagger

### Suivi de l’avancement
- Vérifier que les endpoints API fonctionnent
- Tester la connexion avec la base de données
- Vérifier l’affichage des données sur le frontend
- Tester la communication avec le Raspberry Pi Pico

---

## Electronique
Responsables : Théo Vanroy et Brian Marchal

### Tâches principales
- Préparation du Raspberry Pi Pico
- Installation de la breadboard
- Branchement des boutons et des LEDs
- Programmation des entrées et sorties
- Envoi des données des boutons vers le backend
- Réception des commandes pour les LEDs

### Suivi de l’avancement
- Vérifier le bon fonctionnement des boutons
- Vérifier l’allumage des LEDs
- Tester la communication entre le Pico et le backend
- Contrôler la stabilité du montage

---

## Réseaux
Responsables : Jermie Nsenda et Pablo Paquay

### Tâches principales
- Configuration du réseau
- Connexion des appareils au réseau
- Vérification de la communication entre les machines
- Sécurisation des échanges réseau
- Test des connexions temps réel

### Suivi de l’avancement
- Vérifier l’accès au backend depuis les autres appareils
- Tester la stabilité du réseau
- Vérifier les connexions entre le frontend, le backend et le matériel

---

## Administration systèmes et réseaux
Responsables : Daniel Gokalp et Daniel Pinto Guimares Amaral

### Tâches principales
- Préparation de l’environnement serveur
- Gestion des accès utilisateurs
- Configuration du déploiement
- Gestion des sauvegardes
- Sécurisation du serveur

### Suivi de l’avancement
- Vérifier le bon fonctionnement du serveur
- Contrôler les accès utilisateurs
- Tester le déploiement de l’application
- Vérifier les sauvegardes et la sécurité




## Fonctionnalités

### Authentification
* inscription
* connexion
* déconnexion
* sécurisation JWT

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
