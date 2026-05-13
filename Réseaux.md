# 🌐 Schéma réseau et plan d’adressage

## 📷 Architecture réseau

<img width="799" height="648" alt="Schéma réseau" src="https://github.com/user-attachments/assets/8ab13838-e1a5-4b14-bc02-065b6816e9a9" />

---

## 📷 Plan d’adressage VLAN
<img width="727" height="181" alt="Plan d&#39;adressage" src="https://github.com/user-attachments/assets/edb4d442-f4aa-4b03-b05a-9fefa780cbb9" />

---

# Explication du schéma réseau et du plan d’adressage

Ce schéma représente l’architecture réseau mise en place pour notre infrastructure IoT.  
Le réseau a été segmenté en plusieurs VLANs afin d’assurer :

- une meilleure organisation ;
- une isolation logique des différents services ;
- une amélioration de la sécurité globale de l’infrastructure.

---

## Accès Internet et routage

L’ensemble du réseau est connecté à Internet via un routeur Cisco 1941 (**RT-01**), qui joue le rôle de passerelle principale entre le réseau local et l’extérieur.

Ce routeur assure également le **routage inter-VLAN**, permettant aux différents sous-réseaux de communiquer entre eux lorsque cela est nécessaire.

---

## Switch central

Le switch central **CSW-01** constitue le cœur du réseau.

Il distribue les connexions vers :

- les switches d’accès ;
- les serveurs ;
- le point d’accès WiFi ;
- les différents VLANs.

Les liens entre les switches utilisent des **trunks VLAN** afin de transporter plusieurs VLANs simultanément.

---

# Segmentation VLAN

Le réseau a été découpé en cinq VLANs distincts.

---

## VLAN 10 — R&D

| Paramètre | Valeur |
|---|---|
| Réseau | `192.168.10.0/24` |
| Gateway | `192.168.10.1` |
| Attribution IP | DHCP |

Ce VLAN est destiné :

- aux développeurs ;
- aux postes de développement ;
- aux tests applicatifs.

---

## VLAN 20 — IT

| Paramètre | Valeur |
|---|---|
| Réseau | `192.168.20.0/24` |
| Gateway | `192.168.20.1` |

Ce VLAN est réservé :

- à l’administration ;
- à la gestion réseau ;
- à la gestion des serveurs.

---

## VLAN 30 — PROD

| Paramètre | Valeur |
|---|---|
| Réseau | `192.168.30.0/24` |
| Gateway | `192.168.30.1` |
| Attribution IP | DHCP |

Ce réseau correspond à l’environnement de production utilisé pour les services applicatifs finaux.

---

## VLAN 40 — GUEST

| Paramètre | Valeur |
|---|---|
| Réseau | `192.168.40.0/24` |
| Gateway | `192.168.40.1` |

Ce VLAN est utilisé pour :

- le réseau invité ;
- le WiFi ;
- le point d’accès **AP-01**.

Cette séparation permet d’isoler les utilisateurs invités du reste de l’infrastructure interne.

---

## VLAN 50 — DMZ

| Paramètre | Valeur |
|---|---|
| Réseau | `192.168.50.0/24` |
| Gateway | `192.168.50.1` |

La **DMZ (Demilitarized Zone)** héberge les services exposés vers Internet :

- reverse proxy ;
- services web ;
- services accessibles publiquement.

Cette séparation améliore la sécurité de l’infrastructure.

---

# Serveur principal

Le serveur principal connecté au switch **SW-03** héberge plusieurs services essentiels :

- Backend API ;
- Broker MQTT Mosquitto ;
- Base de données ;
- Services Docker ;
- Frontend web.

---

#  Communication IoT

Le point d’accès WiFi **AP-01** permet au Raspberry Pi Pico W de rejoindre le réseau via le VLAN GUEST.

Grâce à cette connexion WiFi, le Pico W peut communiquer avec le broker MQTT Mosquitto afin d’échanger les données du jeu Simon.

---

# Avantages de cette architecture

L’utilisation de plusieurs VLANs apporte plusieurs bénéfices :

- séparation logique des services ;
- amélioration de la sécurité ;
- limitation des domaines de broadcast ;
- meilleure organisation réseau ;
- contrôle précis des accès inter-réseaux.

---

# Sécurité

Le choix d’une architecture segmentée avec une DMZ permet de respecter de bonnes pratiques de cybersécurité en isolant les services exposés à Internet du reste du réseau interne.

---

# Conclusion

Cette infrastructure réseau constitue une base stable, organisée et sécurisée pour le déploiement de notre application IoT ainsi que des différents services associés au projet Simon.