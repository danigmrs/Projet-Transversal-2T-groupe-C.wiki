Voici un texte que tu peux mettre dans votre wiki :

---

## Explication du diagramme des flux applicatifs

<img width="557" height="1005" alt="diagramme des flux applicatifs" src="https://github.com/user-attachments/assets/82b7516e-a463-4944-83ed-fa9ac67aa21e" />

Ce diagramme présente les échanges de données entre le Raspberry Pi Pico W, l’infrastructure serveur et l’application web dans le cadre de notre jeu de type Simon. Le système fonctionne dans deux sens : un flux aller, du Pico W vers l’application web, et un flux retour, de l’application web vers le Pico W.

Dans le flux aller, le joueur interagit avec le jeu en appuyant sur l’un des quatre boutons connectés au Raspberry Pi Pico W. Chaque bouton est relié à une entrée GPIO du microcontrôleur. Le Pico W lit ces entrées, analyse l’action du joueur et publie les informations importantes via MQTT. Les données envoyées peuvent contenir le score, le niveau actuel, l’état de la partie ou encore la séquence en cours.

Le choix de MQTT est pertinent car il s’agit d’un protocole léger, adapté aux objets connectés et aux communications temps réel. Le Pico W n’a pas besoin de communiquer directement avec le backend : il publie simplement ses messages sur un topic MQTT, ici `simon/groupe3/status`. Le broker Mosquitto se charge ensuite de router les messages vers les services abonnés.

Le backend API récupère les messages provenant du broker Mosquitto, les valide et les traite. Il peut ensuite enregistrer les informations utiles dans la base de données, comme les scores, l’historique des parties ou les changements d’état du jeu. Cette séparation permet de garder une architecture claire : le Pico W gère la partie matérielle, le broker gère la communication MQTT, et le backend gère la logique applicative et la persistance des données.

La base de données est utilisée pour conserver les informations importantes de manière durable. Cela permet notamment d’afficher un historique des parties, de suivre les scores des joueurs et de produire des statistiques dans l’interface web.

Le frontend web affiche ensuite les données à l’utilisateur. Il permet de visualiser l’état de la partie, le score, le niveau atteint et éventuellement l’historique des résultats. Il communique avec le backend via une API REST au format JSON, ce qui permet de séparer proprement l’interface utilisateur de la logique serveur.

Dans le flux retour, l’utilisateur peut envoyer des commandes depuis l’interface web. Par exemple, il peut lancer une nouvelle partie, réinitialiser le jeu ou envoyer une commande liée aux LEDs. Le frontend transmet ces actions au backend via l’API REST. Le backend transforme ensuite ces commandes en messages MQTT publiés sur le topic `simon/groupe3/commandes`.

Le Pico W est abonné à ce topic de commandes. Lorsqu’un message arrive, il l’interprète et agit en conséquence : démarrage du jeu, reset, allumage ou extinction d’une LED, ou affichage d’une nouvelle séquence lumineuse. Ce fonctionnement permet donc une communication bidirectionnelle entre l’application web et le dispositif électronique.

Cette architecture a été choisie car elle est modulaire, simple à tester et adaptée à un projet IoT. Chaque composant a un rôle bien défini : les boutons et LEDs représentent l’interaction physique, le Pico W fait le lien avec le monde matériel, Mosquitto assure la communication MQTT, le backend traite les données, la base de données les conserve, et le frontend les présente à l’utilisateur.

