# 🔄 Diagramme des flux applicatifs

## 📷 Schéma des flux applicatifs

<p align="center">
  <img width="557" height="1005" alt="diagramme des flux applicatifs" src="https://github.com/user-attachments/assets/82b7516e-a463-4944-83ed-fa9ac67aa21e" />
</p>

---

# 📝 Explication du diagramme des flux applicatifs

Ce diagramme présente les échanges de données entre le **Raspberry Pi Pico W**, l’infrastructure serveur et l’application web dans le cadre de notre jeu de type **Simon**.

Le système fonctionne dans deux sens :

- un **flux aller** : du Pico W vers l’application web ;
- un **flux retour** : de l’application web vers le Pico W.

---

# 📤 Flux aller — Pico W vers Web

Dans le flux aller, le joueur interagit avec le jeu en appuyant sur l’un des quatre boutons connectés au Raspberry Pi Pico W.

Chaque bouton est relié à une entrée GPIO du microcontrôleur.

Le Pico W :

- lit les entrées utilisateur ;
- analyse les actions du joueur ;
- traite les événements du jeu ;
- publie les informations importantes via MQTT.

Les données envoyées peuvent contenir :

- le score ;
- le niveau actuel ;
- l’état de la partie ;
- la séquence en cours.

---

# 📡 Utilisation du protocole MQTT

Le choix de MQTT est particulièrement adapté car il s’agit :

- d’un protocole léger ;
- optimisé pour l’IoT ;
- conçu pour les communications temps réel.

Le Pico W ne communique pas directement avec le backend.

Il publie simplement ses données sur le topic :

```txt
simon/groupe3/status
```

Le broker **Mosquitto** se charge ensuite de redistribuer les messages vers les services abonnés.

---

# 🖥 Backend API

Le backend API récupère les messages provenant du broker MQTT.

Il assure plusieurs rôles :

- validation des données ;
- traitement logique ;
- gestion des parties ;
- communication avec la base de données ;
- exposition des données via une API REST.

Cette séparation permet de conserver une architecture claire et modulaire.

---

# 🗄 Base de données

La base de données permet de conserver durablement les informations importantes du système.

Elle stocke notamment :

- les scores ;
- l’historique des parties ;
- les états du jeu ;
- les statistiques éventuelles.

Cela permet de suivre l’activité du jeu dans le temps.

---

# 🌐 Frontend Web

Le frontend web permet d’afficher les informations du jeu à l’utilisateur.

Il peut afficher :

- le score actuel ;
- le niveau atteint ;
- l’état de la partie ;
- l’historique des résultats.

Le frontend communique avec le backend via une API REST au format JSON.

Cette séparation permet d’isoler l’interface utilisateur de la logique serveur.

---

# 📥 Flux retour — Web vers Pico W

Le système fonctionne également dans le sens inverse.

Depuis l’interface web, l’utilisateur peut envoyer différentes commandes :

- démarrer une partie ;
- réinitialiser le jeu ;
- contrôler certaines LEDs ;
- lancer une nouvelle séquence.

Le frontend transmet ces actions au backend via l’API REST.

Le backend transforme ensuite ces commandes en messages MQTT publiés sur le topic :

```txt
simon/groupe3/commandes
```

Le Raspberry Pi Pico W est abonné à ce topic.

Lorsqu’un message MQTT est reçu, le Pico peut :

- démarrer le jeu ;
- effectuer un reset ;
- allumer ou éteindre une LED ;
- afficher une nouvelle séquence lumineuse.

---

# 🔁 Communication bidirectionnelle

Cette architecture permet une communication bidirectionnelle complète entre :

- le dispositif électronique ;
- l’infrastructure serveur ;
- l’application web.

Le système peut donc :

- envoyer des informations en temps réel ;
- recevoir des commandes distantes ;
- synchroniser les actions du jeu avec l’application web.

---

# ✅ Justification des choix techniques

Cette architecture a été choisie car elle est :

- modulaire ;
- scalable ;
- simple à tester ;
- adaptée à un projet IoT.

Chaque composant possède un rôle précis :

| Composant | Rôle |
|---|---|
| Boutons / LEDs | Interaction physique |
| Raspberry Pi Pico W | Gestion matérielle |
| Mosquitto | Communication MQTT |
| Backend API | Traitement des données |
| Base de données | Stockage des informations |
| Frontend Web | Interface utilisateur |

---

# 🎯 Conclusion

Cette architecture permet de séparer proprement :

- la logique matérielle ;
- la communication réseau ;
- le traitement des données ;
- l’interface utilisateur.

Le système reste ainsi organisé, maintenable et facilement évolutif pour les futures améliorations du projet.