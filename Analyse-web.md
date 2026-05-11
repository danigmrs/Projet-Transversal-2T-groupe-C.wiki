# Analyse web

## Description
Notre application servirait a la supervision de mini-jeux (suite, morse) et au contrôle du matériel connecté (Pi Pico, bread board) via une page web. 

L'objectif est de récupérer des données venant de boutons et d'en renvoyer sur des leds.

Elle permettra:
1. La gestion du matériel.
2. La récupération des données des boutons.
3. Affichage des données en temps réel.
4. La sécurité d'accès.

## Choix techniques
### Backend :
Nous avons choisi de réaliser le backend en typescript.

### DB : 
Nous allons faire une DB supabase avec postgres.

Celle-ci contiendra les identifiants des joueurs ainsi que leurs scores.
Elle renverra les 5 meilleurs joueurs sur la page de jeux.

### Frontend : 
Nous allons utiliser vite/react.

## Fonctionnalités

* Authentification 
* Mini-jeux
* Gestion des scores
