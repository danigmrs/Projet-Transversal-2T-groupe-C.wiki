## Explication du schéma électronique

<img width="674" height="409" alt="Schéma électronique" src="https://github.com/user-attachments/assets/b7d2405e-9ec8-4815-a657-f8cdf6b9a89d" />

Ce schéma électronique représente le montage matériel utilisé pour notre jeu de type Simon basé sur un Raspberry Pi Pico W. Le système est composé de quatre LEDs et de quatre boutons poussoirs connectés au microcontrôleur afin de permettre une interaction complète avec le joueur.

Le Raspberry Pi Pico W constitue l’élément central du montage. Il assure à la fois la lecture des entrées utilisateur, le contrôle des sorties lumineuses ainsi que la communication réseau via WiFi et MQTT.

Les quatre boutons poussoirs sont connectés aux entrées GPIO du Pico W. Chaque bouton correspond à une couleur et permet au joueur de reproduire une séquence affichée par le jeu. Lorsqu’un bouton est pressé, un signal logique est envoyé au microcontrôleur, qui interprète cette action dans la logique du jeu. Les boutons sont utilisés comme entrées numériques.

Les quatre LEDs représentent les sorties du système. Chaque LED correspond également à une couleur spécifique du jeu Simon. Le Raspberry Pi Pico W active ou désactive les LEDs pour afficher les séquences lumineuses au joueur. Chaque LED est reliée à une résistance de limitation de courant afin de protéger les composants électroniques et éviter d’endommager les GPIO du microcontrôleur.

L’utilisation de résistances en série avec les LEDs constitue une bonne pratique essentielle en électronique. Elles permettent de limiter l’intensité traversant les LEDs et assurent la stabilité du montage. Sans ces résistances, les LEDs ou les broches GPIO du Pico W pourraient être endommagées.

Le montage est réalisé sur une breadboard afin de faciliter le prototypage et les tests rapides durant le développement du projet. Cette solution permet également de modifier facilement le câblage en cas d’évolution du système ou de débogage.

Le choix du Raspberry Pi Pico W est particulièrement adapté à ce projet IoT grâce à plusieurs avantages :

* présence d’un module WiFi intégré ;
* compatibilité avec MicroPython ;
* simplicité d’utilisation ;
* nombre suffisant de GPIO pour gérer plusieurs entrées et sorties ;
* faible consommation électrique.

Ce schéma permet donc au système de gérer l’intégralité de l’interaction physique du jeu :

* affichage des séquences via les LEDs ;
* lecture des actions du joueur via les boutons ;
* communication avec l’infrastructure MQTT et l’application web.

L’ensemble constitue ainsi l’interface matérielle principale du projet IoT.

