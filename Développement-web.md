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

Le frontend communique avec un backend Express via des requêtes HTTP.

Le backend permet :
- de gérer l’authentification,
- de récupérer l’utilisateur connecté,
- de sauvegarder les scores,
- de récupérer le top 5 des meilleurs scores.
