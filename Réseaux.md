<img width="799" height="648" alt="Schéma réseau" src="https://github.com/user-attachments/assets/ef249f4e-a488-4f9f-aa56-d508a82b0d69" />
<img width="727" height="181" alt="Plan d&#39;adressage" src="https://github.com/user-attachments/assets/456f947c-a3e0-4975-9296-ad9ca7710e11" />

Ce schéma représente l’architecture réseau mise en place pour notre infrastructure IoT. Le réseau a été segmenté en plusieurs VLANs afin d’assurer une meilleure organisation, une isolation logique des différents services et une amélioration de la sécurité globale de l’infrastructure.

L’ensemble du réseau est connecté à Internet via un routeur Cisco 1941 (RT-01), qui joue le rôle de passerelle principale entre le réseau local et l’extérieur. Ce routeur assure également le routage inter-VLAN, permettant aux différents sous-réseaux de communiquer entre eux lorsque cela est nécessaire.

Le switch central CSW-01 constitue le cœur du réseau. Il distribue les connexions vers les différents switches d’accès ainsi que vers le point d’accès WiFi. Les liens entre les switches permettent de transporter plusieurs VLANs grâce à des trunks VLAN.

Le réseau a été découpé en cinq VLANs distincts :

VLAN 10 — R&D
Réseau : 192.168.10.0/24
Gateway : 192.168.10.1
Attribution IP : DHCP
Usage : postes de développement et environnement de recherche.

Ce VLAN est destiné aux développeurs et aux machines utilisées pour le développement logiciel et les tests applicatifs.

VLAN 20 — IT
Réseau : 192.168.20.0/24
Gateway : 192.168.20.1

Ce VLAN est réservé à l’administration et à la gestion de l’infrastructure réseau et serveur.

VLAN 30 — PROD
Réseau : 192.168.30.0/24
Gateway : 192.168.30.1
Attribution IP : DHCP

Ce réseau correspond à l’environnement de production utilisé pour les services applicatifs finaux.

VLAN 40 — GUEST
Réseau : 192.168.40.0/24
Gateway : 192.168.40.1

Ce VLAN est utilisé pour le réseau invité et le WiFi accessible via le point d’accès AP-01. Cette séparation permet d’isoler les utilisateurs invités du reste de l’infrastructure interne.

VLAN 50 — DMZ
Réseau : 192.168.50.0/24
Gateway : 192.168.50.1

La DMZ (Demilitarized Zone) héberge les services exposés vers Internet, notamment les services web ou reverse proxy. Cette zone permet de limiter les risques de sécurité en isolant les services publics du réseau interne.

Le serveur principal connecté au switch SW-03 héberge les différents services nécessaires au projet :

backend API ;
broker MQTT Mosquitto ;
base de données ;
services Docker ;
éventuellement le frontend web.



Le point d’accès WiFi AP-01 permet notamment au Raspberry Pi Pico W de rejoindre l’infrastructure réseau via le VLAN GUEST. Grâce à cette connexion WiFi, le Pico W peut communiquer avec le broker MQTT Mosquitto afin d’échanger les données du jeu Simon.

L’utilisation de plusieurs VLANs présente plusieurs avantages :

séparation logique des services ;
amélioration de la sécurité ;
limitation des domaines de broadcast ;
meilleure organisation de l’infrastructure ;
possibilité de contrôler précisément les accès entre réseaux.

Le choix d’une architecture segmentée avec une DMZ permet également de respecter de bonnes pratiques de cybersécurité en isolant les services exposés à Internet du reste du réseau interne.

Cette infrastructure réseau constitue ainsi une base stable et sécurisée pour le déploiement de notre application IoT et des différents services associés.