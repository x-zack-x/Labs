# Partie 1 – Préparation de l'environnement VMware

## 🎯 Objectif
Créer 2 réseaux virtuels isolés (Host-only) sans DHCP VMware,
et affecter les cartes réseau aux bonnes VM.

## 🛠️ Étapes

### 1. Création des réseaux VMnet2 et VMnet3
Virtual Network Editor → Add Network → Host-only →
**décocher « Use local DHCP service »** → subnet /24.

![Virtual Network Editor](screenshots/virtual-network-editor.png)
*VMnet2 et VMnet3 en Host-only, DHCP VMware décoché*

### 2. Configuration des cartes
| VM | Adapter 1 | Adapter 2 |
|---|---|---|
| SRV-FSBM01 | VMnet2 | VMnet3 |
| FSBMPC001 | VMnet2 | — |

### 3. MAC relevées (pour identification dans Windows)
| VM | Carte | MAC |
|---|---|---|
| SRV-FSBM01 | NIC1 | AA:BB:CC:... |
| SRV-FSBM01 | NIC2 | AA:BB:CC:... |
| FSBMPC001 | Eth0 | AA:BB:CC:... |

## 🧠 Ce que j'ai compris
- Le DHCP intégré de VMware doit être **désactivé** sinon il répond à la place de notre serveur Windows
- Host-only = réseau isolé, pas de NAT vers Internet → parfait pour un lab
- Les MAC servent à identifier les cartes et plus tard à créer des réservations
