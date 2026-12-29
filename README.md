# 🏢 TP 1 — Entreprise segmentée en VLAN et administrée en SSH

![Cisco](https://img.shields.io/badge/Cisco-CCNA%20200--301-blue?style=for-the-badge&logo=cisco&logoColor=white)
![PacketTracer](https://img.shields.io/badge/Packet%20Tracer-8.x-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Niveau-Fondamentaux-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-✅%20Completed-brightgreen?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-VLAN%20%2F%20Trunk%20%2F%20SSH%20%2F%20IPv4-purple?style=for-the-badge)

> Un immeuble de 4 étages et une salle serveurs : configuration de base, adressage IPv4,
> VLAN, trunks 802.1Q, VLAN natif et administration à distance en SSH.

---

## 📋 Description

Premier TP de ma série de révision **CCNA 1 + CCNA 2**, réalisé sous Cisco Packet Tracer
pour préparer le **CCNA 200-301**. Il simule le réseau d'une entreprise installée dans un
immeuble de 4 étages avec une salle serveurs. Un switch cœur (**SW1**) relie les switchs
d'étage par des trunks, et un PC d'administration gère tous les switchs en SSH.

Le TP combine **9 notions** dans un seul réseau de **21 équipements** :
configuration de base, sécurisation des accès, SSH v2, adressage IPv4, ARP et ping,
VLAN, trunks 802.1Q, VLAN natif 99 et VLAN de gestion.

> ℹ️ Il n'y a pas de routeur dans ce TP : les VLAN sont volontairement isolés les uns des autres.
> Le routage entre VLAN est l'objet du TP suivant.

---

## 🗺️ Topologie

<p align="center">
  <img width="1960" height="1400" alt="TP1_Topologie" src="https://github.com/user-attachments/assets/e9dec0a0-3bfc-4b25-af85-de8949e482e5" />
</p>


### 🧩 Zones du réseau

| Zone | Équipements | Rôle |
|---|---|---|
| 🧠 Cœur de réseau | SW1 | Trunks vers tous les étages, accueille PC-Admin |
| 🏢 Étage 1 | SW2, PC1, PC2, PC3 | Accès VLAN 10, 20, 40 |
| 🏢 Étage 2 | SW3, PC4, PC5, PC6 | Accès VLAN 10, 20, 30 |
| 🏢 Étage 3 | SW4, PC7, PC8, PC9 | Accès VLAN 20, 30, 40 |
| 🏢 Étage 4 | SW5, PC10, PC11, PC12 | Accès VLAN 10, 30, 40 |
| 🗄️ Salle serveurs | SW6, Server-Fichiers, Server-Web | Serveurs en VLAN 30 et 40 |
| 🛠️ Administration | PC-Admin | Accès SSH à tous les switchs (VLAN 99) |

### 🔌 Plan de câblage

| De | Port | Vers | Port | Type de lien | VLAN |
|---|---|---|---|---|---|
| SW1 | Fa0/1 | SW2 | Gi0/1 | Trunk 802.1Q | 10, 20, 30, 40, 99 |
| SW1 | Fa0/2 | SW3 | Gi0/1 | Trunk 802.1Q | 10, 20, 30, 40, 99 |
| SW1 | Fa0/3 | SW4 | Gi0/1 | Trunk 802.1Q | 10, 20, 30, 40, 99 |
| SW1 | Fa0/4 | SW5 | Gi0/1 | Trunk 802.1Q | 10, 20, 30, 40, 99 |
| SW1 | Fa0/5 | SW6 | Gi0/1 | Trunk 802.1Q | 10, 20, 30, 40, 99 |
| SW1 | Fa0/10 | PC-Admin | NIC | Accès | VLAN 99 |
| SW2 | Fa0/1 – Fa0/3 | PC1, PC2, PC3 | NIC | Accès | VLAN 10, 20, 40 |
| SW3 | Fa0/1 – Fa0/3 | PC4, PC5, PC6 | NIC | Accès | VLAN 10, 20, 30 |
| SW4 | Fa0/1 – Fa0/3 | PC7, PC8, PC9 | NIC | Accès | VLAN 20, 30, 40 |
| SW5 | Fa0/1 – Fa0/3 | PC10, PC11, PC12 | NIC | Accès | VLAN 10, 30, 40 |
| SW6 | Fa0/1 | Server-Fichiers | NIC | Accès | VLAN 30 |
| SW6 | Fa0/2 | Server-Web | NIC | Accès | VLAN 40 |

### 🏷️ Légende

| Symbole | Signification |
|---|---|
| Trait plein | Lien simple (câble droit) |
| Couleur d'un VLAN | Voir la légende de l'image (10 bleu, 20 vert, 30 orange, 40 violet, 99 rouge) |
| VLAN 99 | Réseau de gestion (SSH) et VLAN natif des trunks |

### 🏷️ VLAN du TP

| VLAN | Nom | Réseau |
|---|---|---|
| 10 | DIRECTION | 192.168.10.0/24 |
| 20 | COMPTA | 192.168.20.0/24 |
| 30 | INFO | 192.168.30.0/24 |
| 40 | COMMERCIAL | 192.168.40.0/24 |
| 99 | GESTION | 192.168.99.0/24 |
| 999 | PARKING | Ports inutilisés (éteints) |

---

## 📖 Scénario

Une entreprise occupe un immeuble de 4 étages. Chaque étage héberge des employés de
plusieurs services, qui doivent être séparés par VLAN quel que soit l'étage.
Une salle serveurs héberge un serveur de fichiers et un serveur web.
L'administrateur gère tous les switchs depuis un PC dédié, uniquement en SSH.

### 🎯 Objectifs
- ✅ Configurer les bases de chaque switch : nom, mots de passe, bannière
- ✅ Adresser les postes en IPv4 et vérifier avec **ping** et **ARP**
- ✅ Créer les **VLAN** et affecter les ports d'accès
- ✅ Relier les switchs avec des **trunks 802.1Q** (VLAN natif 99, `nonegotiate`)
- ✅ Créer un **VLAN de gestion** avec une adresse IP sur chaque switch
- ✅ Administrer les switchs à distance avec **SSH v2**
- ✅ Parquer les ports inutilisés dans le VLAN 999 et les éteindre

---

## 🖥️ Équipements

| Équipement | Nom | Rôle |
|---|---|---|
| 🔁 Switch | SW1 | Cœur de réseau, trunks Fa0/1 à Fa0/5, PC-Admin sur Fa0/10 |
| 🔁 Switch | SW2 | Étage 1 |
| 🔁 Switch | SW3 | Étage 2 |
| 🔁 Switch | SW4 | Étage 3 |
| 🔁 Switch | SW5 | Étage 4 |
| 🔁 Switch | SW6 | Salle serveurs |
| 💻 PC | PC1 à PC12 | Postes des employés |
| 💻 PC | PC-Admin | Administration en SSH |
| 🖥️ Serveurs | Server-Fichiers, Server-Web | Serveurs de la salle serveurs |

---

## 📊 Plan d'adressage

| Poste | Étage | VLAN | Adresse IP | Port |
|---|---|---|---|---|
| PC1 | 1 (SW2) | 10 | 192.168.10.11 /24 | Fa0/1 |
| PC2 | 1 (SW2) | 20 | 192.168.20.21 /24 | Fa0/2 |
| PC3 | 1 (SW2) | 40 | 192.168.40.41 /24 | Fa0/3 |
| PC4 | 2 (SW3) | 10 | 192.168.10.12 /24 | Fa0/1 |
| PC5 | 2 (SW3) | 20 | 192.168.20.22 /24 | Fa0/2 |
| PC6 | 2 (SW3) | 30 | 192.168.30.31 /24 | Fa0/3 |
| PC7 | 3 (SW4) | 20 | 192.168.20.23 /24 | Fa0/1 |
| PC8 | 3 (SW4) | 30 | 192.168.30.32 /24 | Fa0/2 |
| PC9 | 3 (SW4) | 40 | 192.168.40.42 /24 | Fa0/3 |
| PC10 | 4 (SW5) | 10 | 192.168.10.13 /24 | Fa0/1 |
| PC11 | 4 (SW5) | 30 | 192.168.30.33 /24 | Fa0/2 |
| PC12 | 4 (SW5) | 40 | 192.168.40.43 /24 | Fa0/3 |
| Server-Fichiers | Salle serveurs | 30 | 192.168.30.200 /24 | SW6 Fa0/1 |
| Server-Web | Salle serveurs | 40 | 192.168.40.200 /24 | SW6 Fa0/2 |
| PC-Admin | Cœur | 99 | 192.168.99.10 /24 | SW1 Fa0/10 |

Les postes n'ont pas de passerelle (pas de routeur dans ce TP).

| Équipement | Adresse de gestion (VLAN 99) |
|---|---|
| SW1 | 192.168.99.1 |
| SW2 | 192.168.99.2 |
| SW3 | 192.168.99.3 |
| SW4 | 192.168.99.4 |
| SW5 | 192.168.99.5 |
| SW6 | 192.168.99.6 |

---

## ⚙️ Configurations

Les fichiers complets sont dans le dossier [`configs/`](configs/) :
`SW1.txt` à `SW6.txt`.

<details>
<summary>🔧 Exemple : SW2 (base + VLAN + trunk + SSH, extrait)</summary>

```cisco
hostname SW2
no ip domain-lookup
enable secret class
line console 0
 password cisco
 login

vlan 10
 name DIRECTION
vlan 20
 name COMPTA
vlan 30
 name INFO
vlan 40
 name COMMERCIAL
vlan 99
 name GESTION
vlan 999
 name PARKING

interface gigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport nonegotiate

interface fastEthernet0/1
 switchport mode access
 switchport access vlan 10

interface range fastEthernet0/4 - 24
 switchport mode access
 switchport access vlan 999
 shutdown

interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown

ip domain-name tp1.local
username admin secret cisco123
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
```
</details>

> 🔐 Identifiants du TP : console `cisco`, enable secret `class`, SSH `admin` / `cisco123`
> (usage pédagogique uniquement).

---

## 🧪 Tests

| Test | Commande | Résultat attendu |
|---|---|---|
| VLAN actifs | `SW2# show vlan brief` | VLAN 10, 20, 30, 40, 99, 999 |
| Trunks | `SW1# show interfaces trunk` | 5 trunks, VLAN natif 99 |
| Même VLAN, étages différents | `ping` PC1 → PC4 (VLAN 10) | Réponse OK |
| Même VLAN, 3 étages | `ping` PC1 → PC10 (VLAN 10) | Réponse OK |
| VLAN différents | `ping` PC1 → PC2 (VLAN 10 → 20) | Échec (pas de routeur), c'est normal |
| Serveur Web | `ping` PC3 → Server-Web (VLAN 40) | Réponse OK |
| Serveur de fichiers | `ping` PC6 → Server-Fichiers (VLAN 30) | Réponse OK |
| Gestion | `ping` PC-Admin → 192.168.99.4 | Réponse OK |
| SSH | `ssh -l admin 192.168.99.4` depuis PC-Admin | Connexion acceptée |
| Version SSH | `SW2# show ip ssh` | SSH version 2 activé |
| ARP | `arp -a` sur PC1 après un ping | Adresse MAC de PC4 |
| Ports parqués | `SW2# show interfaces status` | Fa0/4 à Fa0/24 en `disabled`, VLAN 999 |

---

## 🔧 Défis de dépannage

Casse un élément à la fois, puis retrouve la panne avec les commandes `show` :
1. Mets le VLAN natif à 1 d'un seul côté d'un trunk (message `native vlan mismatch`).
2. Retire le VLAN 40 du trunk vers SW5 : `switchport trunk allowed vlan remove 40`.
3. Mets le port de PC1 dans le mauvais VLAN.
4. Supprime `ip domain-name` avant de générer les clés RSA : que dit le switch ?
5. Retire `transport input ssh` ou `login local` sur les lignes vty : que se passe-t-il pour PC-Admin ?

---

## 💡 Points clés

| 🔑 Concept | 📖 Explication |
|---|---|
| VLAN | Sépare un réseau en plusieurs réseaux logiques sur les mêmes switchs |
| Trunk 802.1Q | Transporte plusieurs VLAN sur un seul lien grâce à une étiquette |
| VLAN natif | VLAN dont les trames ne sont pas étiquetées sur un trunk, identique des deux côtés |
| nonegotiate | Désactive DTP : le trunk ne se négocie plus automatiquement |
| VLAN de gestion | VLAN dédié à l'administration, avec une adresse IP sur chaque switch |
| VLAN 999 (parking) | Isole les ports inutilisés, éteints par `shutdown` |
| SSH | Administration à distance chiffrée, à la place de Telnet |
| ARP | Associe une adresse IP à une adresse MAC dans un même réseau |

---

## 👨‍💻 Auteur

**Urbain Sedami Landjidé**
🎓 Étudiant — Réseau Informatique et cybersécurité, Pigier Bénin
📡 Préparation CCNA 200-301
📍 Cotonou, Bénin 🇧🇯

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connecter-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/urbain-sedami-landjide-9b49043a8/)

---

## 📄 Licence

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
